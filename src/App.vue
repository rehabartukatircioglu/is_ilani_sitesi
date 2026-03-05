<script setup>
import { ref, onMounted, watch } from "vue";
import AppHeader from "@/components/AppHeader.vue";
import JobsPages from "@/JobsPages.vue"; // Root dizinde olduğunu varsayıyoruz
import AdminPanel from "@/AdminPanel.vue"; // Root dizinde olduğunu varsayıyoruz

// Uygulama Durumları (State)
const isLoggedIn = ref(false);
const showLoginModal = ref(false);
const loginData = ref({ user: "", pass: "" });
const jobs = ref([]);

// Veri Yükleme: Sayfa açıldığında LocalStorage'dan verileri çek
onMounted(() => {
  const savedJobs = localStorage.getItem("kyb_jobs");
  if (savedJobs) {
    const parsed = JSON.parse(savedJobs);
    if (parsed.length > 0) {
      jobs.value = parsed;
      return;
    }
  }
  resetToDefault();
});

// Varsayılan Veriler
const resetToDefault = () => {
  jobs.value = [
    {
      id: 1,
      title: "Frontend Developer",
      description:
        "<p>Vue.js bilen çalışma arkadaşları aranıyor.</p><ul><li>En az 2 yıl tecrübe</li><li>Komponent mimarisine hakim</li></ul>",
    },
    {
      id: 2,
      title: "Backend Developer",
      description: "<p>Node.js ve PostgreSQL tecrübesi olan...</p>",
    },
  ];
};

// Veri İzleme: Jobs değiştiğinde otomatik kaydet
watch(
  jobs,
  (newJobs) => {
    localStorage.setItem("kyb_jobs", JSON.stringify(newJobs));
  },
  { deep: true },
);

// Giriş ve Çıkış İşlemleri
const handleLogin = () => {
  if (loginData.value.user === "admin" && loginData.value.pass === "1234") {
    isLoggedIn.value = true;
    showLoginModal.value = false;
    loginData.value = { user: "", pass: "" };
  } else {
    alert("Kullanıcı adı veya şifre hatalı!");
  }
};

const logout = () => {
  isLoggedIn.value = false;
};

// Admin panelinden gelen güncellemeleri yakala
const updateJobs = (newList) => {
  jobs.value = newList;
};
</script>

<template>
  <div class="app-wrapper">
    <nav class="admin-top-bar">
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
    </nav>

    <AppHeader v-if="!isLoggedIn" />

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
          <p>Lütfen bilgilerinizi giriniz.</p>
        </div>

        <div class="input-group">
          <label>Kullanıcı Adı</label>
          <input v-model="loginData.user" type="text" placeholder="admin" />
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
/* Global Stiller */
:global(body) {
  margin: 0;
  background-color: #f4f7f6;
  font-family: "Inter", "Segoe UI", sans-serif;
  color: #1e293b;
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
}

/* Admin Bar */
.admin-top-bar {
  background: #7f2423;
  padding: 12px 5%;
  display: flex;
  justify-content: flex-end;
  z-index: 1000;
}

.btn-text {
  background: none;
  border: none;
  color: #ffffff;
  cursor: pointer;
  font-weight: 600;
  opacity: 0.9;
  transition: 0.2s;
}

.btn-text:hover {
  opacity: 1;
}

.admin-info {
  display: flex;
  gap: 15px;
  align-items: center;
  font-size: 13px;
  color: white;
}

.status-dot {
  width: 10px;
  height: 10px;
  background: #10b981;
  border-radius: 50%;
  box-shadow: 0 0 10px rgba(16, 185, 129, 0.5);
}

.btn-logout {
  background: rgba(255, 255, 255, 0.15);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 5px 15px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
}

/* Login Modal */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(15, 23, 42, 0.7);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}

.login-card {
  background: white;
  padding: 40px;
  border-radius: 20px;
  width: 100%;
  max-width: 380px;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.2);
  text-align: center;
}

.login-header h3 {
  margin: 10px 0 5px 0;
  font-size: 1.5rem;
}
.login-header p {
  color: #64748b;
  margin-bottom: 25px;
  font-size: 0.9rem;
}

.input-group {
  margin-bottom: 15px;
  text-align: left;
}
.input-group label {
  display: block;
  font-weight: 600;
  margin-bottom: 5px;
  font-size: 0.85rem;
  color: #475569;
}
.input-group input {
  width: 100%;
  padding: 12px;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  box-sizing: border-box;
  font-size: 1rem;
}

.modal-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 20px;
}
.btn-primary {
  background: #e52e2d;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
}
.btn-secondary {
  background: none;
  border: none;
  color: #64748b;
  cursor: pointer;
  font-size: 0.9rem;
}
</style>
