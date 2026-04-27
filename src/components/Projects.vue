<script setup lang="ts">
import { ExternalLink, Plus } from 'lucide-vue-next';

interface Project {
  id: number;
  title: string;
  description: string;
  longDescription: string;
  techStack: string[];
  image: string;
  link: string;
}

const projects: Project[] = [
  {
    id: 1,
    title: 'E-Commerce Platform',
    description: 'A headless commerce solution for a local retail chain.',
    longDescription: 'This project involved building a custom storefront using Vue 3 and a powerful backend with Node.js. It features a real-time inventory system, multi-channel payment integration, and a highly responsive dashboard for store managers.',
    techStack: ['Vue 3', 'Tailwind', 'Node.js', 'PostgreSQL'],
    image: 'https://images.unsplash.com/photo-1557821552-17105176677c?auto=format&fit=crop&q=80&w=800',
    link: '#'
  },
  {
    id: 2,
    title: 'HealthTrack App',
    description: 'Mobile-first wellness tracking for SME employees.',
    longDescription: 'HealthTrack is scaled to help employees maintain their mental and physical health. It provides gamified challenges, integration with wearable devices, and privacy-focused reporting for HR departments.',
    techStack: ['TypeScript', 'Vue 3', 'Firebase', 'PWA'],
    image: 'https://images.unsplash.com/photo-1576091160550-2173bdd99625?auto=format&fit=crop&q=80&w=800',
    link: '#'
  },
  {
    id: 3,
    title: 'LogicFlow SaaS',
    description: 'Automated workflow management tool for logistics.',
    longDescription: 'A robust SaaS application that optimizes logistics routes and automates dispatch schedules. Using sophisticated algorithms, it reduces delivery times by up to 30% for small to medium logistics fleets.',
    techStack: ['Vue 3', 'Go', 'Redis', 'Docker'],
    image: 'https://images.unsplash.com/photo-1580674285054-bed31e145f59?auto=format&fit=crop&q=80&w=800',
    link: '#'
  }
];

defineEmits(['open-details']);
</script>

<template>
  <section id="projects" class="bg-white py-24 md:py-32">
    <div class="container mx-auto px-6">
      <div class="mb-16 flex flex-col items-end justify-between gap-6 md:flex-row">
        <div class="max-w-2xl text-left">
          <h2 class="text-xs font-bold uppercase tracking-widest text-blue-600 mb-4">Our Portfolio</h2>
          <h3 class="text-4xl font-black tracking-tight text-slate-900 md:text-5xl">
            Impactful Solutions for <br/> Modern Businesses
          </h3>
        </div>
        <p class="max-w-md text-slate-600">
          We specialize in high-performance digital products that solve real problems. Here's a glimpse of our latest collaborations.
        </p>
      </div>

      <div class="grid gap-10 md:grid-cols-2 lg:grid-cols-3">
        <div 
          v-for="project in projects" 
          :key="project.id"
          class="group relative overflow-hidden rounded-3xl border border-slate-100 bg-white transition-all hover:-translate-y-2 hover:shadow-2xl hover:shadow-blue-500/10"
        >
          <!-- Image -->
          <div class="aspect-[16/10] overflow-hidden">
            <img 
              :src="project.image" 
              :alt="project.title"
              class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
              referrerpolicy="no-referrer"
            />
          </div>

          <!-- Content -->
          <div class="p-8">
            <div class="flex flex-wrap gap-2 mb-4">
              <span 
                v-for="tech in project.techStack.slice(0, 3)" 
                :key="tech"
                class="rounded-full bg-slate-50 px-3 py-1 text-[10px] font-bold uppercase tracking-wider text-slate-500"
              >
                {{ tech }}
              </span>
            </div>
            
            <h4 class="text-2xl font-bold text-slate-900 mb-2">{{ project.title }}</h4>
            <p class="text-slate-600 mb-6 line-clamp-2">
              {{ project.description }}
            </p>

            <div class="flex items-center justify-between">
              <button 
                @click="$emit('open-details', project)"
                class="inline-flex items-center gap-2 font-bold text-blue-600 hover:text-blue-700 active:scale-95 transition-all"
              >
                View Details
                <Plus :size="18" />
              </button>
              <a :href="project.link" class="text-slate-300 hover:text-slate-900 transition-colors">
                <ExternalLink :size="20" />
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
