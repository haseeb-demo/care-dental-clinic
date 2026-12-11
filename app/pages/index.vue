<script setup lang="ts">
/**
 * Care Dental Clinic - Karachi, Pakistan
 * Professional Business Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

import { computed, ref, onMounted } from '#imports'
import { definePageMeta, useFetch, useHead, useSeoMeta, useSchemaOrg, defineLocalBusiness, defineWebPage, defineWebSite, defineOgImage } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: infoResponse } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => infoResponse.value || null)

// Helper functions for safe data access
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Derived business properties
const title = computed(() => cleanString(b.value?.title) || 'Care Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// Image Processing
const allImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  
  // Extract images from reviews
  safeArray(b.value?.user_reviews).forEach(rev => {
    // @ts-ignore - access review images
    safeArray(rev?.Images).forEach(img => {
      if (typeof img === 'string' && img.startsWith('http')) imgs.push(img)
    })
  })
  
  return [...new Set(imgs)].slice(0, 9)
})

const heroImage = computed(() => {
  return allImages.value[0] || 'https://images.unsplash.com/photo-1629909606655-324f20650375?q=80&w=1200&auto=format&fit=crop'
})

// --- SEO & Metadata ---

const seoTitle = computed(() => `${title.value} | Expert Dental Care in ${borough.value || city.value}`)
const seoDescription = computed(() => {
  return `Care Dental Clinic offers professional dental services in ${borough.value}, ${city.value}. Trusted by patients with a ${rating.value} star rating. Schedule your appointment today.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Schema.org
useSchemaOrg([
  defineWebSite({ name: title.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || undefined,
      longitude: b.value?.longitude || b.value?.longtitude || undefined
    },
    telephone: phone.value || undefined,
    image: heroImage.value,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value || 0
    } : undefined
  })
])

// --- Component Logic ---

const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Contact Form Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill in all required fields.'
    return
  }

  const subject = encodeURIComponent(`Inquiry from ${form.value.name} via Care Dental Clinic website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@caredental.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
  formFeedback.value = 'Your email application has been opened with your message ready to send.'
}

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh font-sans text-slate-900 bg-white selection:bg-blue-100 selection:text-blue-900" 
       :style="{ '--brand': '#0ea5e9', '--brand-dark': '#0284c7', '--brand-soft': '#f0f9ff', '--brand-ink': '#0369a1' }">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-lg border border-slate-200">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex-shrink-0">
          <a href="#" class="text-2xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
            <UIcon name="i-lucide-stethoscope" class="text-(--brand) size-7" />
            <span>{{ title }}</span>
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="phone" :href="`tel:${phone}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm">
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-md"
                aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Drawer -->
      <transition 
        enter-active-class="transition-all duration-300 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition-all duration-200 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" 
               @click="isMobileMenuOpen = false"
               class="block text-lg font-medium text-slate-700 py-2 border-b border-slate-50">
              {{ link.label }}
            </a>
            <div class="pt-4">
              <UButton v-if="phone" :href="`tel:${phone}`" block color="blue" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="heroImage" :alt="title" 
               class="w-full h-full object-cover brightness-50" 
               referrerpolicy="no-referrer"
               loading="eager" fetchpriority="high" decoding="async">
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 py-20 text-white">
          <div class="max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-white/10 backdrop-blur-md rounded-full border border-white/20 mb-6">
              <UIcon name="i-lucide-map-pin" class="size-4 text-blue-300" />
              <span class="text-xs font-semibold tracking-wider uppercase">{{ borough || city }}, Pakistan</span>
            </div>
            
            <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 text-balance leading-[1.1]">
              Compassionate Care for Your Perfect Smile
            </h1>
            
            <p class="text-lg md:text-xl text-blue-50 mb-10 text-pretty leading-relaxed opacity-90">
              {{ title }} provides expert dental solutions in {{ borough || city }}. From routine checkups to advanced procedures, our dedicated team ensures a comfortable and high-quality experience for every patient.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :href="phone ? `tel:${phone}` : '#contact'" size="xl" color="white" class="font-bold text-blue-600 px-8 py-4 shadow-xl hover:scale-105 transition-transform">
                Book Your Appointment
              </UButton>
              <UButton href="#services" variant="ghost" size="xl" class="text-white ring-1 ring-white/30 hover:bg-white/10 font-semibold px-8 py-4">
                Explore Services
              </UButton>
            </div>

            <div v-if="rating" class="mt-12 flex items-center gap-4">
              <div class="flex gap-0.5 text-yellow-400">
                <UIcon v-for="i in 5" :key="i" 
                       :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" 
                       class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium">
                {{ rating }} Rating based on {{ reviewCount }} Google Reviews
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="absolute -top-4 -left-4 w-64 h-64 bg-(--brand-soft) rounded-full -z-10 blur-3xl opacity-50"></div>
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Our Practice</h2>
              <h3 class="text-4xl md:text-5xl font-bold text-slate-900 mb-8 leading-tight">
                Trusted Dental Health Partners in Karachi
              </h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At {{ title }}, we believe that a healthy smile is the foundation of overall wellness. Situated in the heart of {{ borough || 'Karachi' }}, our clinic is designed to provide a calming environment where patients of all ages can receive professional dental care tailored to their unique needs.
                </p>
                <p>
                  Our mission is to combine technical excellence with genuine compassion. We leverage modern dental practices to deliver effective treatments while prioritizing patient comfort and education. Whether you're visiting for a routine cleaning or a complex procedure, our goal is to help you achieve long-term oral health.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-2 gap-8">
                <div class="flex items-start gap-4">
                  <div class="p-2 bg-(--brand-soft) rounded-lg">
                    <UIcon name="i-lucide-user-check" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Expert Doctor</h4>
                    <p class="text-sm text-slate-500">Qualified dental professional</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="p-2 bg-(--brand-soft) rounded-lg">
                    <UIcon name="i-lucide-heart" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Patient Centered</h4>
                    <p class="text-sm text-slate-500">Care built around you</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <img src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=600&auto=format&fit=crop" 
                     alt="Clinical Environment" class="rounded-2xl shadow-lg w-full h-64 object-cover">
                <img src="https://images.unsplash.com/photo-1606811971618-4486d14f3f99?q=80&w=600&auto=format&fit=crop" 
                     alt="Dental Technology" class="rounded-2xl shadow-lg w-full h-80 object-cover">
              </div>
              <div class="space-y-4">
                <img src="https://images.unsplash.com/photo-1598256989800-fe5f95da9787?q=80&w=600&auto=format&fit=crop" 
                     alt="Consultation Room" class="rounded-2xl shadow-lg w-full h-80 object-cover">
                <img src="https://images.unsplash.com/photo-1445527815219-ecbfec67492e?q=80&w=600&auto=format&fit=crop" 
                     alt="Patient Care" class="rounded-2xl shadow-lg w-full h-64 object-cover">
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Our Services</h2>
          <h3 class="text-4xl md:text-5xl font-bold text-slate-900">Comprehensive Dental Solutions</h3>
          <p class="mt-6 text-xl text-slate-600 max-w-2xl mx-auto">
            From preventive checkups to restorative care, we provide a full range of dental services designed to keep your smile healthy and bright.
          </p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="(service, idx) in [
            { title: 'General Dentistry', desc: 'Routine checkups, cleanings, and digital X-rays to monitor and maintain your oral health.', icon: 'i-lucide-stethoscope' },
            { title: 'Pediatric Care', desc: 'Gentle dental services for children to establish healthy habits and positive clinic experiences.', icon: 'i-lucide-baby' },
            { title: 'Restorative Care', desc: 'Expert fillings, crowns, and bridges to restore functionality and health to damaged teeth.', icon: 'i-lucide-shield-plus' },
            { title: 'Cosmetic Dentistry', desc: 'Enhance your smile with teeth whitening, veneers, and aesthetic restorations.', icon: 'i-lucide-sparkles' },
            { title: 'Emergency Services', desc: 'Prompt care for toothaches, broken teeth, and other urgent dental needs.', icon: 'i-lucide-zap' },
            { title: 'Gum Health', desc: 'Periodontal treatments to prevent and manage gum disease for a strong oral foundation.', icon: 'i-lucide-activity' }
          ]" :key="idx" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
            <div class="p-3 bg-(--brand-soft) rounded-2xl w-fit mb-6 group-hover:scale-110 transition-transform">
              <UIcon :name="service.icon" class="size-8 text-(--brand-ink)" />
            </div>
            <h4 class="text-2xl font-bold text-slate-900 mb-4">{{ service.title }}</h4>
            <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if images exist) -->
      <section v-if="allImages.length >= 3" class="py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-12">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Inside the Clinic</h2>
              <h3 class="text-4xl md:text-5xl font-bold text-slate-900">A Welcoming Environment</h3>
            </div>
            <p class="text-slate-500 italic max-w-xs text-sm">
              * Photography includes customer-submitted photos and illustrative clinical imagery.
            </p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div v-for="(img, idx) in allImages" :key="idx" 
                 :class="[
                   'relative rounded-2xl overflow-hidden group aspect-square',
                   idx === 0 ? 'md:col-span-2 md:row-span-2 aspect-auto' : ''
                 ]">
              <img :src="img" alt="Gallery photo" 
                   class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                   referrerpolicy="no-referrer" loading="lazy">
              <div class="absolute inset-0 bg-linear-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-white text-xs font-medium">Care Dental Clinic</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-20">
            <h2 class="text-sm font-bold tracking-widest text-blue-400 uppercase mb-4">Patient Experiences</h2>
            <h3 class="text-4xl md:text-5xl font-bold mb-8">What Our Community Says</h3>
            
            <div v-if="rating" class="flex flex-col items-center gap-4">
              <div class="flex items-center gap-4 bg-white/5 border border-white/10 px-6 py-3 rounded-full">
                <span class="text-4xl font-black text-white">{{ rating }}</span>
                <div class="flex gap-1 text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-6 fill-current" />
                </div>
                <span class="text-blue-200 font-medium">/ 5.0</span>
              </div>
              <p class="text-blue-300">Based on {{ reviewCount }} verified reviews from Google</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in safeArray(b?.user_reviews)" :key="rev.review_id" 
                 class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" :ui="{ rounded: 'rounded-xl' }" />
                <div>
                  <h4 class="font-bold text-lg">{{ rev.Name || 'Verified Patient' }}</h4>
                  <div class="flex gap-0.5 text-yellow-400">
                    <UIcon v-for="i in 5" :key="i" :name="i <= rev.Rating ? 'i-lucide-star' : 'i-lucide-star'" class="size-3 fill-current opacity-30" :class="{'opacity-100': i <= rev.Rating}" />
                  </div>
                </div>
              </div>
              <p v-if="rev.Description || rev.text_original" class="text-blue-100 leading-relaxed italic line-clamp-6">
                "{{ rev.Description || rev.text_original }}"
              </p>
              <p v-else class="text-blue-300 text-sm italic">
                Left a {{ rev.Rating }} star rating for the quality of dental care received.
              </p>
              <div class="mt-8 pt-6 border-t border-white/5 text-xs text-blue-400 flex justify-between">
                <span>{{ rev.When }}</span>
                <span>via Google Reviews</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-white">
          <h2 class="text-3xl md:text-5xl font-bold mb-8">Ready to Prioritize Your Oral Health?</h2>
          <p class="text-xl text-blue-100 mb-12 max-w-2xl mx-auto">
            Schedule an appointment at {{ title }} today. Our friendly team in Karachi is here to provide the expert care you deserve.
          </p>
          <div class="flex flex-wrap justify-center gap-6">
            <UButton v-if="phone" :href="`tel:${phone}`" size="xl" color="white" class="font-bold text-(--brand-ink) px-10 py-5 shadow-2xl">
              Call Now: {{ phone }}
            </UButton>
            <UButton href="#contact" variant="ghost" size="xl" class="text-white ring-2 ring-white/50 hover:bg-white/10 font-bold px-10 py-5">
              Send Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Details Column -->
            <div class="lg:col-span-5">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Visit Us</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-8">Clinic Location</h3>
              
              <div class="space-y-10">
                <div class="flex gap-6">
                  <div class="p-4 bg-(--brand-soft) rounded-2xl h-fit">
                    <UIcon name="i-lucide-map" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-lg mb-2">Address</h4>
                    <p class="text-slate-600 leading-relaxed">
                      {{ address || 'Punjab Colony, Karachi, Pakistan' }}
                    </p>
                    <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" 
                             target="_blank" variant="link" color="blue" class="p-0 mt-2 font-semibold">
                      Get Directions <UIcon name="i-lucide-external-link" class="ml-1 size-3" />
                    </UButton>
                  </div>
                </div>

                <div v-if="phone" class="flex gap-6">
                  <div class="p-4 bg-(--brand-soft) rounded-2xl h-fit">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-lg mb-2">Phone</h4>
                    <p class="text-slate-600 leading-relaxed font-medium">
                      {{ phone }}
                    </p>
                    <p class="text-sm text-slate-400 mt-1">Available during clinic hours</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="p-4 bg-(--brand-soft) rounded-2xl h-fit">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div class="grow">
                    <h4 class="font-bold text-slate-900 text-lg mb-2">Hours</h4>
                    <div class="space-y-2">
                      <div v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" 
                           :key="day" 
                           class="flex justify-between py-1 border-b border-slate-50"
                           :class="{'font-bold text-slate-900': todayDay === day}">
                        <span class="text-slate-600">{{ day }}</span>
                        <span class="text-slate-900">{{ b?.open_hours?.[day] || 'Contact for hours' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div class="lg:col-span-7 h-[500px] lg:h-auto min-h-[400px]">
              <div v-if="b?.latitude && b?.longitude" class="w-full h-full rounded-3xl overflow-hidden shadow-inner border border-slate-200 bg-slate-100">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY_NOT_ALLOWED&q=${b.latitude},${b.longitude}`"
                  allowfullscreen
                  v-if="false" 
                ></iframe>
                <!-- Fallback Iframe for No Key Implementation -->
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=16&output=embed`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer"
                ></iframe>
              </div>
              <div v-else class="w-full h-full bg-slate-50 flex items-center justify-center rounded-3xl border border-dashed border-slate-300">
                <div class="text-center p-8">
                  <UIcon name="i-lucide-map-pin-off" class="size-12 text-slate-300 mb-4" />
                  <p class="text-slate-500">Map view unavailable. Please use the address provided.</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Patient FAQ</h2>
            <h3 class="text-4xl font-bold text-slate-900">Common Questions</h3>
          </div>

          <UAccordion 
            :items="[
              { label: 'What dental services do you offer?', content: `${title} provides a wide range of services including general dentistry, routine checkups, cleanings, extractions, and restorative care for patients in Karachi.`, defaultOpen: true },
              { label: 'Where is the clinic located?', content: `We are located in Punjab Colony, Karachi. Our full address is ${address || 'available on our location map'}.` },
              { label: 'How can I book an appointment?', content: `You can call us directly at ${phone || 'our clinic number'} or use the contact form on this website to send an inquiry.` },
              { label: 'Do you treat dental emergencies?', content: 'Yes, we prioritize urgent dental needs such as acute toothaches, injuries, or broken teeth. Please call us immediately if you have an emergency.' }
            ]"
            :ui="{ wrapper: 'divide-y divide-slate-200' }"
          >
            <template #default="{ item, open }">
              <button class="w-full flex justify-between items-center py-6 text-left group">
                <span class="text-lg font-bold text-slate-900 group-hover:text-(--brand-ink) transition-colors">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-slate-400 group-hover:text-(--brand-ink)" />
              </button>
            </template>
            <template #item="{ item }">
              <div class="pb-6 text-slate-600 leading-relaxed">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[3rem] shadow-2xl border border-slate-100 overflow-hidden">
            <div class="grid lg:grid-cols-2">
              
              <!-- Contact Info -->
              <div class="p-10 md:p-16 bg-(--brand) text-white">
                <h2 class="text-4xl font-bold mb-8">Get In Touch</h2>
                <p class="text-lg text-blue-100 mb-12 leading-relaxed">
                  Have questions about our services or want to schedule a visit? Fill out the form or reach out directly via phone. We're here to help you smile brighter.
                </p>
                
                <div class="space-y-8">
                  <div v-if="phone" class="flex items-center gap-6">
                    <div class="size-12 bg-white/10 rounded-2xl flex items-center justify-center">
                      <UIcon name="i-lucide-phone-call" class="size-6" />
                    </div>
                    <div>
                      <span class="block text-blue-200 text-sm uppercase tracking-wider font-bold">Call Us Directly</span>
                      <a :href="`tel:${phone}`" class="text-xl font-bold hover:underline">{{ phone }}</a>
                    </div>
                  </div>
                  
                  <div class="flex items-center gap-6">
                    <div class="size-12 bg-white/10 rounded-2xl flex items-center justify-center">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <span class="block text-blue-200 text-sm uppercase tracking-wider font-bold">Email Inquiries</span>
                      <span class="text-xl font-bold">{{ b?.emails?.[0] || 'info@caredental.example' }}</span>
                    </div>
                  </div>
                </div>

                <div class="mt-16 pt-12 border-t border-white/10">
                  <h4 class="font-bold mb-4">Why Patients Choose Us</h4>
                  <ul class="space-y-3">
                    <li v-for="item in ['Professional Expertise', 'Safe & Hygienic Clinic', 'Affordable Care', 'Karachi Local Support']" 
                        :key="item" class="flex items-center gap-3 text-blue-100">
                      <UIcon name="i-lucide-check-circle" class="size-5 text-blue-300" />
                      {{ item }}
                    </li>
                  </ul>
                </div>
              </div>

              <!-- Form -->
              <div class="p-10 md:p-16">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="sr-only">
                    <label for="website">Website</label>
                    <input v-model="form.website" type="text" id="website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                      <input v-model="form.name" type="text" id="name" required maxlength="100"
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                      <input v-model="form.email" type="email" id="email" required maxlength="254"
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-slate-700">Phone Number</label>
                    <input v-model="form.phone" type="tel" id="phone" maxlength="30"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-bold text-slate-700">Message *</label>
                    <textarea v-model="form.message" id="message" required maxlength="2000" rows="5"
                              class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"></textarea>
                  </div>

                  <div class="pt-2">
                    <UButton type="submit" size="xl" block color="blue" :disabled="formStatus === 'sending'" 
                             class="bg-(--brand) hover:bg-(--brand-dark) py-4 font-bold text-lg shadow-lg">
                      {{ formStatus === 'sending' ? 'Opening Email...' : 'Send Inquiry' }}
                    </UButton>
                    <p class="mt-4 text-xs text-slate-400 text-center italic">
                      This form opens your default email application to send the message.
                    </p>
                  </div>

                  <!-- Form Feedback -->
                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl border border-green-100 flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0 mt-0.5" />
                    <p>{{ formFeedback }}</p>
                  </div>
                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 bg-red-50 text-red-700 rounded-xl border border-red-100 flex items-start gap-3">
                    <UIcon name="i-lucide-alert-circle" class="size-5 shrink-0 mt-0.5" />
                    <p>{{ formFeedback }}</p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <a href="#" class="text-2xl font-bold text-slate-900 flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-stethoscope" class="text-(--brand) size-6" />
              <span>{{ title }}</span>
            </a>
            <p class="text-slate-500 text-sm leading-relaxed mb-6">
              Professional dental clinic providing high-quality oral health services for the Karachi community. Expert care you can trust.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="size-10 bg-white border border-slate-200 rounded-full flex items-center justify-center text-slate-400 hover:text-(--brand-ink) hover:border-(--brand) transition-all">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
              <a v-if="phone" :href="`tel:${phone}`" class="size-10 bg-white border border-slate-200 rounded-full flex items-center justify-center text-slate-400 hover:text-(--brand-ink) hover:border-(--brand) transition-all">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Clinic Info</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-0.5" />
                <span>{{ address || city + ', Pakistan' }}</span>
              </li>
              <li v-if="phone" class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 mt-0.5" />
                <span>{{ phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-mail" class="size-4 shrink-0 mt-0.5" />
                <span>{{ b?.emails?.[0] || 'info@caredental.example' }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Practice Status</h4>
            <div v-if="rating" class="p-4 bg-white rounded-2xl border border-slate-200">
              <div class="flex items-center gap-3 mb-2">
                <span class="text-xl font-bold">{{ rating }}</span>
                <div class="flex text-yellow-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <p class="text-xs text-slate-400">Google Customer Rating</p>
              <UButton v-if="b?.link" :href="b.link" target="_blank" variant="link" color="blue" size="xs" class="p-0 mt-3 font-semibold">
                Leave a Review
              </UButton>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>Healthcare Professional Karachi</span>
            <a href="#content" class="hover:text-slate-600">Back to Top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div v-if="phone" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <UButton :href="`tel:${phone}`" size="xl" color="blue" block class="flex-1 bg-(--brand) font-bold py-4">
        <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
      </UButton>
      <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" 
               target="_blank" size="xl" variant="soft" color="blue" class="flex-1 font-bold py-4">
        <UIcon name="i-lucide-navigation" class="mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides */
:root {
  --ui-primary: 2 132 199; /* Sky-600 */
}

/* Custom transitions */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>
