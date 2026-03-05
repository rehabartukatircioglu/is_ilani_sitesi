<template>
  <div class="admin-view">
    <div class="container admin-container">
      <div class="admin-header">
        <div class="header-content">
          <h2>İlan Yönetim Paneli</h2>
          <p>
            Toplam <strong>{{ jobs.length }}</strong> aktif ilan bulunuyor.
          </p>
        </div>
        <button @click="openAddModal" class="btn-new-job">
          <span class="plus-icon">+</span> Yeni İlan Ekle
        </button>
      </div>

      <div class="job-list-admin">
        <div
          v-for="(job, index) in jobs"
          :key="job.id || index"
          class="admin-card"
        >
          <div class="info">
            <strong>{{ job.title }}</strong>
            <div class="truncate-text" v-html="job.description"></div>
          </div>
          <div class="card-actions">
            <button @click="editJob(index)" class="btn-edit">Düzenle</button>
            <button @click="confirmDelete(index)" class="btn-del">Sil</button>
          </div>
        </div>
      </div>
    </div>

    <div
      v-if="showFormModal"
      class="custom-modal-overlay"
      @click.self="cancelEdit"
    >
      <div class="form-modal-card">
        <div class="modal-header">
          <div class="header-left">
            <span class="form-mode-badge" :class="{ 'edit-mode': isEditing }">
              {{ isEditing ? "DÜZENLEME" : "YENİ KAYIT" }}
            </span>
            <h3>{{ isEditing ? "İlanı Güncelle" : "Yeni İlan Oluştur" }}</h3>
          </div>
          <button class="close-modal-btn" @click="cancelEdit">✕</button>
        </div>

        <div class="modal-body">
          <div class="input-group">
            <label>İş Başlığı</label>
            <input
              v-model="currentJob.title"
              placeholder="Örn: Yatırım Uzmanı"
              class="main-input"
            />
          </div>

          <div class="input-group">
            <label>İş Tanımı ve Detaylar</label>
            <div class="editor-wrapper">
              <div v-if="editor" class="editor-toolbar">
                <button
                  @click="editor.chain().focus().toggleBold().run()"
                  :class="{ 'is-active': editor.isActive('bold') }"
                >
                  B
                </button>
                <button
                  @click="editor.chain().focus().toggleItalic().run()"
                  :class="{ 'is-active': editor.isActive('italic') }"
                >
                  I
                </button>
                <button
                  @click="editor.chain().focus().toggleBulletList().run()"
                  :class="{ 'is-active': editor.isActive('bulletList') }"
                >
                  • Liste
                </button>
                <button
                  @click="editor.chain().focus().toggleOrderedList().run()"
                  :class="{ 'is-active': editor.isActive('orderedList') }"
                >
                  1. Liste
                </button>
              </div>
              <editor-content :editor="editor" class="rich-editor-container" />
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <button @click="saveJob" class="btn-save">
            {{ isEditing ? "Değişiklikleri Kaydet" : "İlanı Yayınla" }}
          </button>
          <button @click="cancelEdit" class="btn-cancel-modal">Vazgeç</button>
        </div>
      </div>
    </div>

    <div
      v-if="showDeleteModal"
      class="custom-modal-overlay"
      @click.self="showDeleteModal = false"
    >
      <div class="confirm-card">
        <div class="confirm-icon">⚠️</div>
        <h3>Emin misiniz?</h3>
        <p>
          <strong>"{{ jobs[deleteTargetIndex]?.title }}"</strong> başlıklı ilan
          kalıcı olarak silinecektir.
        </p>
        <div class="confirm-actions">
          <button @click="executeDelete" class="btn-confirm-delete">
            Evet, Sil
          </button>
          <button @click="showDeleteModal = false" class="btn-confirm-cancel">
            Vazgeç
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onBeforeUnmount } from "vue";
import { useEditor, EditorContent } from "@tiptap/vue-3";
import StarterKit from "@tiptap/starter-kit";

const props = defineProps(["jobs"]);
const emit = defineEmits(["update:jobs"]);

const showFormModal = ref(false);
const isEditing = ref(false);
const editingIndex = ref(-1);
const currentJob = ref({ title: "", description: "" });
const showDeleteModal = ref(false);
const deleteTargetIndex = ref(-1);

const editor = useEditor({
  content: "",
  extensions: [StarterKit],
  onUpdate: ({ editor }) => {
    currentJob.value.description = editor.getHTML();
  },
});

onBeforeUnmount(() => {
  if (editor.value) editor.value.destroy();
});

const openAddModal = () => {
  isEditing.value = false;
  currentJob.value = { title: "", description: "" };
  if (editor.value) editor.value.commands.setContent("");
  showFormModal.value = true;
  document.body.style.overflow = "hidden";
};

const saveJob = () => {
  if (
    currentJob.value.title.trim() &&
    currentJob.value.description !== "<p></p>"
  ) {
    const newList = [...props.jobs];
    if (isEditing.value) newList[editingIndex.value] = { ...currentJob.value };
    else newList.unshift({ ...currentJob.value, id: Date.now() });
    emit("update:jobs", newList);
    cancelEdit();
  }
};

const editJob = (index) => {
  isEditing.value = true;
  editingIndex.value = index;
  currentJob.value = { ...props.jobs[index] };
  if (editor.value)
    editor.value.commands.setContent(currentJob.value.description);
  showFormModal.value = true;
  document.body.style.overflow = "hidden";
};

const cancelEdit = () => {
  showFormModal.value = false;
  document.body.style.overflow = "auto";
};

const confirmDelete = (index) => {
  deleteTargetIndex.value = index;
  showDeleteModal.value = true;
};

const executeDelete = () => {
  const newList = [...props.jobs];
  newList.splice(deleteTargetIndex.value, 1);
  emit("update:jobs", newList);
  showDeleteModal.value = false;
};
</script>

<style scoped>
/* Admin Genel */
.admin-view {
  width: 100%;
  text-align: left;
  padding: 40px 0;
  background: #f8fafc;
  min-height: 100vh;
}
.admin-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 20px;
}
.admin-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}
.btn-new-job {
  background: #7f2423;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

/* Liste */
.admin-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-left: 5px solid #7f2423;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}
.info strong {
  display: block;
  font-size: 1.1rem;
  color: #1e293b;
  margin-bottom: 4px;
}
.truncate-text {
  color: #64748b;
  font-size: 0.9rem;
  max-height: 1.4em;
  overflow: hidden;
}
.truncate-text :deep(p) {
  margin: 0;
  display: inline;
}
.card-actions {
  display: flex;
  gap: 8px;
}
.btn-edit {
  background: #f1f5f9;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
  color: #475569;
}
.btn-del {
  background: #fff5f5;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
  color: #e52e2d;
}

/* MODAL YENİ STİLLER (KRİTİK) */
.custom-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(15, 23, 42, 0.75);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}
.form-modal-card {
  background: white;
  width: 95%;
  max-width: 800px;
  height: 90vh;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.25);
  overflow: hidden;
}

.modal-header {
  padding: 20px 30px;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #fff;
}
.form-mode-badge {
  font-size: 10px;
  font-weight: 800;
  padding: 4px 8px;
  border-radius: 4px;
  background: #f1f5f9;
  color: #64748b;
  display: inline-block;
  margin-bottom: 4px;
}
.form-mode-badge.edit-mode {
  background: #fff5f5;
  color: #e52e2d;
}
.modal-header h3 {
  margin: 0;
  font-size: 1.4rem;
  color: #0f172a;
}
.close-modal-btn {
  background: none;
  border: none;
  font-size: 1.5rem;
  color: #94a3b8;
  cursor: pointer;
}

.modal-body {
  padding: 30px;
  overflow-y: auto;
  flex: 1;
  background: #fcfcfc;
  text-align: left;
}
.input-group {
  margin-bottom: 20px;
}
.input-group label {
  display: block;
  font-weight: 700;
  margin-bottom: 8px;
  color: #334155;
  font-size: 0.95rem;
}
.main-input {
  width: 100%;
  padding: 12px;
  border: 1.5px solid #e2e8f0;
  border-radius: 8px;
  font-size: 1rem;
  box-sizing: border-box;
}

/* Editor Stilleri */
.editor-toolbar {
  display: flex;
  gap: 4px;
  padding: 8px;
  background: #f8fafc;
  border: 1.5px solid #e2e8f0;
  border-bottom: none;
  border-radius: 8px 8px 0 0;
}
.editor-toolbar button {
  padding: 4px 12px;
  border: 1px solid #cbd5e1;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
}
.editor-toolbar button.is-active {
  background: #7f2423;
  color: white;
  border-color: #7f2423;
}
.rich-editor-container {
  background: white;
  border: 1.5px solid #e2e8f0;
  border-radius: 0 0 8px 8px;
  padding: 15px;
  min-height: 250px;
}
:deep(.ProseMirror) {
  outline: none;
  min-height: 250px;
  line-height: 1.6;
}
:deep(.ProseMirror ul) {
  padding-left: 20px;
  list-style-type: disc;
}

.modal-footer {
  padding: 20px 30px;
  border-top: 1px solid #e2e8f0;
  background: white;
  display: flex;
  gap: 12px;
}
.btn-save {
  flex: 2;
  background: #7f2423;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 8px;
  font-weight: 700;
  cursor: pointer;
}
.btn-cancel-modal {
  flex: 1;
  background: #f1f5f9;
  border: none;
  padding: 14px;
  border-radius: 8px;
  font-weight: 600;
  color: #475569;
  cursor: pointer;
}

/* Silme Onay */
.confirm-card {
  background: white;
  padding: 40px;
  border-radius: 16px;
  width: 380px;
  text-align: center;
}
.confirm-icon {
  font-size: 40px;
  margin-bottom: 15px;
}
.btn-confirm-delete {
  background: #e52e2d;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 8px;
  width: 100%;
  font-weight: 700;
  cursor: pointer;
  margin-bottom: 10px;
}
.btn-confirm-cancel {
  background: none;
  border: none;
  color: #64748b;
  font-weight: 600;
  cursor: pointer;
}
</style>
