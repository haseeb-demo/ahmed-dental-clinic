<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Dental Services'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => b.value?.description || `Professional dental care services at ${b.value?.title || 'our clinic'} in ${b.value?.complete_address?.city || 'Karachi'}. Focused on patient comfort and quality procedures.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: title.value
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Brand Colors
const brandVars = {
  '--brand': '#0ea5e9',
  '--brand-dark': '#0284c7',
  '--brand-soft': '#f0f9ff',
  '--brand-ink': '#0369a1'
}

// Navigation State
const mobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Utilities
function cleanString(val: unknown) { return typeof val === 'string' ? val.trim() : '' }
const reviews = computed(() => Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : [])

// Contact Form State
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  if (form.website) return // Honeypot
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry via website')}&body=${encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}\n\nMessage:\n${form.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" :style="brandVars">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand-ink)">{{ b?.title || 'Dental Clinic' }}</a>
        
        <!-- Desktop Nav -->
        <div class="hidden md:flex gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.name }}</a>
          <a href="#contact" class="text-sm font-semibold bg-(--brand) text-white px-4 py-2 rounded-md hover:bg-(--brand-dark)">Contact</a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-t p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="mobileMenuOpen = false">{{ link.name }}</a>
      </div>
    </header>

    <main>
      <!-- Hero -->
      <section id="hero" class="py-16 md:py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold mb-6 text-gray-900">{{ b?.title }}</h1>
          <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing professional dental care and oral health services in {{ b?.complete_address?.city || 'Karachi' }}.</p>
          <div class="flex gap-4 justify-center">
            <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-8 py-3 rounded-md font-semibold hover:bg-(--brand-dark)">Call Now</a>
            <a href="#contact" class="bg-white text-(--brand-ink) border border-(--brand) px-8 py-3 rounded-md font-semibold hover:bg-gray-50">Send Enquiry</a>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div><p class="text-3xl font-bold">{{ b?.review_rating || 'N/A' }}</p><p class="text-sm text-gray-500">Rating</p></div>
          <div><p class="text-3xl font-bold">{{ b?.review_count || 0 }}</p><p class="text-sm text-gray-500">Reviews</p></div>
          <div><p class="text-3xl font-bold">{{ b?.category || 'Dental' }}</p><p class="text-sm text-gray-500">Specialty</p></div>
          <div><p class="text-3xl font-bold truncate">{{ b?.complete_address?.borough || 'Karachi' }}</p><p class="text-sm text-gray-500">Location</p></div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-16">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">Selected reviews</h2>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="rev in reviews.slice(0, 3)" :key="rev.review_id" class="p-6 border rounded-xl bg-white shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <p class="text-sm text-gray-500">{{ rev.Rating }} stars</p>
                </div>
              </div>
              <p class="text-gray-700 italic line-clamp-4">{{ rev.Description || rev.text_original }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="contact" class="py-16 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border shadow-sm">
            <h3 class="text-xl font-bold mb-4">Send a message</h3>
            <div v-if="status === 'success'" class="p-4 bg-green-50 text-green-700 rounded-md">Your email app should have opened with your message. If not, contact us directly.</div>
            <div v-else class="flex flex-col gap-4">
              <input v-model="form.name" type="text" placeholder="Your Name" required class="p-3 border rounded-md" />
              <input v-model="form.email" type="email" placeholder="Your Email" required class="p-3 border rounded-md" />
              <textarea v-model="form.message" placeholder="How can we help?" required class="p-3 border rounded-md min-h-32"></textarea>
              <input type="text" v-model="form.website" tabindex="-1" class="hidden" aria-hidden="true" />
              <button type="submit" class="bg-(--brand) text-white py-3 rounded-md font-bold">Open Email App</button>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-8 text-center text-sm text-gray-500 border-t">
      &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t flex pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-4 text-(--brand-ink) font-bold border-r">Call</a>
      <a :href="b?.link" target="_blank" class="flex-1 text-center py-4 text-(--brand-ink) font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
