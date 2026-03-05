<template>
  <div class="admin-view">
    <div class="container">
      <div class="admin-header">
        <h2>İlan Yönetimi</h2>
        <button @click="openAddModal" class="btn-new">+ Yeni İlan</button>
      </div>

      <div class="job-list">
        <AdminJobItem
          v-for="(job, index) in jobs"
          :key="job.id || index"
          :job="job"
          @edit="openEditModal(index)"
          @delete="openDeleteConfirm(index)"
        />
      </div>
    </div>

    <AdminJobModal
      :is-open="showFormModal"
      :is-editing="isEditing"
      :job-data="currentJob"
      @close="showFormModal = false"
      @save="handleSaveJob"
    />

    <AdminDeleteModal
      :is-open="showDeleteModal"
      @close="showDeleteModal = false"
      @confirm="executeDelete"
    />
  </div>
</template>

<script setup>
import { ref } from "vue";
import AdminJobItem from "@/components/AdminJobItem.vue";
import AdminJobModal from "@/components/AdminJobModal.vue";
import AdminDeleteModal from "@/components/AdminDeleteModal.vue";

const props = defineProps(["jobs"]);
const emit = defineEmits(["update:jobs"]);

const showFormModal = ref(false);
const showDeleteModal = ref(false);
const isEditing = ref(false);
const editingIndex = ref(-1);
const deleteIndex = ref(-1);
const currentJob = ref({ title: "", description: "" });

const openAddModal = () => {
  isEditing.value = false;
  currentJob.value = { title: "", description: "" };
  showFormModal.value = true;
};

const openEditModal = (index) => {
  isEditing.value = true;
  editingIndex.value = index;
  currentJob.value = { ...props.jobs[index] };
  showFormModal.value = true;
};

const handleSaveJob = (jobData) => {
  const newList = [...props.jobs];
  if (isEditing.value) newList[editingIndex.value] = jobData;
  else newList.unshift({ ...jobData, id: Date.now() });

  emit("update:jobs", newList);
  showFormModal.value = false;
};

const openDeleteConfirm = (index) => {
  deleteIndex.value = index;
  showDeleteModal.value = true;
};

const executeDelete = () => {
  const newList = [...props.jobs];
  newList.splice(deleteIndex.value, 1);
  emit("update:jobs", newList);
  showDeleteModal.value = false;
};
</script>

<style scoped>
.admin-view {
  padding: 40px 0;
  background: #f8fafc;
  min-height: 100vh;
}
.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}
.admin-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}
.btn-new {
  background: #7f2423;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 700;
  cursor: pointer;
}
</style>
