<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark shadow">
      <div class="container-fluid px-4">
        <RouterLink class="navbar-brand fw-bold" to="/">
          Notes Editor
        </RouterLink>

        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarNav"
          aria-controls="navbarNav"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <RouterLink 
                class="nav-link d-flex align-items-center gap-2" 
                to="/"
                active-class="active"
              >
                <i class="bi bi-house-door-fill"></i> Home
              </RouterLink>
            </li>
            <li class="nav-item">
              <RouterLink 
                class="nav-link d-flex align-items-center gap-2" 
                to="/rate"
                active-class="active"
              >
                <i class="bi bi-star-fill"></i> Rate
              </RouterLink>
            </li>
            <li class="nav-item">
              <RouterLink 
                class="nav-link d-flex align-items-center gap-2" 
                to="/about"
                active-class="active"
              >
                <i class="bi bi-person-circle"></i> About
              </RouterLink>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  </header>

  <main class="container py-4">
    <RouterView />
  </main>
</template>

<style scoped>
.navbar {
  background: #343a40 !important; /* тёмный современный фон */
}

.nav-link {
  color: rgba(255,255,255,0.85) !important;
  transition: all 0.2s;
}

.nav-link:hover {
  color: white !important;
}

.nav-link.active {
  color: white !important;
  font-weight: 600;
  background: rgba(255,255,255,0.15);
  border-radius: 6px;
}

.nav-link i {
  font-size: 1.2rem;
}
</style>