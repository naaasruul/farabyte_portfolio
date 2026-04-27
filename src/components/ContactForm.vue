<script setup lang="ts">
import { ref, reactive } from 'vue';
import { Send, CheckCircle2, Loader2, Mail, User, MessageSquare } from 'lucide-vue-next';

const formStatus = ref<'idle' | 'loading' | 'success'>('idle');

const formData = reactive({
  name: '',
  email: '',
  message: ''
});

const submitForm = async () => {
  if (!formData.name || !formData.email || !formData.message) return;
  
  formStatus.value = 'loading';
  
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 2000));
  
  formStatus.value = 'success';
  formData.name = '';
  formData.email = '';
  formData.message = '';

  // Reset after 5 seconds
  setTimeout(() => {
    formStatus.value = 'idle';
  }, 5000);
};
</script>

<template>
  <section id="contact" class="bg-white py-24 md:py-32">
    <div class="container mx-auto px-6">
      <div class="mx-auto max-w-5xl overflow-hidden rounded-[40px] bg-slate-900 shadow-2xl">
        <div class="grid lg:grid-cols-2">
          <!-- Left: Info -->
          <div class="relative p-10 md:p-20 text-white flex flex-col justify-between overflow-hidden">
            <div class="absolute inset-0 -z-10 bg-[radial-gradient(45%_45%_at_50%_0%,#3b82f630_0,transparent_100%)]"></div>
            
            <div>
              <h2 class="text-xs font-bold uppercase tracking-widest text-blue-400 mb-4">Let's Connect</h2>
              <h3 class="text-4xl font-black tracking-tight md:text-5xl mb-8 leading-tight">
                Ready to build <br/> something amazing?
              </h3>
              <p class="text-lg text-slate-400 max-w-sm mb-12">
                We're excited to learn about your business and how we can help you grow through innovation.
              </p>
            </div>

            <div class="space-y-6">
              <div class="flex items-center gap-4 text-slate-300">
                <div class="rounded-full bg-slate-800 p-3 text-blue-400">
                  <Mail :size="20" />
                </div>
                <span class="font-medium">projects@farabyte.com</span>
              </div>
              <div class="flex items-center gap-4 text-slate-300">
                <div class="rounded-full bg-slate-800 p-3 text-blue-400">
                  <User :size="20" />
                </div>
                <span class="font-medium">Free Discovery Consultation</span>
              </div>
            </div>
          </div>

          <!-- Right: Form -->
          <div class="bg-white p-10 md:p-20">
            <Transition name="fade" mode="out-in">
              <div v-if="formStatus === 'success'" class="flex h-full flex-col items-center justify-center text-center">
                <div class="mb-6 rounded-full bg-green-50 p-6 text-green-500">
                  <CheckCircle2 :size="80" />
                </div>
                <h4 class="text-3xl font-black text-slate-900 mb-4">Message Sent!</h4>
                <p class="text-slate-600 mb-8 max-w-xs">
                  Thank you for reaching out. A digital strategist from Farabyte will contact you within 24 hours.
                </p>
                <button 
                  @click="formStatus = 'idle'"
                  class="text-sm font-bold text-blue-600 underline underline-offset-4"
                >
                  Send another message
                </button>
              </div>

              <form v-else @submit.prevent="submitForm" class="space-y-6">
                <!-- Name Input -->
                <div class="group relative">
                  <label class="mb-2 block text-xs font-bold uppercase tracking-widest text-slate-400 group-focus-within:text-blue-600 transition-colors">
                    Your Name
                  </label>
                  <div class="relative">
                    <User class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-300 group-focus-within:text-blue-600 transition-colors" :size="20" />
                    <input 
                      v-model="formData.name"
                      type="text" 
                      placeholder="Jane Doe"
                      required
                      class="w-full rounded-2xl border-2 border-slate-100 bg-slate-50 py-4 pl-12 pr-4 font-medium text-slate-900 outline-none transition-all placeholder:text-slate-300 hover:border-slate-200 focus:border-blue-600 focus:bg-white focus:shadow-lg focus:shadow-blue-500/5 group-focus-within:border-blue-600"
                    />
                  </div>
                </div>

                <!-- Email Input -->
                <div class="group relative">
                  <label class="mb-2 block text-xs font-bold uppercase tracking-widest text-slate-400 group-focus-within:text-blue-600 transition-colors">
                    Work Email
                  </label>
                  <div class="relative">
                    <Mail class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-300 group-focus-within:text-blue-600 transition-colors" :size="20" />
                    <input 
                      v-model="formData.email"
                      type="email" 
                      placeholder="jane@company.com"
                      required
                      class="w-full rounded-2xl border-2 border-slate-100 bg-slate-50 py-4 pl-12 pr-4 font-medium text-slate-900 outline-none transition-all placeholder:text-slate-300 hover:border-slate-200 focus:border-blue-600 focus:bg-white focus:shadow-lg focus:shadow-blue-500/5 group-focus-within:border-blue-600"
                    />
                  </div>
                </div>

                <!-- Message Input -->
                <div class="group relative">
                  <label class="mb-2 block text-xs font-bold uppercase tracking-widest text-slate-400 group-focus-within:text-blue-600 transition-colors">
                    Your Project Details
                  </label>
                  <div class="relative">
                    <MessageSquare class="absolute left-4 top-5 text-slate-300 group-focus-within:text-blue-600 transition-colors" :size="20" />
                    <textarea 
                      v-model="formData.message"
                      rows="4" 
                      placeholder="Tell us about your mission..."
                      required
                      class="w-full rounded-2xl border-2 border-slate-100 bg-slate-50 py-4 pl-12 pr-4 font-medium text-slate-900 outline-none transition-all placeholder:text-slate-300 hover:border-slate-200 focus:border-blue-600 focus:bg-white focus:shadow-lg focus:shadow-blue-500/5 group-focus-within:border-blue-600"
                    ></textarea>
                  </div>
                </div>

                <!-- Submit Button -->
                <button 
                  type="submit"
                  :disabled="formStatus === 'loading'"
                  class="group flex w-full items-center justify-center gap-3 rounded-2xl bg-blue-600 py-5 text-lg font-bold text-white transition-all hover:bg-blue-700 hover:shadow-xl active:scale-[0.98] disabled:opacity-70 disabled:cursor-not-allowed"
                >
                  <span v-if="formStatus === 'loading'" class="flex items-center gap-2">
                    <Loader2 class="animate-spin" :size="24" />
                    Transmitting...
                  </span>
                  <span v-else class="flex items-center gap-2">
                    Send Message
                    <Send class="transition-transform group-hover:translate-x-1 group-hover:-translate-y-1" :size="20" />
                  </span>
                </button>
              </form>
            </Transition>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: all 0.5s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>
