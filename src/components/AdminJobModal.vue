<template>
  <div v-if="isOpen" class="modal-overlay" @click.self="$emit('close')">
    <div class="modal-card">
      <div class="modal-header">
        <h3>{{ isEditing ? "İlanı Düzenle" : "Yeni İlan Ekle" }}</h3>
        <button class="close-btn" @click="$emit('close')">✕</button>
      </div>

      <div class="modal-body">
        <div class="input-group">
          <label>İş Başlığı</label>
          <input v-model="localJob.title" placeholder="Örn: Yazılım Uzmanı" />
        </div>

        <div class="input-group">
          <label>İş Tanımı</label>
          <div class="editor-wrapper">
            <div v-if="editor" class="editor-toolbar">
              <button
                @click="editor.chain().focus().toggleBold().run()"
                :class="{ 'is-active': editor.isActive('bold') }"
              >
                B
              </button>
              <button
                @click="editor.chain().focus().toggleBulletList().run()"
                :class="{ 'is-active': editor.isActive('bulletList') }"
              >
                • Liste
              </button>
            </div>
            <editor-content :editor="editor" class="rich-editor" />
          </div>
        </div>
      </div>

      <div class="modal-footer">
        <button @click="handleSave" class="btn-save">Kaydet</button>
        <button @click="$emit('close')" class="btn-cancel">Vazgeç</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onBeforeUnmount } from "vue";
import { useEditor, EditorContent } from "@tiptap/vue-3";
import StarterKit from "@tiptap/starter-kit";

const props = defineProps(["isOpen", "isEditing", "jobData"]);
const emit = defineEmits(["close", "save"]);

const localJob = ref({ title: "", description: "" });

const editor = useEditor({
  content: "",
  extensions: [StarterKit],
  onUpdate: ({ editor }) => {
    localJob.value.description = editor.getHTML();
  },
});

// Modal açıldığında veriyi yükle
watch(
  () => props.isOpen,
  (newVal) => {
    if (newVal) {
      localJob.value = { ...props.jobData };
      editor.value?.commands.setContent(localJob.value.description || "");
    }
  },
);

const handleSave = () => {
  if (localJob.value.title) emit("save", { ...localJob.value });
};

onBeforeUnmount(() => editor.value?.destroy());
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 5000;
}
.modal-card {
  background: white;
  width: 90%;
  max-width: 700px;
  border-radius: 16px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  max-height: 90vh;
}
.modal-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.modal-body {
  padding: 20px;
  overflow-y: auto;
  text-align: left;
}
.input-group {
  margin-bottom: 20px;
}
.input-group label {
  display: block;
  font-weight: 700;
  margin-bottom: 8px;
}
.input-group input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-sizing: border-box;
}
.editor-toolbar {
  padding: 8px;
  background: #f8fafc;
  border: 1px solid #ddd;
  border-bottom: none;
  border-radius: 8px 8px 0 0;
  display: flex;
  gap: 5px;
}
.editor-toolbar button {
  padding: 5px 10px;
  cursor: pointer;
  border: 1px solid #ccc;
  background: white;
  border-radius: 4px;
}
.editor-toolbar button.is-active {
  background: #7f2423;
  color: white;
}
.rich-editor {
  border: 1px solid #ddd;
  padding: 15px;
  min-height: 200px;
  border-radius: 0 0 8px 8px;
}
:deep(.ProseMirror) {
  outline: none;
}
.modal-footer {
  padding: 20px;
  border-top: 1px solid #eee;
  display: flex;
  gap: 10px;
}
.btn-save {
  flex: 2;
  background: #7f2423;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  font-weight: 700;
  cursor: pointer;
}
.btn-cancel {
  flex: 1;
  background: #eee;
  border: none;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
}
</style>
