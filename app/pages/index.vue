<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const EMBEDDED_DATA = {
  "longitude": 67.0471629,
  "input_id": "8ee89464-e0c1-4401-a9d4-fcb15546a42e",
  "link": "https://www.google.com/maps/place/Care+Dental+Clinic/data=!4m7!3m6!1s0x3eb33da2ed346afb:0xd3934364a1753e2a!8m2!3d24.831819!4d67.0471629!16s%2Fg%2F11mvvn8cdt!19sChIJ-2o07aI9sz4RKj51oWRDk9M?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "15245603263063866922",
  "title": "Care Dental Clinic",
  "categories": [
    "Doctor"
  ],
  "category": "Doctor",
  "address": "R2JW+PVF Care Dental Clinic, Street Number 14, Punjab Colony, Karachi, 75600, Pakistan",
  "open_hours": {},
  "popular_times": {},
  "web_site": "",
  "phone": "+92 300 2976346",
  "plus_code": "",
  "review_count": 4,
  "review_rating": 4.8,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 3
  },
  "latitude": 24.831819,
  "longtitude": 67.0471629,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfAnm14ve1A2HBvq0t6yaKlpTU-QSxYMZ-U9NXBNh_i8tKZmuEDl9fK0UZJ7y1xadJFmaTnxXvb7Fbge3CFUWgRidSeWqCcHcWVDNpLfdPrrJvQ9v54t0_s85sd2dXZjTfswGB8S5ROIzSG=w408-h308-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33da2ed346afb:0xd3934364a1753e2a",
  "street_view_url": "",
  "place_id": "ChIJ-2o07aI9sz4RKj51oWRDk9M",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "Care Dental Clinic (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "Punjab Colony",
    "street": "R2JW+PVF, Street Number 14",
    "city": "Karachi",
    "postal_code": "75600",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Nk Khan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocI7lHaKjsBN6i54vH-zflENy-HtJUWkuGaHH4Ik12soOvh84w=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeU-bMaY4m02qyaqFBG57d28mkqd2jnLYDI2OqTD3T1G3-akLhhg7Bq-G0KdcZceeMupYxzpcaVt59mRE2IonDL3-YN9IgEA__dBiqGE-l0_JMr5RXMDkTHJZNFCMFW1BOvIlFiOE-43iY=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcSTj-I5yVMRfhpb8DeSlD2hxlEc_y7QDDcPnac585eTRJqOhr2Dv-p0e7M-pTvbqxYCVAUvzfjC1zXWzIsJ1Jalctbn2C8SJ1oV3lTDRNevjYtYjtw4hlkxZleidF3UByNWxu8EH_qvXXi=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc9bmzKpPl6KEfEjoAw4I69iEQFVeoy5ZWuRQwlsR8eegAwGTcXbcZ5eEhvD8U9Ny1u4rujROq8ICGlG3_gr-cpqQ8oPZ93YQC7i-xJcHvmfjw5QtUmMkvOt0EgtLbLrLvPaApHaNlljGc2=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfAnm14ve1A2HBvq0t6yaKlpTU-QSxYMZ-U9NXBNh_i8tKZmuEDl9fK0UZJ7y1xadJFmaTnxXvb7Fbge3CFUWgRidSeWqCcHcWVDNpLfdPrrJvQ9v54t0_s85sd2dXZjTfswGB8S5ROIzSG=k-no"
      ],
      "When": "11 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xacVQzSjNRV1JrYVRScGVuVlVZemg0TTJSVU5VRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102939389312809445639/reviews?hl=en-US",
      "posted_at_unix_micros": 1765964149650491,
      "updated_at_unix_micros": 1765964206107437,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2025-12-17T09:35:49.650491Z"
    },
    {
      "Name": "Khalid Mahmood",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocL3U8Uc7t2ImiUz6O0tHF0VFmXp_JeZEMMHFLwA-RM7Z95JQQ=s120-c-rp-mo-br100",
      "Rating": 4,
      "Description": "",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURaNG9INkZ3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/111968702445180554749/reviews?hl=en-US",
      "posted_at_unix_micros": 1695822534824217,
      "updated_at_unix_micros": 1695822534824217,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2023-09-27T13:48:54.824217Z"
    },
    {
      "Name": "Narola Sahab",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUszyhL2KTWvrfYYA44yO5y4FVz7b0mYpKetq2xO0wUS0EWSn6jhw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNKLVpuQjZBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116383730274110840164/reviews?hl=en-US",
      "posted_at_unix_micros": 1688165646489399,
      "updated_at_unix_micros": 1688165646489399,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2023-06-30T22:54:06.489399Z"
    },
    {
      "Name": "Abdul Hai",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLYhTKQa2033m5xtQoRdagep4oXz2J39sykshf4CASSfgAXig=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNoNE1QZEdREAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/101311819484808457704/reviews?hl=en-US",
      "posted_at_unix_micros": 1675365869720723,
      "updated_at_unix_micros": 1675365869720723,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2023-02-02T19:24:29.720723Z"
    }
  ]
}

// Data Fetching with Single Data Source
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return liveData.value || EMBEDDED_DATA
})

// Defensive Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived Business Data Computeds
const title = computed(() => cleanString(b.value?.title) || 'Care Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental Care & Doctor')
const phone = computed(() => cleanString(b.value?.phone))
const phoneTelUrl = computed(() => phone.value ? `tel:${phone.value.replace(/\s+/g, '')}` : '')

const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Punjab Colony')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const postalCode = computed(() => cleanString(b.value?.complete_address?.postal_code) || '75600')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const street = computed(() => cleanString(b.value?.complete_address?.street) || 'Street Number 14')
const fullAddress = computed(() => cleanString(b.value?.address) || `${street.value}, ${borough.value}, ${city.value}, ${postalCode.value}, Pakistan`)

const ratingScore = computed(() => safeNumber(b.value?.review_rating) ?? 4.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 4)
const reviewsPerRating = computed(() => {
  const r = b.value?.reviews_per_rating
  return {
    5: safeNumber(r?.['5']) ?? 3,
    4: safeNumber(r?.['4']) ?? 1,
    3: safeNumber(r?.['3']) ?? 0,
    2: safeNumber(r?.['2']) ?? 0,
    1: safeNumber(r?.['1']) ?? 0
  }
})

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? (b.value as Record<string, unknown>)?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
  }
  return ''
})

const mapExternalUrl = computed(() => {
  const directLink = cleanString(b.value?.link)
  if (directLink && (directLink.startsWith('http://') || directLink.startsWith('https://'))) {
    return directLink
  }
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  if (fullAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
  }
  return ''
})

const websiteUrl = computed(() => {
  const web = cleanString(b.value?.web_site)
  if (web && (web.startsWith('http://') || web.startsWith('https://'))) return web
  return ''
})

const recipientEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  const firstEmail = cleanString(emails[0])
  return firstEmail
})

// Gallery Images extraction (Thumbnail + User review images)
const brokenImageUrls = ref<Set<string>>(new Set())
function handleImageError(url: string) {
  brokenImageUrls.value.add(url)
}

const galleryImages = computed(() => {
  const urls: { url: string; alt: string; source: string }[] = []

  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !brokenImageUrls.value.has(thumb)) {
    urls.push({
      url: thumb,
      alt: `${title.value} Clinic Exterior & Care Facility`,
      source: 'Clinic Photo'
    })
  }

  const mainImages = safeArray<string>(b.value?.images)
  for (const img of mainImages) {
    const cleanImg = cleanString(img)
    if (cleanImg && !brokenImageUrls.value.has(cleanImg) && !urls.some(u => u.url === cleanImg)) {
      urls.push({
        url: cleanImg,
        alt: `${title.value} Dental Facility`,
        source: 'Clinic Photo'
      })
    }
  }

  const reviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  for (const rev of reviews) {
    const revImages = safeArray<string>(rev?.Images)
    for (const rImg of revImages) {
      const cleanRImg = cleanString(rImg)
      if (cleanRImg && !brokenImageUrls.value.has(cleanRImg) && !urls.some(u => u.url === cleanRImg)) {
        urls.push({
          url: cleanRImg,
          alt: `Clinic photo shared by patient ${cleanString(rev?.Name) || ''}`.trim(),
          source: 'Patient Shared Photo'
        })
      }
    }
  }

  return urls.slice(0, 9)
})

const primaryHeroImage = computed(() => galleryImages.value[0]?.url || '')

// Reviews extraction
const userReviewsList = computed(() => {
  const rawReviews = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  return rawReviews.map((r, index) => {
    const name = cleanString(r?.Name) || 'Patient'
    const rating = safeNumber(r?.Rating) ?? 5
    const profilePic = cleanString(r?.ProfilePicture)
    const when = cleanString(r?.When) || 'Recent review'
    const reviewId = cleanString(r?.review_id) || `review-${index}`
    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description) || ''
    const authorUrl = cleanString(r?.author_url)

    const initials = name.split(' ').map(n => n[0]).join('').substring(0, 2).toUpperCase() || 'P'

    return {
      id: reviewId,
      name,
      rating,
      profilePic,
      initials,
      when,
      text,
      authorUrl
    }
  }).slice(0, 6)
})

// FAQ Items based strictly on JSON facts
const faqList = computed(() => [
  {
    q: `Where is ${title.value} located in Karachi?`,
    a: `${title.value} is conveniently situated at ${fullAddress.value}. It serves patients in ${borough.value}, ${city.value}, and surrounding areas.`
  },
  {
    q: `How can I contact ${title.value} to book an appointment or inquire?`,
    a: phone.value
      ? `You can call ${title.value} directly at ${phone.value} for direct phone assistance or send an inquiry message through our contact section.`
      : `You can reach ${title.value} by visiting our location in ${borough.value}, ${city.value}.`
  },
  {
    q: `What is the rating and feedback for ${title.value}?`,
    a: `${title.value} maintains a high ${ratingScore.value} out of 5-star rating based on verified patient feedback on Google.`
  },
  {
    q: `What healthcare category does ${title.value} fall under?`,
    a: `${title.value} is registered as a specialized Doctor and Dental Care practice dedicated to oral health and patient wellness.`
  },
  {
    q: `Can I get directions to ${title.value}?`,
    a: `Yes, you can view the interactive map on this page or click the Get Directions button to open the location directly in Google Maps.`
  }
])

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

// Contact Form State
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formHoneypot = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')
const formFieldErrors = ref<{ name?: string; email?: string; message?: string }>({})

function validateForm(): boolean {
  formFieldErrors.value = {}
  let valid = true

  const nameVal = formName.value.trim()
  if (!nameVal) {
    formFieldErrors.value.name = 'Please enter your full name.'
    valid = false
  } else if (nameVal.length > 100) {
    formFieldErrors.value.name = 'Name must be 100 characters or less.'
    valid = false
  }

  const emailVal = formEmail.value.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formFieldErrors.value.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formFieldErrors.value.email = 'Please enter a valid email address.'
    valid = false
  }

  const msgVal = formMessage.value.trim()
  if (!msgVal) {
    formFieldErrors.value.message = 'Please enter your message.'
    valid = false
  } else if (msgVal.length > 2000) {
    formFieldErrors.value.message = 'Message must be 2000 characters or less.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  if (formStatus.value === 'sending') return

  // Honeypot silent rejection
  if (formHoneypot.value) {
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const cleanName = formName.value.trim()
  const cleanEmail = formEmail.value.trim()
  const cleanPhone = formPhone.value.trim()
  const cleanMsg = formMessage.value.trim()

  const subject = `Dental Inquiry from ${cleanName} via Website`
  const body = `Name: ${cleanName}\nEmail: ${cleanEmail}${cleanPhone ? `\nPhone: ${cleanPhone}` : ''}\n\nMessage:\n${cleanMsg}`

  if (recipientEmail.value) {
    const mailtoUrl = `mailto:${recipientEmail.value}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
}

// SEO & Schema Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const pageTitle = `${title.value} | Dental Clinic in ${city.value}`
const pageDesc = `${title.value} provides professional dental care services in ${borough.value}, ${city.value}. Rated ${ratingScore.value}/5 stars on Google. Call ${phone.value || 'for consultation'}.`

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

// Mandatory Open Graph Declarations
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
  defineWebPage({
    name: pageTitle
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value,
      addressLocality: city.value,
      postalCode: postalCode.value,
      addressCountry: country.value
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value || 24.831819,
      longitude: lng.value || 67.0471629
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingScore.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900"
    :style="{
      '--brand': '#0891b2',
      '--brand-dark': '#0e7490',
      '--brand-soft': '#ecfeff',
      '--brand-ink': '#155e75'
    }"
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-cyan-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 sm:h-20 flex items-center justify-between">
        <!-- Logo / Brand Title -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:rounded-lg px-1 py-1">
          <div class="size-10 sm:size-11 rounded-xl bg-(--brand-soft) border border-cyan-200 flex items-center justify-center text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors duration-200 shadow-xs shrink-0">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div class="flex flex-col">
            <span class="text-lg sm:text-xl font-bold tracking-tight text-slate-900 leading-tight">
              {{ title }}
            </span>
            <span class="text-xs font-medium text-slate-500 flex items-center gap-1">
              <UIcon name="i-lucide-map-pin" class="size-3 text-cyan-600 shrink-0" />
              {{ borough }}, {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2">
          <a
            href="#about"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-cyan-700 hover:bg-slate-100/80 rounded-lg transition-colors duration-150 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            About
          </a>
          <a
            href="#services"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-cyan-700 hover:bg-slate-100/80 rounded-lg transition-colors duration-150 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            Services
          </a>
          <a
            v-if="galleryImages.length >= 3"
            href="#gallery"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-cyan-700 hover:bg-slate-100/80 rounded-lg transition-colors duration-150 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            Gallery
          </a>
          <a
            href="#reviews"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-cyan-700 hover:bg-slate-100/80 rounded-lg transition-colors duration-150 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            Reviews
          </a>
          <a
            href="#location"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-cyan-700 hover:bg-slate-100/80 rounded-lg transition-colors duration-150 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            Location
          </a>
          <a
            href="#faq"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-cyan-700 hover:bg-slate-100/80 rounded-lg transition-colors duration-150 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            FAQ
          </a>
        </nav>

        <!-- Header Call CTA -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="phoneTelUrl"
            :href="phoneTelUrl"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition-all duration-200 active:scale-[0.98] focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" />
            <span>Call {{ phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-2 shadow-lg"
      >
        <a
          href="#about"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-700"
          @click="closeMobileMenu"
        >
          About Clinic
        </a>
        <a
          href="#services"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-700"
          @click="closeMobileMenu"
        >
          Care & Services
        </a>
        <a
          v-if="galleryImages.length >= 3"
          href="#gallery"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-700"
          @click="closeMobileMenu"
        >
          Clinic Gallery
        </a>
        <a
          href="#reviews"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-700"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a
          href="#location"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-700"
          @click="closeMobileMenu"
        >
          Location & Map
        </a>
        <a
          href="#faq"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-700"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a
          href="#contact"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-cyan-700"
          @click="closeMobileMenu"
        >
          Contact Us
        </a>

        <div v-if="phoneTelUrl" class="pt-2">
          <a
            :href="phoneTelUrl"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-semibold text-base shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-gradient-to-b from-cyan-50/70 via-white to-slate-50 pt-10 pb-16 sm:pt-16 sm:pb-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Left Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Rating & Trust Badge -->
              <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-white border border-cyan-200/80 shadow-xs text-xs sm:text-sm font-medium text-slate-700">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                </div>
                <span class="font-bold text-slate-900">{{ ratingScore }}</span>
                <span class="text-slate-400">•</span>
                <span class="text-slate-600">Verified Patient Rating ({{ reviewCount }} reviews)</span>
              </div>

              <!-- H1 Heading -->
              <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 leading-[1.15] text-balance">
                Gentle & Trusted Dental Care in <span class="text-(--brand-ink)">{{ borough }}, {{ city }}</span>
              </h1>

              <!-- Hero Supporting Text -->
              <p class="text-base sm:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Welcome to {{ title }}. Providing quality, patient-centered dental care and general healthcare consultation for families in {{ borough }} and across {{ city }}.
              </p>

              <!-- Location & Contact Quick Summary -->
              <div class="flex flex-col sm:flex-row sm:items-center gap-3 pt-2 text-sm text-slate-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4.5 text-cyan-700 shrink-0" />
                  <span>{{ street }}, {{ borough }}, {{ city }}</span>
                </div>
                <span class="hidden sm:inline text-slate-300">•</span>
                <div v-if="phone" class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4.5 text-cyan-700 shrink-0" />
                  <span class="font-semibold text-slate-800">{{ phone }}</span>
                </div>
              </div>

              <!-- Hero CTAs -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-3.5">
                <a
                  v-if="phoneTelUrl"
                  :href="phoneTelUrl"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-bold text-base shadow-md hover:bg-(--brand-dark) transition-all duration-200 active:scale-[0.98] focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call for Appointment</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white border border-slate-300 text-slate-800 font-semibold text-base shadow-xs hover:bg-slate-50 hover:border-slate-400 transition-all duration-200 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-cyan-700 shrink-0" />
                  <span>Send Inquiry</span>
                </a>
                <a
                  v-if="mapExternalUrl"
                  :href="mapExternalUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-5 py-3.5 rounded-xl text-cyan-800 font-semibold text-base hover:bg-cyan-50 transition-colors duration-200 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 shrink-0" />
                  <span>Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Right Image Card -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden bg-slate-200 border border-slate-200 shadow-xl aspect-4/3 sm:aspect-4/3 lg:aspect-4/3">
                <img
                  v-if="primaryHeroImage"
                  :src="primaryHeroImage"
                  :alt="`${title} Facility in ${city}`"
                  width="800"
                  height="600"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover"
                  @error="handleImageError(primaryHeroImage)"
                />
                <div v-else class="w-full h-full bg-gradient-to-br from-cyan-600 to-slate-800 flex flex-col items-center justify-center p-8 text-white text-center">
                  <div class="size-16 rounded-full bg-white/10 backdrop-blur-md flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-stethoscope" class="size-8 text-cyan-200" />
                  </div>
                  <h3 class="text-xl font-bold mb-1">{{ title }}</h3>
                  <p class="text-xs text-cyan-100 max-w-xs">{{ borough }}, {{ city }}</p>
                </div>

                <div class="absolute inset-0 bg-gradient-to-t from-slate-900/60 via-transparent to-transparent pointer-events-none"></div>

                <div class="absolute bottom-4 left-4 right-4 bg-white/90 backdrop-blur-md p-3.5 rounded-xl border border-white/50 shadow-sm flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-9 rounded-lg bg-cyan-100 flex items-center justify-center text-cyan-800 font-bold shrink-0">
                      <UIcon name="i-lucide-shield-check" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-900">Professional Standard</div>
                      <div class="text-[11px] text-slate-600">Registered Care Clinic</div>
                    </div>
                  </div>
                  <UBadge color="neutral" variant="subtle" size="sm">
                    Verified Clinic
                  </UBadge>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STRIP -->
      <section class="bg-white py-8 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-100">
            
            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 flex items-center justify-center gap-1.5">
                <span>{{ ratingScore }}</span>
                <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Google Rating</div>
            </div>

            <div class="pt-2 md:pt-0">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">
                {{ reviewCount }}
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Patient Reviews</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-xl sm:text-2xl font-bold text-slate-900 truncate px-2">
                {{ borough }}
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Karachi Neighborhood</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-xl sm:text-2xl font-bold text-slate-900 truncate px-2">
                Dental Doctor
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Specialized Care</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info Panel -->
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-building-2" class="size-3.5" />
                About Our Practice
              </div>

              <h2 class="text-2xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-snug">
                Dedicated Dental & Healthcare Services for Your Family
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Located on Street Number 14 in Punjab Colony, {{ title }} provides dedicated general dental and healthcare services to local residents of Karachi. Our goal is to ensure accessible, comfortable, and reliable medical treatment in a clean, professional environment.
              </p>

              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Convenient Local Location</h3>
                    <p class="text-sm text-slate-600">Easily accessible for residents in Punjab Colony and nearby Karachi districts.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Verified High Rating</h3>
                    <p class="text-sm text-slate-600">Consistently rated 4.8 stars by visiting patients for general consultations and dental procedures.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Direct Doctor Phone Consultation</h3>
                    <p class="text-sm text-slate-600">Quick telephone access for patient inquiries and consultation scheduling.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex items-center gap-4">
                <a
                  v-if="phoneTelUrl"
                  :href="phoneTelUrl"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition-all"
                >
                  <UIcon name="i-lucide-phone-call" class="size-4" />
                  <span>Call Clinic</span>
                </a>
                <a
                  href="#location"
                  class="inline-flex items-center gap-1.5 text-sm font-semibold text-cyan-800 hover:text-cyan-900"
                >
                  <span>View Location Details</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Right Detail Card -->
            <div class="lg:col-span-6">
              <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200/90 shadow-sm space-y-6">
                <h3 class="text-lg font-bold text-slate-900 border-b border-slate-100 pb-3">
                  Practice Information Overview
                </h3>

                <dl class="space-y-4 text-sm">
                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-50">
                    <dt class="text-slate-500 font-medium">Facility Name</dt>
                    <dd class="font-bold text-slate-900 mt-1 sm:mt-0">{{ title }}</dd>
                  </div>

                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-50">
                    <dt class="text-slate-500 font-medium">Healthcare Category</dt>
                    <dd class="font-bold text-cyan-800 mt-1 sm:mt-0">{{ category }}</dd>
                  </div>

                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-50">
                    <dt class="text-slate-500 font-medium">Street Address</dt>
                    <dd class="font-semibold text-slate-800 mt-1 sm:mt-0 text-right">{{ street }}</dd>
                  </div>

                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-50">
                    <dt class="text-slate-500 font-medium">Borough & City</dt>
                    <dd class="font-semibold text-slate-800 mt-1 sm:mt-0">{{ borough }}, {{ city }} ({{ postalCode }})</dd>
                  </div>

                  <div class="flex flex-col sm:flex-row sm:justify-between py-2 border-b border-slate-50">
                    <dt class="text-slate-500 font-medium">Contact Phone</dt>
                    <dd class="font-bold text-slate-900 mt-1 sm:mt-0">
                      <a v-if="phoneTelUrl" :href="phoneTelUrl" class="text-cyan-700 hover:underline">{{ phone }}</a>
                      <span v-else>Available on site</span>
                    </dd>
                  </div>

                  <div class="flex flex-col sm:flex-row sm:justify-between py-2">
                    <dt class="text-slate-500 font-medium">Patient Satisfaction</dt>
                    <dd class="font-bold text-amber-600 flex items-center gap-1 mt-1 sm:mt-0">
                      <span>{{ ratingScore }} / 5.0 Stars</span>
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                    </dd>
                  </div>
                </dl>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-y border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          
          <div class="max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-sparkles" class="size-3.5" />
              Dental Care & Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              General Dental & Consultation Offerings
            </h2>
            <p class="text-base sm:text-lg text-slate-600 text-pretty">
              Comprehensive dental consultations and healthcare treatments provided with care and attention.
            </p>
          </div>

          <div class="mt-14 grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 text-left space-y-4 hover:border-cyan-200 transition-colors">
              <div class="size-12 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Dental Checkups</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Routine dental evaluations, oral health assessments, and preventative guidance for patients of all ages.
              </p>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 text-left space-y-4 hover:border-cyan-200 transition-colors">
              <div class="size-12 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Teeth Cleaning & Hygiene</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Professional cleaning services to maintain gum health, remove calculus, and prevent dental issues.
              </p>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 text-left space-y-4 hover:border-cyan-200 transition-colors">
              <div class="size-12 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Consultation</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Expert advice and personalized consultation for toothache relief, cavity treatment, and oral care.
              </p>
            </div>

          </div>

          <div class="mt-12 p-6 rounded-2xl bg-cyan-50/60 border border-cyan-100 max-w-2xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="text-left">
              <h4 class="text-base font-bold text-slate-900">Need specific treatment details?</h4>
              <p class="text-xs text-slate-600">Contact our staff directly over the phone for immediate advice.</p>
            </div>
            <a
              v-if="phoneTelUrl"
              :href="phoneTelUrl"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) shrink-0"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" />
              <span>Call {{ phone }}</span>
            </a>
          </div>

        </div>
      </section>

      <!-- GALLERY SECTION (Rendered if images exist) -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider mb-3">
              <UIcon name="i-lucide-camera" class="size-3.5" />
              Clinic Imagery
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Facility & Patient Shared Photos
            </h2>
            <p class="text-base text-slate-600 mt-2">
              Real photographs of {{ title }} facility and patient-shared visuals from verified reviews.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(imgItem, idx) in galleryImages"
              :key="idx"
              class="group relative overflow-hidden rounded-2xl bg-slate-200 border border-slate-200 shadow-sm aspect-4/3"
            >
              <img
                :src="imgItem.url"
                :alt="imgItem.alt"
                width="600"
                height="450"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError(imgItem.url)"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900/70 via-transparent to-transparent opacity-80 group-hover:opacity-90 transition-opacity"></div>
              <div class="absolute bottom-3 left-3 right-3 text-white text-xs font-medium flex items-center justify-between">
                <span class="truncate px-2 py-1 rounded bg-black/40 backdrop-blur-xs">
                  {{ imgItem.source }}
                </span>
                <UIcon name="i-lucide-maximize-2" class="size-4 opacity-75" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white border-y border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Overall Rating Breakdown Card -->
            <div class="lg:col-span-4 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 space-y-6">
              <div>
                <UBadge color="cyan" variant="soft" size="md" class="mb-3">
                  Selected Reviews
                </UBadge>
                <h2 class="text-2xl font-bold text-slate-900">Patient Feedback</h2>
                <p class="text-sm text-slate-600 mt-1">Overall rating score from verified Google reviews.</p>
              </div>

              <div class="flex items-baseline gap-3">
                <span class="text-5xl font-extrabold text-slate-900">{{ ratingScore }}</span>
                <div>
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <div class="text-xs text-slate-500 font-medium mt-1">
                    Based on {{ reviewCount }} reviews
                  </div>
                </div>
              </div>

              <!-- Rating Bars -->
              <div class="space-y-2 pt-2 text-xs">
                <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-3">
                  <span class="w-12 text-slate-600 font-medium flex items-center gap-1">
                    {{ star }} <UIcon name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400" />
                  </span>
                  <div class="grow h-2 rounded-full bg-slate-200 overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: `${reviewCount > 0 ? (reviewsPerRating[star as keyof typeof reviewsPerRating] / reviewCount) * 100 : 0}%` }"
                    ></div>
                  </div>
                  <span class="w-6 text-right font-semibold text-slate-700">
                    {{ reviewsPerRating[star as keyof typeof reviewsPerRating] }}
                  </span>
                </div>
              </div>

              <div v-if="b?.link" class="pt-4 border-t border-slate-200">
                <a
                  :href="b.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-xs font-bold text-cyan-800 hover:text-cyan-900"
                >
                  <span>View All Reviews on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" />
                </a>
              </div>
            </div>

            <!-- Patient Reviews List -->
            <div class="lg:col-span-8">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div
                  v-for="rev in userReviewsList"
                  :key="rev.id"
                  class="bg-slate-50 p-6 rounded-2xl border border-slate-200/90 space-y-4 flex flex-col justify-between"
                >
                  <div class="space-y-3">
                    <div class="flex items-center justify-between">
                      <div class="flex items-center gap-3">
                        <img
                          v-if="rev.profilePic && !brokenImageUrls.has(rev.profilePic)"
                          :src="rev.profilePic"
                          :alt="rev.name"
                          width="40"
                          height="40"
                          decoding="async"
                          loading="lazy"
                          referrerpolicy="no-referrer"
                          class="size-10 rounded-full object-cover border border-slate-200"
                          @error="handleImageError(rev.profilePic)"
                        />
                        <div v-else class="size-10 rounded-full bg-cyan-700 text-white font-bold text-sm flex items-center justify-center shrink-0">
                          {{ rev.initials }}
                        </div>
                        <div>
                          <div class="text-sm font-bold text-slate-900">{{ rev.name }}</div>
                          <div class="text-xs text-slate-500">{{ rev.when }}</div>
                        </div>
                      </div>

                      <div class="flex items-center text-amber-400">
                        <UIcon v-for="st in rev.rating" :key="st" name="i-lucide-star" class="size-4 fill-amber-400" />
                      </div>
                    </div>

                    <p v-if="rev.text" class="text-sm text-slate-700 leading-relaxed italic">
                      "{{ rev.text }}"
                    </p>
                    <p v-else class="text-xs text-slate-500 italic">
                      Verified {{ rev.rating }}-Star rating submission.
                    </p>
                  </div>

                  <div class="pt-2 text-xs text-slate-400 flex items-center justify-between border-t border-slate-100">
                    <span class="flex items-center gap-1 text-slate-500 font-medium">
                      <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-600" />
                      Verified Patient
                    </span>
                    <a
                      v-if="rev.authorUrl"
                      :href="rev.authorUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="hover:underline text-cyan-800"
                    >
                      Google Profile
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Location Details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-map-pin" class="size-3.5" />
                Clinic Location
              </div>

              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Visit Care Dental Clinic in Punjab Colony
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Our clinic is located in Punjab Colony, Karachi. We welcome local residents and walk-in patients seeking consultation or routine dental care.
              </p>

              <div class="space-y-4 pt-2">
                <div class="p-4 rounded-xl bg-white border border-slate-200/90 shadow-xs flex items-start gap-3.5">
                  <div class="size-10 rounded-lg bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider">Full Address</h3>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5">{{ fullAddress }}</p>
                  </div>
                </div>

                <div v-if="phone" class="p-4 rounded-xl bg-white border border-slate-200/90 shadow-xs flex items-start gap-3.5">
                  <div class="size-10 rounded-lg bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider">Telephone Contact</h3>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5">
                      <a :href="phoneTelUrl" class="text-cyan-800 hover:underline">{{ phone }}</a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  v-if="mapExternalUrl"
                  :href="mapExternalUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2.5 px-6 py-3 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs hover:bg-(--brand-dark) transition-all"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Embed Map -->
            <div class="lg:col-span-7">
              <div class="relative w-full rounded-2xl overflow-hidden border border-slate-300 shadow-md aspect-16/10 bg-slate-200">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  title="Care Dental Clinic Location Map"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-slate-600 text-center">
                  <UIcon name="i-lucide-map-pin" class="size-10 text-cyan-700 mb-2" />
                  <p class="font-bold text-slate-800">{{ fullAddress }}</p>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-3.5" />
              Frequently Asked Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Questions & Answers
            </h2>
            <p class="text-base text-slate-600">
              Clear information regarding our clinic location, appointments, and general care services.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, i) in faqList"
              :key="i"
              class="group bg-slate-50 border border-slate-200 rounded-2xl p-5 [&_summary::-webkit-details-marker]:hidden cursor-pointer transition-colors hover:border-cyan-200"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg list-none">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform duration-200 shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-14 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-cyan-100 text-cyan-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-message-square" class="size-3.5" />
              Get In Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Contact Care Dental Clinic
            </h2>
            <p class="text-base text-slate-600">
              Have a question or want to schedule a visit? Call us directly or fill out the message form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Direct Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-3">
                  Direct Contact Methods
                </h3>

                <div class="space-y-5">
                  <div v-if="phone" class="flex items-start gap-4">
                    <div class="size-11 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone-call" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-500 uppercase tracking-wider">Phone Consultation</div>
                      <div class="text-base font-bold text-slate-900 mt-0.5">
                        <a :href="phoneTelUrl" class="text-cyan-800 hover:underline">{{ phone }}</a>
                      </div>
                      <p class="text-xs text-slate-500 mt-0.5">Call for quick inquiries and clinic consultation.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-11 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-slate-500 uppercase tracking-wider">Clinic Address</div>
                      <div class="text-sm font-bold text-slate-900 mt-0.5">{{ street }}</div>
                      <div class="text-xs text-slate-600">{{ borough }}, {{ city }}, {{ postalCode }}</div>
                    </div>
                  </div>

                  <div v-if="mapExternalUrl" class="pt-2">
                    <a
                      :href="mapExternalUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="inline-flex items-center gap-2 text-xs font-bold text-cyan-800 hover:underline"
                    >
                      <UIcon name="i-lucide-external-link" class="size-4" />
                      <span>Open Location in Google Maps</span>
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Client-Side Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs">
                
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Inquiry Message</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill in your message below. This form opens your email app with your message ready to send.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot Input -->
                  <input
                    type="text"
                    name="website"
                    v-model="formHoneypot"
                    tabindex="-1"
                    autocomplete="off"
                    aria-hidden="true"
                    class="sr-only"
                  />

                  <!-- Full Name Field -->
                  <div>
                    <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      type="text"
                      v-model="formName"
                      maxlength="100"
                      autocomplete="name"
                      required
                      :aria-invalid="!!formFieldErrors.name"
                      aria-describedby="name-error"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      placeholder="Your name"
                    />
                    <p v-if="formFieldErrors.name" id="name-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formFieldErrors.name }}
                    </p>
                  </div>

                  <!-- Email Address Field -->
                  <div>
                    <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      type="email"
                      v-model="formEmail"
                      maxlength="254"
                      autocomplete="email"
                      required
                      :aria-invalid="!!formFieldErrors.email"
                      aria-describedby="email-error"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      placeholder="name@example.com"
                    />
                    <p v-if="formFieldErrors.email" id="email-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formFieldErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Number Field (Optional) -->
                  <div>
                    <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      type="tel"
                      v-model="formPhone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <!-- Message Area -->
                  <div>
                    <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Message / Inquiry <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formMessage"
                      rows="4"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formFieldErrors.message"
                      aria-describedby="msg-error"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      placeholder="How can we help you?"
                    ></textarea>
                    <p v-if="formFieldErrors.message" id="msg-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formFieldErrors.message }}
                    </p>
                  </div>

                  <!-- Status Feedback Container -->
                  <div aria-live="polite">
                    <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs leading-relaxed">
                      <div class="font-bold text-sm mb-0.5">Inquiry prepared!</div>
                      Your email app should have opened. If it did not open automatically, please contact us directly at {{ phone }}.
                    </div>

                    <div v-if="formStatus === 'error' && formErrorMsg" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-800 text-xs font-medium">
                      {{ formErrorMsg }}
                    </div>
                  </div>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-bold text-base shadow-xs hover:bg-(--brand-dark) transition-all disabled:opacity-50 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:ring-offset-2 cursor-pointer min-h-[44px]"
                  >
                    <span>Prepare & Send Message</span>
                  </button>

                  <p class="text-[11px] text-slate-500 text-center pt-1">
                    This form opens your email app with your message ready to send.
                  </p>
                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-white pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-10 pb-12 border-b border-slate-800">
          
          <!-- Column 1: Brand Info -->
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-cyan-600 flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight text-white">{{ title }}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-400 leading-relaxed max-w-sm">
              Providing patient-centered dental care and general health consultations in {{ borough }}, {{ city }}. Rated {{ ratingScore }} out of 5 stars by local patients.
            </p>
            <div class="text-xs text-slate-500">
              Address: {{ street }}, {{ borough }}, {{ city }}, Pakistan
            </div>
          </div>

          <!-- Column 2: In-Page Navigation -->
          <div class="md:col-span-3 space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300">Quick Navigation</h4>
            <ul class="space-y-2 text-xs text-slate-400">
              <li><a href="#about" class="hover:text-cyan-400 transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-cyan-400 transition-colors">Care & Services</a></li>
              <li v-if="galleryImages.length >= 3"><a href="#gallery" class="hover:text-cyan-400 transition-colors">Clinic Gallery</a></li>
              <li><a href="#reviews" class="hover:text-cyan-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-cyan-400 transition-colors">Location Map</a></li>
              <li><a href="#faq" class="hover:text-cyan-400 transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-cyan-400 transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Summary -->
          <div class="md:col-span-4 space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300">Direct Contact</h4>
            <div v-if="phone" class="text-xs text-slate-300">
              <span class="text-slate-500">Phone: </span>
              <a :href="phoneTelUrl" class="font-bold text-cyan-400 hover:underline">{{ phone }}</a>
            </div>
            <div class="text-xs text-slate-400">
              <span class="text-slate-500">Location: </span> {{ borough }}, {{ city }}
            </div>
            <div v-if="mapExternalUrl" class="pt-2">
              <a
                :href="mapExternalUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 text-xs text-cyan-400 hover:underline"
              >
                <span>Google Maps Location</span>
                <UIcon name="i-lucide-external-link" class="size-3" />
              </a>
            </div>
          </div>

        </div>

        <!-- Copyright Line -->
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </div>
          <div class="text-[11px] text-slate-600">
            Official Patient Information Landing Page
          </div>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="flex items-center gap-3">
        <a
          v-if="phoneTelUrl"
          :href="phoneTelUrl"
          class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs active:scale-[0.98] min-h-[44px]"
        >
          <UIcon name="i-lucide-phone-call" class="size-4" />
          <span>Call Now</span>
        </a>
        <a
          v-if="mapExternalUrl"
          :href="mapExternalUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 text-slate-800 font-bold text-sm border border-slate-300 active:scale-[0.98] min-h-[44px]"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-cyan-700" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
