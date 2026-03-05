<template>
  <div class="job-card">
    <div class="card-content">
      <div class="icon-box">💼</div>
      <h3>{{ job.title }}</h3>
      <div class="description-preview" v-html="job.description"></div>
    </div>
    <div class="card-footer">
      <button @click="$emit('open-detail', job)" class="detail-button">
        Detayları Gör
      </button>
      <a :href="mailLink" class="apply-link">Başvuru İlet →</a>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  job: { type: Object, required: true },
});

defineEmits(["open-detail"]);

const mailLink = computed(() => {
  const subject = encodeURIComponent(`${props.job.title} - İş Başvurusu`);
  const body = encodeURIComponent(
    `${props.job.title} ilanı için uygun olduğunu düşündüğüm kişinin bilgilerini ilginize sunarım.\n\nSaygılarımla`,
  );
  return `mailto:ik@kalkinma.com.tr?subject=${subject}&body=${body}`;
});
</script>

<style scoped>
.job-card {
  background: white;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  border: 1px solid #e2e8f0;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
  overflow: hidden;
}
.job-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 20px rgba(0, 0, 0, 0.08);
}
.card-content {
  padding: 24px;
  flex-grow: 1;
  text-align: left;
}
.icon-box {
  background: #fff5f5;
  width: 44px;
  height: 44px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  margin-bottom: 16px;
}
h3 {
  margin: 0 0 12px 0;
  color: #0f172a;
  font-size: 1.25rem;
  font-weight: 700;
  line-height: 1.4;
}
.description-preview {
  color: #64748b;
  font-size: 0.9rem;
  line-height: 1.6;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.description-preview :deep(p) {
  margin: 0;
  display: inline;
}
.card-footer {
  padding: 16px 24px;
  border-top: 1px solid #f1f5f9;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #fafbfc;
}
.detail-button {
  background: none;
  border: none;
  color: #64748b;
  font-weight: 700;
  cursor: pointer;
  font-size: 0.85rem;
}
.apply-link {
  text-decoration: none;
  color: #e52e2d;
  font-weight: 800;
  font-size: 0.85rem;
}
</style>
