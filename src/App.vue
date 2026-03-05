<script setup>
import { ref, onMounted, watch } from "vue";
import AppHeader from "@/components/AppHeader.vue";
import JobsPages from "@/JobsPages.vue";
import AdminPanel from "@/AdminPanel.vue";

const isLoggedIn = ref(false);
const showLoginModal = ref(false);
const loginData = ref({ user: "", pass: "" });
const jobs = ref([]);

// Veri Yükleme: LocalStorage kontrolü
onMounted(() => {
  const savedJobs = localStorage.getItem("kyb_jobs");
  if (savedJobs && JSON.parse(savedJobs).length > 0) {
    jobs.value = JSON.parse(savedJobs);
  } else {
    resetToDefault();
  }
});

const resetToDefault = () => {
  jobs.value = [
    {
      id: 1,
      title: "Frontend Developer",
      description: "Vue.js bilen çalışma arkadaşları aranıyor.",
    },
    {
      id: 2,
      title: "Backend Developer",
      description: "Node.js ve PostgreSQL tecrübesi olan...",
    },
  ];
};

// Veri her değiştiğinde LocalStorage'ı güncelle
watch(
  jobs,
  (newJobs) => {
    localStorage.setItem("kyb_jobs", JSON.stringify(newJobs));
  },
  { deep: true },
);

const handleLogin = () => {
  if (loginData.value.user === "admin" && loginData.value.pass === "1234") {
    isLoggedIn.value = true;
    showLoginModal.value = false;
    loginData.value = { user: "", pass: "" };
  } else {
    alert("Hatalı giriş!");
  }
};

const logout = () => {
  isLoggedIn.value = false;
};

const updateJobs = (newList) => {
  // Reactivity'yi tetiklemek için yeni dizi referansı oluşturuyoruz
  jobs.value = [...newList];
};
</script>

<template>
  <div class="app-wrapper">
    <div class="admin-top-bar">
      <button
        v-if="!isLoggedIn"
        @click="showLoginModal = true"
        class="btn-text"
      >
        Admin Girişi
      </button>
      <div v-else class="admin-info">
        <span class="status-dot"></span>
        <span>Yönetici Paneli Aktif</span>
        <button @click="logout" class="btn-logout">Çıkış Yap</button>
      </div>
    </div>

    <AppHeader />

    <main class="content-area">
      <AdminPanel v-if="isLoggedIn" :jobs="jobs" @update:jobs="updateJobs" />
      <JobsPages v-else :jobs="jobs" />
    </main>

    <div
      v-if="showLoginModal"
      class="modal-overlay"
      @click.self="showLoginModal = false"
    >
      <div class="login-card">
        <div class="login-header">
          <div class="login-icon">🔒</div>
          <h3>Yönetici Girişi</h3>
          <p>Devam etmek için lütfen bilgilerinizi girin.</p>
        </div>

        <div class="input-group">
          <label>Kullanıcı Adı</label>
          <input
            v-model="loginData.user"
            type="text"
            placeholder="Kullanıcı adınızı girin"
          />
        </div>

        <div class="input-group">
          <label>Şifre</label>
          <input
            v-model="loginData.pass"
            type="password"
            placeholder="••••••••"
            @keyup.enter="handleLogin"
          />
        </div>

        <div class="modal-actions">
          <button @click="handleLogin" class="btn-primary">Giriş Yap</button>
          <button @click="showLoginModal = false" class="btn-secondary">
            İptal
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* ÖNEMLİ: Büyük ekrandaki boşluğu bitiren ve sayfayı yukarı çeken CSS */
:global(body) {
  margin: 0 !important;
  display: block !important;
  place-items: initial !important;
  background-color: #f4f7f6;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.app-wrapper {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.content-area {
  flex: 1;
  width: 100%;
  margin-top: 0 !important;
}

.admin-top-bar {
  background: #7f2423;
  padding: 10px 5%;
  display: flex;
  justify-content: flex-end;
  z-index: 100;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.btn-text {
  background: none;
  border: none;
  color: #ffffff;
  cursor: pointer;
  font-weight: 500;
  opacity: 0.9;
  transition: opacity 0.2s;
}

.btn-text:hover {
  opacity: 1;
}

.admin-info {
  display: flex;
  gap: 12px;
  align-items: center;
  font-size: 13px;
  color: white;
}

.status-dot {
  width: 8px;
  height: 8px;
  background: #00cec9;
  border-radius: 50%;
  box-shadow: 0 0 8px #00cec9;
}

.btn-logout {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.3);
  padding: 4px 12px;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-logout:hover {
  background: #e52e2d;
  border-color: #e52e2d;
}

/* --- Modern Login Modal UI --- */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(15, 23, 42, 0.7);
  backdrop-filter: blur(5px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.login-card {
  background: white;
  padding: 40px;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  gap: 20px;
  width: 350px;
  color: #334155;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
}

.login-header {
  text-align: center;
  margin-bottom: 5px;
}

.login-icon {
  font-size: 32px;
  background: #f8fafc;
  width: 60px;
  height: 60px;
  line-height: 60px;
  border-radius: 50%;
  margin: 0 auto 15px auto;
  border: 1px solid #e2e8f0;
}

.login-header h3 {
  margin: 0 0 5px 0;
  font-size: 1.5rem;
  color: #0f172a;
}

.login-header p {
  margin: 0;
  font-size: 0.85rem;
  color: #64748b;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
  text-align: left;
}

.input-group label {
  font-size: 0.85rem;
  font-weight: 600;
  color: #475569;
}

.input-group input {
  padding: 12px 16px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.2s ease;
  background-color: #f8fafc;
}

.input-group input:focus {
  outline: none;
  border-color: #7f2423;
  background-color: white;
  box-shadow: 0 0 0 3px rgba(127, 36, 35, 0.1);
}

.modal-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 10px;
}

.btn-primary {
  background: #e52e2d;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-size: 1rem;
  transition: all 0.2s;
}

.btn-primary:hover {
  background: #7f2423;
  transform: translateY(-1px);
}

.btn-secondary {
  background: transparent;
  border: none;
  color: #64748b;
  padding: 8px;
  cursor: pointer;
  font-weight: 500;
  transition: color 0.2s;
}

.btn-secondary:hover {
  color: #0f172a;
}
</style>
