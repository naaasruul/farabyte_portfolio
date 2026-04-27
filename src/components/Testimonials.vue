<script setup lang="ts">
import { Quote, Star } from 'lucide-vue-next';

interface Testimonial {
  id: number;
  content: string;
  author: string;
  role: string;
  company: string;
  image: string;
}

const testimonials: Testimonial[] = [
  {
    id: 1,
    content: "Farabyte turned our complex requirements into a beautifully simple app. Their attention to detail and commitment to our long-term success is unmatched.",
    author: "Sarah Jenkins",
    role: "CPD Retail Group",
    company: "CPD Retail",
    image: "https://i.pravatar.cc/150?u=sarah"
  },
  {
    id: 2,
    content: "The best tech partner we've ever worked with. They don't just deliver code; they deliver value and innovation that actually helped us grow our SME faster.",
    author: "Michael Chen",
    role: "Operations Director",
    company: "FlexLogistics",
    image: "https://i.pravatar.cc/150?u=michael"
  },
  {
    id: 3,
    content: "Exceptional quality at an affordable price. Farabyte's custom solutions gave us the competitive edge we needed in a crowded digital marketplace.",
    author: "David Miller",
    role: "Founder",
    company: "WellnessOne",
    image: "https://i.pravatar.cc/150?u=david"
  }
];
</script>

<template>
  <section id="testimonials" class="bg-slate-50 py-24 md:py-32">
    <div class="container mx-auto px-6">
      <div class="text-center mb-20">
        <h2 class="text-xs font-bold uppercase tracking-widest text-blue-600 mb-4">Success Stories</h2>
        <h3 class="text-4xl font-black tracking-tight text-slate-900 md:text-5xl">
          What Our Partners Say
        </h3>
      </div>

      <div class="grid gap-8 lg:grid-cols-3">
        <div 
          v-for="testimonial in testimonials" 
          :key="testimonial.id"
          class="flex flex-col rounded-3xl bg-white p-10 shadow-sm border border-slate-100 transition-all hover:shadow-xl group"
        >
          <div class="mb-8 text-blue-600 group-hover:scale-110 transition-transform">
            <Quote :size="40" :stroke-width="1.5" />
          </div>
          
          <div class="flex gap-1 mb-6">
            <Star v-for="i in 5" :key="i" :size="16" class="fill-yellow-400 text-yellow-400" />
          </div>

          <p class="text-xl leading-relaxed text-slate-700 font-medium mb-10 italic">
            "{{ testimonial.content }}"
          </p>

          <div class="mt-auto flex items-center gap-4 border-t border-slate-100 pt-8">
            <img 
              :src="testimonial.image" 
              :alt="testimonial.author" 
              class="h-14 w-14 rounded-full object-cover border-2 border-white shadow-md"
            />
            <div>
              <h4 class="font-bold text-slate-900 leading-none mb-1">{{ testimonial.author }}</h4>
              <p class="text-sm text-slate-500">{{ testimonial.role }} @ {{ testimonial.company }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
