<template>
  <div class="admin-view">
    <div class="container admin-container">
      <div class="admin-header">
        <h2>İlan Yönetim Paneli</h2>
      </div>

      <div class="card add-form">
        <h3 style="margin-top: 0">
          {{ isEditing ? "İlanı Düzenle" : "Yeni İlan Ekle" }}
        </h3>
        <input
          v-model="currentJob.title"
          placeholder="İş Başlığı (Örn: Frontend Developer)"
        />
        <textarea
          v-model="currentJob.description"
          placeholder="İş Açıklaması..."
        ></textarea>

        <div class="form-actions">
          <button @click="saveJob" class="btn-save">
            {{ isEditing ? "Değişiklikleri Kaydet" : "İlanı Yayınla" }}
          </button>
          <button v-if="isEditing" @click="cancelEdit" class="btn-cancel">
            İptal Et
          </button>
        </div>
      </div>

      <div class="job-list-admin">
        <div
          v-for="(job, index) in jobs"
          :key="job.id || index"
          class="admin-card"
        >
          <div class="info">
            <strong>{{ job.title }}</strong>
            <p>{{ job.description }}</p>
          </div>
          <div class="card-actions">
            <button @click="editJob(index)" class="btn-edit">Düzenle</button>
            <button @click="confirmDelete(index)" class="btn-del">Sil</button>
          </div>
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
        <h3>İlanı Sil?</h3>
        <p>
          <strong>"{{ jobs[deleteTargetIndex]?.title }}"</strong> başlıklı ilan
          kalıcı olarak silinecektir. Bu işlemi geri alamazsınız.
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
import { ref } from "vue";
const props = defineProps(["jobs"]);
const emit = defineEmits(["update:jobs"]);

const isEditing = ref(false);
const editingIndex = ref(-1);
const currentJob = ref({ title: "", description: "" });

// Silme Onay Durumları
const showDeleteModal = ref(false);
const deleteTargetIndex = ref(-1);

const saveJob = () => {
  if (currentJob.value.title.trim() && currentJob.value.description.trim()) {
    const newList = [...props.jobs];
    if (isEditing.value) {
      newList[editingIndex.value] = { ...currentJob.value };
    } else {
      newList.unshift({ ...currentJob.value, id: Date.now() });
    }
    emit("update:jobs", newList);
    cancelEdit();
  } else {
    alert("Alanları doldurun.");
  }
};

const editJob = (index) => {
  isEditing.value = true;
  editingIndex.value = index;
  currentJob.value = { ...props.jobs[index] };
  window.scrollTo({ top: 0, behavior: "smooth" });
};

// Tarayıcı confirm() yerine modalı açan fonksiyon
const confirmDelete = (index) => {
  deleteTargetIndex.ref = index; // Hedefi belirle
  deleteTargetIndex.value = index;
  showDeleteModal.value = true; // Modalı göster
};

// Gerçek silme işlemini yapan fonksiyon
const executeDelete = () => {
  const newList = [...props.jobs];
  newList.splice(deleteTargetIndex.value, 1);
  emit("update:jobs", newList);

  if (isEditing.value && editingIndex.value === deleteTargetIndex.value)
    cancelEdit();

  showDeleteModal.value = false; // Modalı kapat
};

const cancelEdit = () => {
  isEditing.value = false;
  editingIndex.value = -1;
  currentJob.value = { title: "", description: "" };
};
</script>

<style scoped>
.admin-view {
  width: 100%;
  text-align: left;
  padding-top: 20px;
}
.admin-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 20px;
}
.card {
  background: white;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  margin-bottom: 25px;
}
.add-form input,
.add-form textarea {
  display: block;
  width: 100%;
  padding: 12px;
  margin-bottom: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-sizing: border-box;
  font-family: inherit;
}

.form-actions {
  display: flex;
  gap: 10px;
}
.btn-save {
  background: #7f2423;
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
}
.btn-cancel {
  background: #f1f2f6;
  color: #2f3542;
  border: 1px solid #ced6e0;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
}

.admin-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 15px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  border-left: 5px solid #7f2423;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}
.info strong {
  display: block;
  font-size: 1.1rem;
  margin-bottom: 8px;
  color: #2d3436;
}
.info p {
  color: #636e72;
  margin: 0;
  font-size: 0.95rem;
  white-space: pre-line;
}

.card-actions {
  display: flex;
  gap: 10px;
  flex-shrink: 0;
}
.btn-edit {
  background: #f1f2f6;
  color: #2d3436;
  border: 1px solid #ddd;
  padding: 8px 15px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
}
.btn-del {
  background: #fff5f5;
  color: #e52e2d;
  border: 1px solid #feb2b2;
  padding: 8px 15px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
}
.btn-del:hover {
  background: #e52e2d;
  color: white;
}

/* --- Özel Silme Modalı UI --- */
.custom-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(15, 23, 42, 0.7);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 3000;
}

.confirm-card {
  background: white;
  padding: 35px;
  border-radius: 20px;
  width: 380px;
  text-align: center;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.3);
}

.confirm-icon {
  font-size: 40px;
  background: #fff5f5;
  width: 70px;
  height: 70px;
  line-height: 70px;
  border-radius: 50%;
  margin: 0 auto 20px auto;
  border: 1px solid #feb2b2;
}

.confirm-card h3 {
  margin: 0 0 10px 0;
  font-size: 1.4rem;
  color: #0f172a;
}
.confirm-card p {
  color: #64748b;
  font-size: 0.95rem;
  line-height: 1.5;
  margin-bottom: 25px;
}

.confirm-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.btn-confirm-delete {
  background: #e52e2d;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}
.btn-confirm-delete:hover {
  background: #c02423;
  transform: translateY(-1px);
}

.btn-confirm-cancel {
  background: transparent;
  border: none;
  color: #64748b;
  padding: 10px;
  font-weight: 500;
  cursor: pointer;
}
.btn-confirm-cancel:hover {
  color: #0f172a;
}
</style>
