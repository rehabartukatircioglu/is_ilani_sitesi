<template>
  <div
    :class="['drawer-overlay', { 'is-open': isOpen }]"
    @click.self="$emit('close')"
  >
    <div class="drawer-content">
      <div class="drawer-header">
        <button class="close-btn" @click="$emit('close')">✕</button>
        <span class="category-tag">İŞ İLANI DETAYI</span>
        <h2>{{ job?.title }}</h2>
        <div class="header-line"></div>
      </div>

      <div class="drawer-body">
        <div class="full-description" v-html="job?.description"></div>
      </div>

      <div class="drawer-footer">
        <a :href="mailLink" class="btn-primary-apply">Başvuru İlet</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  isOpen: { type: Boolean, required: true },
  job: { type: Object, default: null },
});

defineEmits(["close"]);

const mailLink = computed(() => {
  if (!props.job) return "#";
  const subject = encodeURIComponent(`${props.job.title} - İş Başvurusu`);
  const body = encodeURIComponent(
    `${props.job.title} ilanı için uygun olduğunu düşündüğüm kişinin bilgilerini ilginize sunarım.\n\nSaygılarımla`,
  );
  return `mailto:ik@kalkinma.com.tr?subject=${subject}&body=${body}`;
});
</script>

<style scoped>
.drawer-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(15, 23, 42, 0.6);
  backdrop-filter: blur(4px);
  z-index: 9000;
  visibility: hidden;
  opacity: 0;
  transition: 0.3s;
}
.drawer-overlay.is-open {
  visibility: visible;
  opacity: 1;
}
.drawer-content {
  position: absolute;
  top: 0;
  right: -550px;
  width: 100%;
  max-width: 500px;
  height: 100vh;
  background: white;
  display: flex;
  flex-direction: column;
  transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: -10px 0 30px rgba(0, 0, 0, 0.15);
}
.drawer-overlay.is-open .drawer-content {
  right: 0;
}
.drawer-header {
  padding: 40px 30px 20px 30px;
  position: relative;
  flex-shrink: 0;
  text-align: left;
}
.close-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  background: #f1f5f9;
  border: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  cursor: pointer;
  color: #64748b;
  font-weight: bold;
}
.category-tag {
  color: #e52e2d;
  font-weight: 800;
  font-size: 0.75rem;
  letter-spacing: 1px;
}
h2 {
  margin: 12px 0;
  color: #0f172a;
  font-size: 1.6rem;
  line-height: 1.3;
  font-weight: 800;
}
.header-line {
  height: 1px;
  background: #f1f5f9;
  width: 100%;
  margin-top: 10px;
}
.drawer-body {
  flex: 1;
  overflow-y: auto;
  padding: 20px 30px;
  text-align: left;
  scrollbar-gutter: stable;
}
.drawer-body::-webkit-scrollbar {
  width: 6px;
}
.drawer-body::-webkit-scrollbar-track {
  background: #f8fafc;
}
.drawer-body::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 10px;
}
.drawer-body::-webkit-scrollbar-thumb:hover {
  background: #7f2423;
}
.full-description {
  color: #334155;
  line-height: 1.8;
  font-size: 1.05rem;
}
:deep(.full-description ul) {
  padding-left: 20px;
  margin: 15px 0;
  list-style-type: disc !important;
}
:deep(.full-description li) {
  margin-bottom: 8px;
  display: list-item !important;
}
:deep(.full-description p) {
  margin-bottom: 14px;
}
.drawer-footer {
  padding: 25px 30px 40px 30px;
  border-top: 1px solid #f1f5f9;
  background: white;
  flex-shrink: 0;
}
.btn-primary-apply {
  display: block;
  width: 100%;
  background: #e52e2d;
  color: white;
  text-align: center;
  text-decoration: none;
  padding: 16px;
  border-radius: 10px;
  font-weight: 700;
  font-size: 1.1rem;
  transition: background 0.2s;
}
.btn-primary-apply:hover {
  background: #7f2423;
}
</style>
