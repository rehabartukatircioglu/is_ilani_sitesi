<template>
  <div class="job-portal">
    <div class="container">
      <div class="job-stats">
        <strong>{{ jobs.length }}</strong> aktif iş ilanı listeleniyor
      </div>

      <div class="job-grid">
        <div v-if="jobs.length === 0" style="text-align: left; color: #666">
          Şu an için açık pozisyon bulunmamaktadır.
        </div>

        <div
          v-for="(job, index) in jobs"
          :key="job.id || index"
          class="job-card"
        >
          <div class="card-content">
            <div class="icon-box"><i class="job-icon">💼</i></div>
            <h3>{{ job.title }}</h3>
            <p>{{ job.description }}</p>
          </div>
          <div class="card-footer">
            <a :href="createMailLink(job)" class="apply-button">
              Başvuru İlet <span class="arrow">→</span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from "vue";

// DİKKAT: Artık veriyi kendisi üretmiyor, App.vue'dan hazır alıyor!
const props = defineProps({
  jobs: { type: Array, required: true },
});

const createMailLink = (job) => {
  const subject = encodeURIComponent(`${job.title} - İş İlanı Başvurusu`);
  const body = encodeURIComponent(
    `"${job.title}" ilanı için uygun olduğunu düşündüğüm kişinin bilgilerini ilginize sunarım.\n\nSaygılarımla,`,
  );
  return `mailto:insankaynaklari@kalkinma.com.tr?subject=${subject}&body=${body}`;
};
</script>

<style scoped>
/* Mevcut JobsPages stillerin aynen kalabilir */
.job-portal {
  font-family: "Segoe UI", sans-serif;
  background-color: #f4f7f6;
  min-height: 100vh;
  color: #2d3436;
  padding-top: 20px;
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  text-align: left;
}
.job-stats {
  margin-bottom: 20px;
  font-size: 0.9rem;
  color: #636e72;
}
.job-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 25px;
  padding-bottom: 60px;
}
.job-card {
  background: white;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}
.card-content {
  padding: 30px;
}
.job-card h3 {
  margin: 0 0 10px 0;
  color: #2d3436;
}
.job-card p {
  color: #636e72;
  line-height: 1.6;
  font-size: 0.95rem;
}
.card-footer {
  padding: 20px 30px;
  background: #fafafa;
  border-top: 1px solid #eee;
}
.apply-button {
  text-decoration: none;
  color: #e52e2d;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
}
</style>
