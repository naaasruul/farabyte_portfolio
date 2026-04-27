<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import { Menu, X, Code2 } from 'lucide-vue-next';

const isMenuOpen = ref(false);
const isScrolled = ref(false);

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});

const navLinks = [
  { name: 'Home', href: '#' },
  { name: 'Projects', href: '#projects' },
  { name: 'Testimonials', href: '#testimonials' },
  { name: 'Contact', href: '#contact' },
];
</script>

<template>
  <nav 
    :class="[
      'fixed top-0 z-50 w-full transition-all duration-300 px-6 py-4',
      isScrolled ? 'bg-white/80 backdrop-blur-md shadow-sm border-b border-slate-100' : 'bg-transparent'
    ]"
  >
    <div class="container mx-auto flex items-center justify-between">
      <!-- Logo -->
      <a href="#" class="flex items-center gap-2 text-2xl font-bold tracking-tight text-slate-900">
        <div class="rounded-lg bg-blue-600 p-1.5 text-white">
          <Code2 :size="24" />
        </div>
        <span>Farabyte</span>
      </a>

      <!-- Desktop Nav -->
      <div class="hidden items-center gap-8 md:flex">
        <a 
          v-for="link in navLinks" 
          :key="link.name"
          :href="link.href"
          class="text-sm font-medium text-slate-600 transition-colors hover:text-blue-600"
        >
          {{ link.name }}
        </a>
        <a 
          href="#contact" 
          class="rounded-full bg-blue-600 px-5 py-2.5 text-sm font-semibold text-white transition-all hover:bg-blue-700 hover:shadow-lg active:scale-95"
        >
          Let's Build
        </a>
      </div>

      <!-- Mobile Toggle -->
      <button 
        @click="toggleMenu"
        class="rounded-lg p-2 text-slate-600 md:hidden active:bg-slate-100 transition-colors"
      >
        <Menu v-if="!isMenuOpen" :size="24" />
        <X v-else :size="24" />
      </button>
    </div>

    <!-- Mobile Menu -->
    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-4"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-4"
    >
      <div 
        v-if="isMenuOpen" 
        class="absolute left-0 top-full w-full border-b border-slate-100 bg-white p-6 shadow-xl md:hidden"
      >
        <div class="flex flex-col gap-4">
          <a 
            v-for="link in navLinks" 
            :key="link.name"
            :href="link.href"
            @click="isMenuOpen = false"
            class="text-lg font-medium text-slate-600"
          >
            {{ link.name }}
          </a>
          <a 
            href="#contact" 
            @click="isMenuOpen = false"
            class="mt-2 block w-full rounded-xl bg-blue-600 py-3 text-center font-semibold text-white"
          >
            Let's Build
          </a>
        </div>
      </div>
    </Transition>
  </nav>
</template>
