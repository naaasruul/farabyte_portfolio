<script setup lang="ts">
import { X, ChevronRight, Github } from 'lucide-vue-next';

defineProps<{
  project: {
    title: string;
    description: string;
    longDescription: string;
    techStack: string[];
    image: string;
    link: string;
  } | null
}>();

defineEmits(['close']);
</script>

<template>
  <Transition
    enter-active-class="transition duration-300 ease-out"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition duration-200 ease-in"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <div 
      class="fixed inset-0 z-[60] flex items-center justify-center p-4 md:p-6"
      @click.self="$emit('close')"
    >
      <!-- Backdrop -->
      <div class="absolute inset-0 bg-slate-900/60 backdrop-blur-sm"></div>

      <!-- Modal Content -->
      <Transition
        enter-active-class="transition duration-400 ease-out delay-75"
        enter-from-class="opacity-0 translate-y-8 scale-95"
        enter-to-class="opacity-100 translate-y-0 scale-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="opacity-100 translate-y-0 scale-100"
        leave-to-class="opacity-0 translate-y-8 scale-95"
      >
        <div 
          v-if="project"
          class="relative w-full max-w-4xl overflow-hidden rounded-[40px] bg-white shadow-2xl"
        >
          <!-- Close Button -->
          <button 
            @click="$emit('close')"
            class="absolute right-6 top-6 z-10 rounded-full bg-white/20 p-2 text-white backdrop-blur-md transition-all hover:bg-white/40 hover:scale-110 active:scale-90"
          >
            <X :size="24" />
          </button>

          <div class="grid md:grid-cols-2">
            <!-- Left: Hero Image -->
            <div class="relative h-64 md:h-auto overflow-hidden bg-slate-900">
              <img 
                :src="project.image" 
                :alt="project.title"
                class="h-full w-full object-cover opacity-80"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900 via-transparent to-transparent"></div>
              <div class="absolute bottom-10 left-10 right-10">
                <div class="flex flex-wrap gap-2 mb-4">
                  <span 
                    v-for="tech in project.techStack" 
                    :key="tech"
                    class="rounded-lg bg-blue-600/30 px-3 py-1.5 text-[10px] font-bold uppercase tracking-wider text-white backdrop-blur-sm"
                  >
                    {{ tech }}
                  </span>
                </div>
                <h2 class="text-4xl font-black text-white leading-tight">{{ project.title }}</h2>
              </div>
            </div>

            <!-- Right: Content -->
            <div class="flex flex-col p-10 md:p-14">
              <div class="mb-10">
                <h3 class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-4">Project Overview</h3>
                <p class="text-lg leading-relaxed text-slate-600">
                  {{ project.longDescription }}
                </p>
              </div>

              <div class="mt-auto space-y-4">
                <button 
                  class="flex w-full items-center justify-between rounded-2xl bg-blue-600 p-5 text-lg font-bold text-white transition-all hover:bg-blue-700 hover:shadow-xl hover:shadow-blue-200 active:scale-[0.98]"
                >
                  Visit Live Project
                  <ChevronRight :size="24" />
                </button>
                <button 
                  class="flex w-full items-center justify-center gap-3 rounded-2xl border-2 border-slate-100 bg-white p-5 text-lg font-bold text-slate-600 transition-all hover:border-slate-300 hover:bg-slate-50"
                >
                  <Github :size="22" />
                  View Source Code
                </button>
              </div>
            </div>
          </div>
        </div>
      </Transition>
    </div>
  </Transition>
</template>
