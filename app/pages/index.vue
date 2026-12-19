<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineOgImage,
  definePageMeta
} from '#imports'

/**
 * PAGE CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source for business facts
const b = computed(() => live.value || null)

// Helper functions for safe data access
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function formatPhone(phone: string): string {
  const cleaned = phone.replace(/\D/g, '')
  if (cleaned.length === 10) {
    return `(${cleaned.slice(0, 3)}) ${cleaned.slice(3, 6)}-${cleaned.slice(6)}`
  }
  return phone
}

// Business Archetype Logic
const businessName = computed(() => cleanString(b.value?.title) || 'RoofCore Supply')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const category = computed(() => cleanString(b.value?.category) || 'Roofing supply store')

/**
 * SEO & STRUCTURED DATA
 */
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Find professional-grade roofing materials at ${businessName.value}. Serving ${city.value}, California with high-quality supplies and accessible service.`,
  ogTitle: `${businessName.value} | Premium Roofing Supplies`,
  ogDescription: `Your trusted source for professional roofing materials in Fresno. Accessible entrance and parking available.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || 'P St',
      addressLocality: b.value?.complete_address?.city || 'Fresno',
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '93721',
      addressCountry: b.value?.complete_address?.country || 'US',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone,
    image: 'https://images.unsplash.com/photo-1632759162352-f109483b0350?q=80&w=1200&auto=format&fit=crop'
  })
])

/**
 * STATE MANAGEMENT
 */
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const closeMenu = () => { isMenuOpen.value = false }

/**
 * CONTACT FORM LOGIC
 */
const handleContact = () => {
  if (formStatus.value === 'sending') return

  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    return
  }

  formStatus.value = 'sending'

  // Prepare Mailto
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const recipient = b.value?.emails?.[0] || 'info@roofcoresupply.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Simulate process and open mail app
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

/**
 * COMPUTED SECTIONS
 */
const accessibilityOptions = computed(() => {
  const group = safeArray(b.value?.about).find(g => g.id === 'accessibility')
  return safeArray(group?.options).filter(o => o.enabled)
})

const hasLocation = computed(() => {
  return b.value?.latitude && (b.value?.longitude || b.value?.longtitude)
})

const googleMapsEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (!lat || !lng) return ''
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME_DIRECTLY&q=${lat},${lng}`
})

const googleMapsLink = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (!lat || !lng) return b.value?.link || ''
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
})
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans bg-white text-slate-900 selection:bg-slate-200"
       :style="{
         '--brand': '#0f172a',
         '--brand-dark': '#020617',
         '--brand-soft': '#f1f5f9',
         '--brand-ink': '#1e293b'
       }">
    
    <a href="#main-content" 
       class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md outline-hidden focus:ring-2 focus:ring-slate-900">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
            <UIcon name="i-lucide-home" class="text-white size-5" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Supplies</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">
            Contact Us
          </a>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-slate-600 outline-hidden"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu"
                aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <nav v-if="isMenuOpen" 
             id="mobile-menu"
             class="md:hidden bg-white border-b border-slate-100 px-4 py-6 flex flex-col gap-4 shadow-xl">
          <a href="#about" @click="closeMenu" class="text-lg font-semibold py-2">About</a>
          <a href="#services" @click="closeMenu" class="text-lg font-semibold py-2">Supplies</a>
          <a href="#location" @click="closeMenu" class="text-lg font-semibold py-2">Location</a>
          <a href="#contact" @click="closeMenu" class="w-full text-center py-3 rounded-lg bg-(--brand) text-white font-bold">Contact Us</a>
        </nav>
      </Transition>
    </header>

    <main id="main-content" class="grow">
      
      <!-- HERO -->
      <section class="relative overflow-hidden bg-slate-50 pt-16 pb-20 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 relative z-10 grid lg:grid-cols-2 gap-12 items-center">
          <div class="max-w-2xl">
            <UBadge v-if="category" color="white" variant="solid" class="mb-6 px-3 py-1 text-slate-600 font-medium border border-slate-200 shadow-xs">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
              {{ businessName }}
            </h1>
            <p class="mt-8 text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty">
              Premium roofing materials and hardware for Fresno's construction professionals. We supply high-quality shingles, underlayment, and essentials to keep your projects on schedule.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-xl font-bold shadow-lg hover:bg-(--brand-dark) transition-all flex items-center gap-2 group">
                Request a Quote
                <UIcon name="i-lucide-arrow-right" class="size-5 group-hover:translate-x-1 transition-transform" />
              </a>
              <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-8 py-4 bg-white text-slate-900 border border-slate-200 rounded-xl font-bold hover:bg-slate-50 transition-all">
                {{ formatPhone(b.phone) }}
              </a>
            </div>
          </div>
          <div class="hidden lg:block relative h-[500px]">
            <div class="absolute inset-0 bg-(--brand) rounded-3xl rotate-2 opacity-5 scale-105"></div>
            <img 
              src="https://images.unsplash.com/photo-1632759162352-f109483b0350?q=80&w=1200&auto=format&fit=crop"
              alt="Close up of high quality grey roofing shingles"
              class="w-full h-full object-cover rounded-3xl shadow-2xl relative z-10"
              fetchpriority="high"
              loading="eager"
              decoding="async"
            />
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / ACCESSIBILITY -->
      <section v-if="accessibilityOptions.length > 0" class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-wrap items-center justify-center gap-8 md:gap-16">
            <div v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-3 text-slate-600">
              <div class="size-10 rounded-full bg-slate-50 flex items-center justify-center">
                <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink)" />
              </div>
              <span class="font-medium">{{ opt.name }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT / INTRO -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative rounded-2xl overflow-hidden aspect-video shadow-xl">
                <img 
                  src="https://images.unsplash.com/photo-1628744876497-eb30460be9f6?q=80&w=1000&auto=format&fit=crop" 
                  alt="A modern warehouse with professional building supplies" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Your Local Roofing Supply Experts</h2>
              <div class="mt-6 space-y-4 text-slate-600 leading-relaxed text-pretty">
                <p>
                  Located in the heart of Downtown Fresno, {{ businessName }} serves the Central Valley's contractors and homeowners with a dedicated focus on quality and availability. We understand the unique demands of California's climate and stock materials designed for durability and efficiency.
                </p>
                <p>
                  Whether you are managing a large-scale commercial project or a residential repair, our facility is equipped to handle your supply needs. With wheelchair accessible parking and entrance, we ensure a professional and accessible experience for every customer.
                </p>
              </div>
              <div class="mt-8 p-6 bg-slate-50 rounded-xl border border-slate-100">
                <div class="flex items-start gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900">Store Location</h3>
                    <p class="text-slate-600 mt-1">Visit us at {{ b?.address || 'P St, Fresno, CA 93721' }} in the {{ b?.complete_address?.borough || 'Downtown' }} area.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SUPPLIES / SERVICES -->
      <section id="services" class="py-20 lg:py-32 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Professional-Grade Supplies</h2>
          <p class="mt-4 text-slate-400 max-w-2xl mx-auto text-lg">We stock a comprehensive range of materials from industry-leading manufacturers.</p>
          
          <div class="mt-16 grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="bg-white/5 p-8 rounded-2xl border border-white/10 hover:bg-white/10 transition-colors text-left group">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-layers" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Premium Shingles</h3>
              <p class="text-slate-400 leading-relaxed">Asphalt, architectural, and specialty shingles designed for Central Valley weather conditions.</p>
            </div>
            <div class="bg-white/5 p-8 rounded-2xl border border-white/10 hover:bg-white/10 transition-colors text-left group">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-shield-check" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Underlayment</h3>
              <p class="text-slate-400 leading-relaxed">Synthetic and felt underlayment solutions for superior moisture protection and thermal control.</p>
            </div>
            <div class="bg-white/5 p-8 rounded-2xl border border-white/10 hover:bg-white/10 transition-colors text-left group">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-wrench" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Hardware & Tools</h3>
              <p class="text-slate-400 leading-relaxed">Essential fasteners, flashings, sealants, and professional roofing tools for every application.</p>
            </div>
            <div class="bg-white/5 p-8 rounded-2xl border border-white/10 hover:bg-white/10 transition-colors text-left group">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-pipette" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Ventilation</h3>
              <p class="text-slate-400 leading-relaxed">Ridge vents, soffit vents, and attic ventilation systems to maximize roof longevity and efficiency.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION -->
      <section id="location" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-5 gap-12 items-center">
            <div class="lg:col-span-2">
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Visit Our Store</h2>
              <p class="mt-6 text-slate-600 leading-relaxed">
                Conveniently located in Downtown Fresno, our roofing supply store is easily accessible for pickups and consultations.
              </p>
              
              <div class="mt-10 space-y-8">
                <div class="flex gap-4">
                  <div class="size-12 rounded-xl bg-slate-50 flex items-center justify-center shrink-0 border border-slate-100">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="text-slate-600 mt-1">{{ b?.address || 'P St, Fresno, CA 93721' }}</p>
                    <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 mt-2 text-sm font-bold text-(--brand-ink) hover:underline">
                      Get Directions
                      <UIcon name="i-lucide-external-link" class="size-3" />
                    </a>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex gap-4">
                  <div class="size-12 rounded-xl bg-slate-50 flex items-center justify-center shrink-0 border border-slate-100">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <p class="text-slate-600 mt-1">{{ formatPhone(b.phone) }}</p>
                    <a :href="`tel:${b.phone}`" class="inline-block mt-1 text-sm font-bold text-(--brand-ink) hover:underline">
                      Call Now
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 rounded-xl bg-slate-50 flex items-center justify-center shrink-0 border border-slate-100">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Availability</h3>
                    <p class="text-slate-600 mt-1">Contact us directly for current store hours and seasonal holiday schedules.</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:col-span-3">
              <div class="relative bg-slate-100 rounded-3xl overflow-hidden aspect-video shadow-2xl border border-slate-200">
                <div v-if="hasLocation" class="w-full h-full">
                  <iframe 
                    width="100%" 
                    height="100%" 
                    frameborder="0" 
                    style="border:0" 
                    loading="lazy"
                    allowfullscreen
                    referrerpolicy="no-referrer"
                    :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_REAL_KEY&q=${b?.latitude},${b?.longitude || b?.longtitude}`">
                  </iframe>
                </div>
                <div v-else class="flex flex-col items-center justify-center h-full p-8 text-center">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                  <p class="text-slate-500 font-medium">{{ b?.address || 'P St, Fresno, CA 93721' }}</p>
                  <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="mt-4 px-6 py-2 bg-(--brand) text-white rounded-lg font-bold shadow-sm">
                    View on Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT FORM -->
      <section id="contact" class="py-20 lg:py-32 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Send an Enquiry</h2>
              <p class="mt-6 text-slate-600 leading-relaxed text-pretty">
                Have questions about materials, stock levels, or large orders? Fill out the form and we will get back to you shortly. For immediate assistance, please give us a call.
              </p>
              
              <div class="mt-12 space-y-6">
                <div class="p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-500 uppercase tracking-wider">Email Us</p>
                      <p class="text-slate-900 font-semibold">{{ b?.emails?.[0] || 'info@roofcoresupply.com' }}</p>
                    </div>
                  </div>
                </div>
                <div class="p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone-forward" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-500 uppercase tracking-wider">Call Our Support</p>
                      <p class="text-slate-900 font-semibold">{{ formatPhone(b?.phone || '(775) 971-8762') }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-100">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 bg-(--brand) text-white font-bold rounded-xl shadow-lg hover:bg-(--brand-dark) transition-all disabled:opacity-70 flex items-center justify-center gap-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                  <p class="mt-4 text-xs text-slate-500 text-center">
                    This form will open your default email application with the message ready to send.
                  </p>
                </div>
              </form>

              <!-- SUCCESS STATE -->
              <div v-else class="text-center py-12 px-6" aria-live="polite">
                <div class="size-20 bg-green-50 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Message Drafted</h3>
                <p class="mt-4 text-slate-600 leading-relaxed">
                  Your email application should have opened with your message. If it didn't, please contact us directly at <span class="font-bold text-slate-900">{{ b?.emails?.[0] || 'info@roofcoresupply.com' }}</span>.
                </p>
                <button @click="formStatus = 'idle'" class="mt-8 text-sm font-bold text-(--brand-ink) hover:underline">
                  Send another enquiry
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-white rounded flex items-center justify-center">
                <UIcon name="i-lucide-home" class="text-slate-950 size-5" />
              </div>
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 max-w-sm leading-relaxed">
              Downtown Fresno's premier destination for professional roofing materials. We supply quality to build a better community.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-[0.2em]">Navigation</h4>
            <nav class="flex flex-col gap-4">
              <a href="#about" class="text-slate-400 hover:text-white transition-colors">About Our Store</a>
              <a href="#services" class="text-slate-400 hover:text-white transition-colors">Supplies We Stock</a>
              <a href="#location" class="text-slate-400 hover:text-white transition-colors">Visit Location</a>
              <a href="#contact" class="text-slate-400 hover:text-white transition-colors">Contact Support</a>
            </nav>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-[0.2em]">Contact info</h4>
            <ul class="flex flex-col gap-4 text-slate-400">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ formatPhone(b.phone) }}
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-1" />
                <span>{{ b?.address || 'P St, Fresno, CA 93721' }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-mail" class="size-4" />
                {{ b?.emails?.[0] || 'info@roofcoresupply.com' }}
              </li>
            </ul>
          </div>
        </div>
        
        <div class="mt-10 flex flex-col md:flex-row items-center justify-between gap-6 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-8">
            <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Maps & Directions</a>
            <span v-if="city">{{ city }}, California</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div v-if="b?.phone || hasLocation" 
         class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom,16px)] shadow-[0_-8px_30px_rgba(0,0,0,0.1)]">
      <div class="flex gap-3">
        <a v-if="b?.phone" 
           :href="`tel:${b.phone}`" 
           class="grow flex items-center justify-center gap-2 h-12 bg-(--brand) text-white font-bold rounded-xl active:scale-95 transition-transform">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a :href="googleMapsLink" 
           target="_blank" 
           rel="noopener noreferrer" 
           class="grow flex items-center justify-center gap-2 h-12 bg-white text-slate-900 border border-slate-200 font-bold rounded-xl active:scale-95 transition-transform">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </a>
      </div>
    </div>

  </div>
</template>

<style>
:root {
  --brand: #0f172a;
  --brand-dark: #020617;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom scrollbar for better visual integration */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Ensure mobile sticky bar doesn't hide content */
@media (max-width: 767px) {
  main {
    padding-bottom: 80px;
  }
}

/* Animation utilities */
.motion-safe\:animate-fade-in {
  animation: fadeIn 0.8s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</template>
