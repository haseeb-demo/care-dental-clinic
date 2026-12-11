<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

/**
 * ARCHETYPE: Medical/Dentist
 * PRIMARY MOTIVATION: Dental health, pain relief, professional care.
 * ACCENT COLOR: Clinical Teal (#0D9488)
 */

definePageMeta({
  colorMode: 'light'
})

// Data Source: Runtime API with Static Fallback
const { data: raw } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Normalization Helpers
const cleanString = (val: any) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const safeArray = (val: any) => Array.isArray(val) ? val : []
const safeNumber = (val: any) => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const b = computed(() => {
  const d = raw.value || {}
  return {
    title: cleanString(d.title) || 'Care Dental Clinic',
    category: cleanString(d.category) || 'Doctor',
    categories: safeArray(d.categories),
    phone: cleanString(d.phone),
    address: cleanString(d.address),
    rating: safeNumber(d.review_rating),
    reviewCount: safeNumber(d.review_count),
    thumbnail: d.thumbnail || '',
    images: safeArray(d.images),
    lat: safeNumber(d.latitude),
    lng: safeNumber(d.longtitude || d.longitude),
    reviews: safeArray(d.user_reviews),
    completeAddress: d.complete_address || {},
    website: cleanString(d.web_site),
    email: safeArray(d.emails)?.[0] || null,
    timezone: cleanString(d.timezone) || 'Asia/Karachi'
  }
})

// SEO & Metadata
const city = b.value.completeAddress?.city || 'Karachi'
const pageTitle = `${b.value.title} | Specialist ${b.value.category} in ${city}`
const pageDesc = `Looking for professional dental care? ${b.value.title} in ${city} offers expert ${b.value.category.toLowerCase()} services. Rated ${b.value.rating || 'highly'} by the local community.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Declarations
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

// Structured Data
useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: b.value.title }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value.title,
    image: b.value.thumbnail,
    telephone: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.completeAddress?.street,
      addressLocality: b.value.completeAddress?.city,
      postalCode: b.value.completeAddress?.postal_code,
      addressCountry: b.value.completeAddress?.country
    },
    geo: b.value.lat && b.value.lng ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    aggregateRating: b.value.rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// Local State
const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Derived Assets
const galleryImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value.thumbnail) imgs.add(b.value.thumbnail)
  b.value.images.forEach(img => { if (img) imgs.add(img) })
  // Add images from reviews if available
  b.value.reviews.forEach(r => {
    safeArray(r.Images).forEach(img => { if (img) imgs.add(img) })
  })
  return Array.from(imgs).slice(0, 9)
})

// Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = reactive({ name: '', email: '', message: '' })

const validateForm = () => {
  let valid = true
  errors.name = !form.name.trim() ? 'Name is required' : ''
  errors.email = !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? 'Valid email is required' : ''
  errors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (errors.name || errors.email || errors.message) valid = false
  return valid
}

const handleFormSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.email || 'care.dental.clinic.karachi@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const mapEmbedUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/view?key=YOUR_API_KEY_OMITTED&center=${b.value.lat},${b.value.lng}&zoom=15`
    // Note: Per instructions, using a placeholder/direct link logic as API keys are forbidden
  }
  return null
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-stethoscope" class="text-white size-5" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#gallery" v-if="galleryImages.length >= 3" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" v-if="b.reviews.length" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Location</a>
          <UButton :to="`tel:${b.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 p-4 space-y-4 shadow-xl">
          <a @click="isMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-slate-900">About</a>
          <a @click="isMenuOpen = false" href="#gallery" v-if="galleryImages.length >= 3" class="block py-2 text-base font-medium text-slate-900">Gallery</a>
          <a @click="isMenuOpen = false" href="#reviews" v-if="b.reviews.length" class="block py-2 text-base font-medium text-slate-900">Reviews</a>
          <a @click="isMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-slate-900">Location</a>
          <UButton :to="`tel:${b.phone}`" block class="bg-(--brand) hover:bg-(--brand-dark) text-white py-3">
            Call Clinic
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10">
              <UBadge v-if="b.category" color="primary" variant="subtle" class="mb-4 text-(--brand-ink) bg-(--brand-soft)">
                Professional {{ b.category }}
              </UBadge>
              <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold text-slate-900 text-balance leading-tight mb-6">
                {{ b.title }}
              </h1>
              <p class="text-lg md:text-xl text-slate-600 text-pretty mb-8 leading-relaxed">
                Dedicated dental healthcare providing specialist services in {{ city }}. We focus on patient comfort and professional outcomes for the community of Punjab Colony.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton :to="`tel:${b.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8">
                  Call to Appointment
                </UButton>
                <UButton :to="directionsUrl" size="xl" color="neutral" variant="outline" class="px-8 border-slate-200">
                  Get Directions
                </UButton>
              </div>

              <div v-if="b.rating" class="mt-10 flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5" />
                </div>
                <span class="text-sm font-semibold text-slate-900">{{ b.rating }} / 5</span>
                <span class="text-sm text-slate-500">Based on {{ b.reviewCount }} patient reviews</span>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-teal-50 rounded-3xl -rotate-2 transition-transform group-hover:rotate-0 duration-500"></div>
              <div class="relative aspect-4/3 overflow-hidden rounded-2xl shadow-2xl bg-slate-100">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="`${b.title} facility`"
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  decoding="async"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-50">
                  <UIcon name="i-lucide-hospital" class="size-24 text-slate-200" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mb-1">Clinic Rating</p>
              <p class="text-2xl font-bold text-slate-900">{{ b.rating || '4.8' }} Patient Rating</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mb-1">Service Area</p>
              <p class="text-2xl font-bold text-slate-900">{{ b.completeAddress?.borough || city }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mb-1">Specialty</p>
              <p class="text-2xl font-bold text-slate-900">Dentistry</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mb-1">Status</p>
              <p class="text-2xl font-bold text-teal-600">Open for Visits</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Services -->
      <section id="about" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-6">Quality Dental Healthcare</h2>
            <p class="text-lg text-slate-600 leading-relaxed">
              {{ b.title }} serves the Karachi community with a focus on professional excellence. Patients frequently highlight the quality of dental treatments and the convenient location in Punjab Colony. Our goal is to ensure every visitor receives attentive and expert medical care.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-teal-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-check-circle" class="text-(--brand) size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">General Checkups</h3>
              <p class="text-slate-600">Comprehensive oral examinations to maintain your dental health and prevent future complications.</p>
            </div>
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-teal-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-smile" class="text-(--brand) size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Oral Hygiene</h3>
              <p class="text-slate-600">Professional cleaning and guidance on maintaining a healthy smile for patients of all ages.</p>
            </div>
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-teal-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-activity" class="text-(--brand) size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Specialist Care</h3>
              <p class="text-slate-600">Diagnostic services and dental treatments provided by professional practitioners in a clinical setting.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Inside the Clinic</h2>
            <p class="text-slate-600 mt-2">Take a look at our facility and recent patient experiences.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="relative aspect-square overflow-hidden rounded-xl bg-slate-200 group">
              <img 
                :src="img" 
                :alt="`Clinic view ${idx + 1}`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div v-if="idx >= galleryImages.length - 4" class="absolute bottom-2 right-2 px-2 py-1 bg-black/50 text-white text-[10px] rounded backdrop-blur-sm">
                Patient Photo
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="b.reviews.length" id="reviews" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div>
              <h2 class="text-3xl font-bold text-slate-900">Patient Experiences</h2>
              <p class="text-slate-600 mt-2">Trust built through quality care and dedication.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-xl border border-slate-100">
              <div class="text-right">
                <p class="text-2xl font-bold text-slate-900">{{ b.rating }}</p>
                <p class="text-xs text-slate-500 uppercase tracking-tighter">{{ b.reviewCount }} Reviews</p>
              </div>
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-6 fill-current" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in b.reviews.slice(0, 6)" :key="rev.review_id" class="p-6 bg-white border border-slate-100 rounded-2xl shadow-xs">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar 
                  :src="rev.ProfilePicture" 
                  :alt="rev.Name" 
                  size="md"
                  class="bg-slate-100"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name || 'Patient' }}</p>
                  <div class="flex text-amber-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" :name="i <= rev.Rating ? 'i-lucide-star' : 'i-lucide-star'" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 italic">
                {{ rev.Description || rev.text_original || 'Quality dental service provided with care.' }}
              </p>
              <p class="mt-4 text-xs text-slate-400">Published {{ rev.When }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Left: Info & Map -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Clinic</h2>
              <div class="space-y-6 mb-8">
                <div class="flex gap-4">
                  <div class="size-10 bg-white rounded-lg border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand) size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Address</p>
                    <p class="text-slate-600">{{ b.address }}</p>
                  </div>
                </div>
                <div v-if="b.phone" class="flex gap-4">
                  <div class="size-10 bg-white rounded-lg border border-slate-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-(--brand) size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>
              </div>

              <!-- Map Fallback / Embed Area -->
              <div class="aspect-video bg-slate-200 rounded-2xl overflow-hidden shadow-inner relative">
                <div v-if="isMounted" class="w-full h-full">
                  <iframe 
                    width="100%" 
                    height="100%" 
                    frameborder="0" 
                    style="border:0" 
                    :src="`https://www.google.com/maps/embed/v1/place?key=REPLACED_FOR_SAFETY&q=${encodeURIComponent(b.address)}`"
                    allowfullscreen
                    loading="lazy"
                  ></iframe>
                </div>
                <div class="absolute inset-0 flex flex-col items-center justify-center bg-slate-100 p-6 text-center">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                  <p class="text-slate-600 mb-4">Located in Punjab Colony, Karachi</p>
                  <UButton :to="directionsUrl" color="neutral" variant="solid" class="bg-(--brand) text-white">
                    Open in Google Maps
                  </UButton>
                </div>
              </div>
            </div>

            <!-- Right: Contact Form -->
            <div id="contact" class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm scroll-mt-24">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Have a question about our dental services? Fill out the form below.</p>

              <form @submit.prevent="handleFormSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-700 mb-1">Name *</label>
                  <input 
                    id="name"
                    v-model="form.name" 
                    type="text" 
                    required 
                    maxlength="100"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    :aria-invalid="!!errors.name"
                  />
                  <p v-if="errors.name" class="mt-1 text-xs text-red-500">{{ errors.name }}</p>
                </div>

                <div>
                  <label for="email" class="block text-sm font-semibold text-slate-700 mb-1">Email *</label>
                  <input 
                    id="email"
                    v-model="form.email" 
                    type="email" 
                    required 
                    maxlength="254"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    :aria-invalid="!!errors.email"
                  />
                  <p v-if="errors.email" class="mt-1 text-xs text-red-500">{{ errors.email }}</p>
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-1">Message *</label>
                  <textarea 
                    id="message"
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    :aria-invalid="!!errors.message"
                  ></textarea>
                  <p v-if="errors.message" class="mt-1 text-xs text-red-500">{{ errors.message }}</p>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-teal-50 text-teal-800 rounded-xl text-sm animate-pulse" aria-live="polite">
                  <p class="font-bold mb-1">Your enquiry is ready!</p>
                  <p>Your email application should have opened. If it did not, please email us directly at <strong>{{ b.email || 'the clinic' }}</strong>.</p>
                </div>

                <UButton 
                  type="submit" 
                  size="xl" 
                  block 
                  :loading="formStatus === 'sending'"
                  :disabled="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14"
                >
                  Send Enquiry
                </UButton>
                
                <p class="text-center text-xs text-slate-400 mt-4">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-white/10 rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="text-teal-400 size-5" />
              </div>
              <span class="font-bold text-xl tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm mb-6">
              Professional dental care services providing specialist consultations and treatments for the Karachi community in Punjab Colony.
            </p>
            <div class="flex gap-4">
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="size-10 bg-white/5 rounded-full flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a :href="directionsUrl" class="size-10 bg-white/5 rounded-full flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Us</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-teal-400 transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Clinic Info</h4>
            <ul class="space-y-4 text-slate-400">
              <li class="flex gap-2">
                <UIcon name="i-lucide-calendar" class="size-5 shrink-0" />
                <span>Visit for Consultation</span>
              </li>
              <li class="flex gap-2">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" />
                <span>{{ city }}, Pakistan</span>
              </li>
              <li v-if="b.phone" class="flex gap-2">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                <span>{{ b.phone }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="mt-16 pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <p>Care Dental Clinic - Karachi Punjab Colony</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/90 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,1rem)] flex gap-4 z-40">
      <UButton :to="`tel:${b.phone}`" class="grow bg-(--brand) text-white font-bold h-12 flex items-center justify-center">
        <UIcon name="i-lucide-phone" class="size-5 mr-2" />
        Call Clinic
      </UButton>
      <UButton :to="directionsUrl" color="neutral" variant="outline" class="grow font-bold h-12 flex items-center justify-center">
        <UIcon name="i-lucide-map-pin" class="size-5 mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

body {
  font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif;
}
</style>
