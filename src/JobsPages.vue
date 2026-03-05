<template>
  <div class="job-portal">
    <div class="container">
      <div class="job-stats">
        <strong>{{ jobs.length }}</strong> aktif iş ilanı listeleniyor
      </div>

      <div class="job-grid">
        <JobCard
          v-for="job in jobs"
          :key="job.id || job.title"
          :job="job"
          @open-detail="openDrawer"
        />
      </div>
    </div>

    <JobDrawer
      :is-open="isDrawerOpen"
      :job="selectedJob"
      @close="closeDrawer"
    />
  </div>
</template>

<script setup>
import { ref } from "vue";
// Bileşenleri yeni yerlerinden (components klasörü) çağırıyoruz
import JobCard from "@/components/JobCard.vue";
import JobDrawer from "@/components/JobDrawer.vue";

const props = defineProps({
  jobs: { type: Array, required: true },
});

// Panel ve seçili ilan durumu
const isDrawerOpen = ref(false);
const selectedJob = ref(null);

/**
 * Detay panelini açar ve arka plan kaymasını engeller
 */
const openDrawer = (job) => {
  selectedJob.value = job;
  isDrawerOpen.value = true;
  document.body.style.overflow = "hidden";
};

/**
 * Paneli kapatır ve kaydırmayı normale döndürür
 */
const closeDrawer = () => {
  isDrawerOpen.value = false;
  document.body.style.overflow = "auto";
};
</script>

<style scoped>
.job-portal {
  padding: 40px 0;
  background-color: #f4f7f6;
  min-height: 100vh;
  text-align: left;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.job-stats {
  margin-bottom: 24px;
  color: #64748b;
  font-size: 0.95rem;
  font-weight: 500;
}

.job-grid {
  display: grid;
  /* Ekran genişliğine göre otomatik sığan kart yapısı */
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 24px;
}
</style>
