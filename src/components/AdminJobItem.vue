<template>
  <div class="admin-card">
    <div class="info">
      <strong>{{ job.title }}</strong>
      <div class="truncate-text" v-html="job.description"></div>
    </div>
    <div class="card-actions">
      <button @click="$emit('edit')" class="btn-edit">Düzenle</button>
      <button @click="$emit('delete')" class="btn-del">Sil</button>
    </div>
  </div>
</template>

<script setup>
defineProps(["job"]);
defineEmits(["edit", "delete"]);
</script>

<style scoped>
.admin-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-left: 6px solid #7f2423;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}
.info {
  flex: 1;
  text-align: left;
  overflow: hidden;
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
  gap: 10px;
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
</style>
