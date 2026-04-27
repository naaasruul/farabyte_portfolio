<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import Navbar from './components/Navbar.vue';
import Hero from './components/Hero.vue';
import Projects from './components/Projects.vue';
import Testimonials from './components/Testimonials.vue';
import ContactForm from './components/ContactForm.vue';
import ProjectModal from './components/ProjectModal.vue';

// State management for modal
const isModalOpen = ref(false);
const selectedProject = ref<any>(null);

const openProjectModal = (project: any) => {
  selectedProject.value = project;
  isModalOpen.value = true;
};

const closeModal = () => {
  isModalOpen.value = false;
};

// Global Esc key listener for modal
const handleEsc = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isModalOpen.value) {
    closeModal();
  }
};

onMounted(() => {
  window.addEventListener('keydown', handleEsc);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleEsc);
});
</script>

<template>
  <div class="min-h-screen bg-slate-50 font-sans text-slate-900 selection:bg-blue-100 selection:text-blue-900">
    <Navbar />
    
    <main>
      <Hero />
      <Projects @open-details="openProjectModal" />
      <Testimonials />
      <ContactForm />
    </main>

    <footer class="bg-slate-900 py-12 text-slate-400">
      <div class="container mx-auto px-6 text-center">
        <p class="text-sm">
          &copy; {{ new Date().getFullYear() }} Farabyte. All rights reserved.
        </p>
      </div>
    </footer>

    <!-- Teleported Modal -->
    <Teleport to="body">
      <ProjectModal 
        v-if="isModalOpen" 
        :project="selectedProject" 
        @close="closeModal" 
      />
    </Teleport>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
