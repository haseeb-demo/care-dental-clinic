<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => rawData.value)

useSeoMeta({
  title: `${b.value?.title || 'Dental Care'} | Dental Clinic in Karachi`,
  description: `Professional dental care services at ${b.value?.title || 'our clinic'} in Punjab Colony, Karachi. Providing quality dental health solutions with a focus on patient comfort.`,
  ogTitle: `${b.value?.title || 'Dental Care'} | Karachi`,
  ogDescription: 'Trusted dental clinic offering professional oral health services in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Care'}`,
  twitterDescription: 'Quality dental health services in Karachi.'
})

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

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const mobileMenuOpen = ref(false)

const cleanString = (val: unknown) => typeof val === 'string' ? val.trim() : ''

const address = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean).join(', ')
})

const reviews = computed(() => {
  return (b.value?.user_reviews || [])
    .filter(r => r.Rating)
    .sort((a, b) => new Date(b.published_at || 0).getTime() - new Date(a.published_at || 0).getTime())
    .slice(0, 6)
})

const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@care-dental.example'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via the website')}&body=${encodeURIComponent('Name: ' + form.value.name + '\nPhone: ' + form.value.phone + '\n\nMessage:\n' + form.value.message)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-stone-200">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold tracking-tight">{{ b?.title }}</a>
        <div class="hidden md:flex items-center gap-6 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">Book Appointment</a>
        </div>
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <div v-if="mobileMenuOpen" class="md:hidden fixed inset-0 z-50 bg-white p-4">
      <button class="mb-8 p-2" @click="mobileMenuOpen = false"><UIcon name="i-lucide-x" class="size-6" /></button>
      <div class="flex flex-col gap-4 text-lg font-medium">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#services" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </div>

    <main>
      <section id="top" class="container mx-auto px-4 py-20 md:py-32 flex flex-col items-center text-center">
        <UBadge color="teal" variant="soft" class="mb-4">Professional Dental Care</UBadge>
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tighter text-balance mb-6">{{ b?.title }}</h1>
        <p class="text-xl text-stone-600 max-w-2xl mb-8">Comprehensive dental solutions for your oral health in Karachi. Committed to patient care and reliable treatments.</p>
        <div class="flex flex-col sm:flex-row gap-4">
          <a href="#contact" class="px-8 py-3 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark)">Book Appointment</a>
          <a :href="`tel:${b?.phone}`" class="px-8 py-3 bg-stone-100 text-stone-900 rounded-lg font-semibold hover:bg-stone-200">Call Now</a>
        </div>
        <div v-if="b?.review_rating" class="mt-8 flex items-center gap-2">
          <div class="flex text-amber-400">
            <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(b.review_rating) ? 'fill-current' : ''" />
          </div>
          <span class="text-sm text-stone-500">{{ b.review_rating }} from {{ b.review_count }} reviews</span>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-24">
        <div class="container mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Quality care for your smile</h2>
            <p class="text-stone-600 mb-4">At {{ b?.title }}, we prioritize your dental health through professional services in a comfortable environment. Located conveniently in Punjab Colony, our clinic serves the local community with dedicated attention to oral hygiene and restoration.</p>
            <p class="text-stone-600">Our approach is centered on patient comfort and clear communication. Whether you are looking for routine check-ups or specific treatments, we are here to support your oral health journey.</p>
          </div>
          <div class="bg-white p-2 rounded-2xl shadow-xl rotate-1">
            <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" class="rounded-xl w-full h-80 object-cover" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="services" class="py-24 container mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Our Core Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div class="p-8 border border-stone-200 rounded-2xl hover:border-(--brand)">
            <UIcon name="i-lucide-check-circle" class="size-8 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-2">General Dentistry</h3>
            <p class="text-stone-600 text-sm">Comprehensive examinations, cleaning, and routine check-ups to maintain optimal oral hygiene for you and your family.</p>
          </div>
          <div class="p-8 border border-stone-200 rounded-2xl hover:border-(--brand)">
            <UIcon name="i-lucide-smile" class="size-8 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-2">Restorative Care</h3>
            <p class="text-stone-600 text-sm">Addressing dental issues such as cavities and tooth damage with professional filling and restoration techniques.</p>
          </div>
          <div class="p-8 border border-stone-200 rounded-2xl hover:border-(--brand)">
            <UIcon name="i-lucide-stethoscope" class="size-8 text-(--brand) mb-4" />
            <h3 class="text-xl font-semibold mb-2">Consultation</h3>
            <p class="text-stone-600 text-sm">Professional advice on dental health treatments and personalized oral care plans tailored to your specific needs.</p>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-24 bg-stone-50">
        <div class="container mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-stone-100">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-semibold text-sm">{{ rev.Name }}</p>
                  <div class="flex text-amber-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (rev.Rating || 0) ? 'fill-current' : ''" />
                  </div>
                </div>
              </div>
              <p class="text-stone-600 text-sm italic">{{ rev.text_original || rev.Description || 'Excellent dental service.' }}</p>
              <p class="text-[10px] text-stone-400 mt-4 uppercase tracking-wider">{{ rev.When }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 container mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="text-stone-600 mb-8">We are ready to assist you with your dental care needs. Reach out to us via phone or use the form to send an enquiry.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
            </div>
          </div>
          <div class="bg-stone-50 p-8 rounded-2xl">
            <form @submit.prevent="submitForm" class="space-y-4">
              <input type="text" v-model="form.name" placeholder="Name" required class="w-full p-3 rounded-lg border border-stone-200" />
              <input type="email" v-model="form.email" placeholder="Email" required class="w-full p-3 rounded-lg border border-stone-200" />
              <input type="tel" v-model="form.phone" placeholder="Phone (Optional)" class="w-full p-3 rounded-lg border border-stone-200" />
              <textarea v-model="form.message" placeholder="Message" required class="w-full p-3 rounded-lg border border-stone-200 h-32"></textarea>
              <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" />
              <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark)">Send Enquiry</button>
              <p class="text-xs text-stone-500 text-center">This form opens your email app with your message ready to send.</p>
              <p v-if="status === 'success'" class="text-sm text-emerald-600 text-center font-medium">Your email app should have opened.</p>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-stone-900 text-stone-400 py-12">
      <div class="container mx-auto px-4 text-center">
        <p class="text-white font-bold mb-2">{{ b?.title }}</p>
        <p class="text-sm mb-8">Providing professional dental care services to the Karachi community.</p>
        <p class="text-xs border-t border-stone-800 pt-8">&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-stone-200 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-3 bg-stone-100 rounded-lg font-semibold">Call</a>
      <a href="#contact" class="flex-1 text-center py-3 bg-(--brand) text-white rounded-lg font-semibold">Book</a>
    </div>
  </div>
</template>

<style>
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand\) { color: var(--brand); }
.border-\(--brand\):hover { border-color: var(--brand); }
</style>
