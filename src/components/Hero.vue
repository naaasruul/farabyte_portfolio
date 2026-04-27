<script setup lang="ts">
import { ArrowRight, Sparkles } from 'lucide-vue-next';
</script>

<template>
  <section class="relative overflow-hidden bg-slate-50 pb-24 pt-48 md:pb-32 md:pt-56">
    <!-- Abstract Background Pattern -->
    <div class="absolute inset-0 -z-10 bg-[radial-gradient(45%_45%_at_50%_50%,#3b82f610_0,transparent_100%)]"></div>
    <div class="absolute left-1/2 top-0 -z-10 -translate-x-1/2 blur-3xl opacity-20">
      <div class="h-[400px] w-[800px] bg-gradient-to-r from-blue-400 to-indigo-500 rounded-full"></div>
    </div>

    <div class="container mx-auto px-6 text-center">
      <div class="inline-flex items-center gap-2 rounded-full border border-blue-100 bg-blue-50/50 px-4 py-1.5 text-sm font-medium text-blue-600 mb-8">
        <Sparkles :size="16" />
        <span>New: Premium SME Digital Solutions</span>
      </div>
      
      <h1 class="mx-auto max-w-4xl text-5xl font-black leading-[1.1] tracking-tight text-slate-900 md:text-7xl">
        Building the Digital Future for <span class="bg-gradient-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent">SMEs</span>
      </h1>
      
      <p class="mx-auto mt-8 max-w-2xl text-lg leading-relaxed text-slate-600 md:text-xl">
        High-quality, innovative, and affordable web and mobile solutions tailored for growth. At Farabyte, we don't just build apps, we build long-term relationships.
      </p>

      <div class="mt-12 flex flex-col items-center justify-center gap-4 sm:flex-row">
        <a 
          href="#projects" 
          class="group flex w-full items-center justify-center gap-2 rounded-full bg-blue-600 px-8 py-4 text-lg font-bold text-white transition-all hover:bg-blue-700 hover:shadow-xl sm:w-auto"
        >
          View Our Work
          <ArrowRight :size="20" class="transition-transform group-hover:translate-x-1" />
        </a>
        <a 
          href="#contact" 
          class="w-full rounded-full border-2 border-slate-200 bg-white px-8 py-4 text-lg font-bold text-slate-700 transition-all hover:border-blue-600 hover:text-blue-600 sm:w-auto"
        >
          Book a Discovery Call
        </a>
      </div>

      <!-- Tech Stack Badges -->
      <div class="mt-20 border-t border-slate-200 pt-16">
        <p class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-8">Expertise In</p>
        <div class="flex flex-wrap justify-center gap-8 opacity-50 grayscale transition-all hover:grayscale-0">
          <span class="text-xl font-bold text-slate-700">Vue.js</span>
          <span class="text-xl font-bold text-slate-700">TypeScript</span>
          <span class="text-xl font-bold text-slate-700">Node.js</span>
          <span class="text-xl font-bold text-slate-700">PostgreSQL</span>
          <span class="text-xl font-bold text-slate-700">AWS</span>
        </div>
      </div>
    </div>
  </section>
</template>
