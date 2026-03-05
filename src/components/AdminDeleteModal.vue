<template>
  <div v-if="isOpen" class="modal-overlay" @click.self="$emit('close')">
    <div class="confirm-card">
      <div class="icon">⚠️</div>
      <h3>Emin misiniz?</h3>
      <p>Bu ilan kalıcı olarak silinecektir.</p>
      <div class="actions">
        <button @click="$emit('confirm')" class="btn-confirm">Evet, Sil</button>
        <button @click="$emit('close')" class="btn-cancel">Vazgeç</button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps(["isOpen"]);
defineEmits(["close", "confirm"]);
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 6000;
}
.confirm-card {
  background: white;
  padding: 30px;
  border-radius: 16px;
  width: 320px;
  text-align: center;
}
.icon {
  font-size: 40px;
  margin-bottom: 10px;
}
.actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 20px;
}
.btn-confirm {
  background: #e52e2d;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  font-weight: 700;
  cursor: pointer;
}
.btn-cancel {
  background: none;
  border: none;
  color: #64748b;
  cursor: pointer;
}
</style>
