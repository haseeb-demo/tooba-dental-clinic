<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

useSeoMeta({
  title: `${b.value?.title || 'Tooba Dental Clinic'} | ${b.value?.category || 'Dental clinic'} in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental care services at ${b.value?.title || 'Tooba Dental Clinic'} located in ${b.value?.complete_address?.borough || b.value?.complete_address?.city || 'Karachi'}. Contact us at ${b.value?.phone || '+92 327 2060744'}.`,
  ogTitle: `${b.value?.title || 'Tooba Dental Clinic'} | ${b.value?.category || 'Dental clinic'}`,
  ogDescription: `Professional dental care services at ${b.value?.title || 'Tooba Dental Clinic'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Tooba Dental Clinic'}`,
  twitterDescription: `Professional dental care services at ${b.value?.title || 'Tooba Dental Clinic'}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

useSchemaOrg([
  defineWebPage({
    name: b.value?.title || 'Tooba Dental Clinic'
  }),
  defineWebSite({
    name: b.value?.title || 'Tooba Dental Clinic'
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value?.title || 'Tooba Dental Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || undefined,
      addressLocality: b.value?.complete_address?.city || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || undefined
    },
    geo: (b.value?.latitude && b.value?.longitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    openingHoursSpecification: b.value?.open_hours ? Object.entries(b.value.open_hours).map(([day, times]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(times) && times[0] ? times[0].split('–')[0] : undefined,
      closes: Array.isArray(times) && times[0] ? times[0].split('–')[1] : undefined
    })).filter(spec => spec.opens && spec.closes) : undefined,
    aggregateRating: (b.value?.review_count && b.value?.review_rating) ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDayName.value = days[new Date().getDay()]
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const handleContactSubmit = () => {
  if (formWebsite.value) {
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill in all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const businessEmail = Array.isArray(b.value?.emails) && b.value.emails[0] ? b.value.emails[0] : ''
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)
  
  const mailtoLink = businessEmail 
    ? `mailto:${businessEmail}?subject=${subject}&body=${body}`
    : `mailto:?subject=${subject}&body=${body}`

  window.location.href = mailtoLink
  formStatus.value = 'success'
}

const cleanedReviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => r && (r.Description || r.text_original || r.text_translated || r.Rating)).slice(0, 6)
})

const addressString = computed(() => {
  const addr = b.value?.address
  if (typeof addr === 'string' && addr.trim()) return addr.trim()
  const comp = b.value?.complete_address
  if (!comp) return ''
  return [comp.street, comp.borough, comp.city, comp.postal_code, comp.country].filter(Boolean).join(', ')
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude ?? b.value?.longitude
  if (typeof lat === 'number' && typeof lng === 'number' && Number.isFinite(lat) && Number.isFinite(lng)) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = addressString.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude ?? b.value?.longitude
  if (typeof lat === 'number' && typeof lng === 'number' && Number.isFinite(lat) && Number.isFinite(lng)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  const addr = addressString.value
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  }
  return b.value?.link || ''
})

const faqList = computed(() => {
  const items = []
  if (b.value?.open_hours) {
    items.push({
      question: 'What are your opening hours?',
      answer: 'We are open throughout the week with standard timings displayed in our opening hours section. Please check specific daily schedules before visiting.'
    })
  }
  if (addressString.value) {
    items.push({
      question: 'Where is the clinic located?',
      answer: `Our clinic is conveniently located at ${addressString.value}.`
    })
  }
  if (b.value?.phone) {
    items.push({
      question: 'How can I schedule an appointment or contact you?',
      answer: `You can reach us directly by phone at ${b.value.phone} or by using the contact form on this page.`
    })
  }
  items.push({
    question: 'What professional services do you offer?',
    answer: `As a professional ${b.value?.category || 'dental clinic'}, we provide dedicated care tailored to patient health and comfort.`
  })
  return items
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-700">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 font-bold text-xl text-zinc-900 tracking-tight">
          <span class="size-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
            <UIcon name="i-lucide-activity" class="size-5" />
          </span>
          <span>{{ b?.title || 'Tooba Dental Clinic' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 hover:text-(--brand-ink) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton as="a" href="#contact" size="sm" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-lg shadow-xs transition-all">
            Contact Us
          </UButton>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-2 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 py-2 text-sm font-semibold text-zinc-900 bg-zinc-50 rounded-lg">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton as="a" href="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-2.5 rounded-lg text-center" @click="mobileMenuOpen = false">
            Contact Us
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-linear-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional {{ b?.category || 'Dental Care' }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Tooba Dental Clinic' }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated dental health services focused on quality patient comfort and comprehensive care in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}.
              </p>
              
              <div v-if="b?.review_count && b?.review_rating" class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </template>
                </div>
                <span class="text-sm font-semibold text-zinc-900">{{ b.review_rating }} out of 5</span>
                <span class="text-zinc-400">•</span>
                <span class="text-sm text-zinc-600">{{ b.review_count }} verified reviews</span>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton as="a" href="#contact" size="lg" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-3.5 rounded-xl shadow-md transition-all">
                  Book an Appointment
                </UButton>
                <UButton as="a" href="#services" size="lg" variant="ghost" class="w-full sm:w-auto text-zinc-700 hover:text-zinc-900 font-semibold px-6 py-3.5 rounded-xl border border-zinc-300 hover:bg-zinc-50 transition-all">
                  Explore Services
                </UButton>
              </div>

              <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-8 border-t border-zinc-200 text-left">
                <div v-if="b?.complete_address?.city" class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-zinc-500">Location</p>
                    <p class="text-sm font-semibold text-zinc-900 truncate max-w-[160px]">{{ b.complete_address.city }}</p>
                  </div>
                </div>
                <div v-if="b?.phone" class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone-call" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-zinc-500">Direct Line</p>
                    <p class="text-sm font-semibold text-zinc-900">{{ b.phone }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 col-span-2 sm:col-span-1">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-zinc-500">Schedule</p>
                    <p class="text-sm font-semibold text-zinc-900">Open Mon–Sat</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl overflow-hidden shadow-2xl border border-zinc-200 bg-zinc-100 aspect-4/3 flex items-center justify-center">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Tooba Dental Clinic exterior or interior" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="text-center p-8 space-y-3">
                  <div class="size-16 rounded-full bg-(--brand-soft) text-(--brand-ink) mx-auto flex items-center justify-center">
                    <UIcon name="i-lucide-stethoscope" class="size-8" />
                  </div>
                  <h3 class="font-semibold text-zinc-800 text-lg">Professional Care</h3>
                  <p class="text-sm text-zinc-500 max-w-xs">Your trusted local destination for reliable dental healthcare services.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-zinc-50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-2xl font-bold text-zinc-900">{{ b?.review_rating || '5.0' }} / 5.0</p>
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Patient Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl font-bold text-zinc-900">{{ b?.review_count || '2' }}+</p>
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Verified Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl font-bold text-zinc-900">Mon–Sat</p>
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Operating Days</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl font-bold text-zinc-900">Karachi</p>
              <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                {{ b?.description || 'Tooba Dental Clinic provides dedicated dental care services tailored to meet your family’s needs. Located conveniently in Gizri Village Defence Housing Authority, Karachi, our clinic is equipped to handle essential dental health needs with professional attention and care.' }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm font-medium text-zinc-800">Professional and attentive patient care environment.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm font-medium text-zinc-800">Convenient location with accessible operating hours.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm font-medium text-zinc-800">Highly rated by local patients for consistent service quality.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-zinc-50 p-8 rounded-3xl border border-zinc-200 space-y-6">
              <h3 class="text-xl font-bold text-zinc-900">Quick Practice Overview</h3>
              <div class="divide-y divide-zinc-200">
                <div class="py-3 flex justify-between text-sm">
                  <span class="font-medium text-zinc-500">Primary Category</span>
                  <span class="font-semibold text-zinc-900">{{ b?.category || 'Dental Clinic' }}</span>
                </div>
                <div class="py-3 flex justify-between text-sm">
                  <span class="font-medium text-zinc-500">Area</span>
                  <span class="font-semibold text-zinc-900">{{ b?.complete_address?.borough || 'Defence Housing Authority' }}</span>
                </div>
                <div class="py-3 flex justify-between text-sm">
                  <span class="font-medium text-zinc-500">City</span>
                  <span class="font-semibold text-zinc-900">{{ b?.complete_address?.city || 'Karachi' }}</span>
                </div>
                <div class="py-3 flex justify-between text-sm">
                  <span class="font-medium text-zinc-500">Contact Number</span>
                  <span class="font-semibold text-zinc-900">{{ b?.phone || 'Available' }}</span>
                </div>
              </div>
              <div class="pt-2">
                <UButton as="a" href="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl shadow-xs transition-all">
                  Get in Touch
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Our Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Professional dental healthcare offerings
            </h2>
            <p class="text-zinc-600 text-base">
              Providing focused and reliable treatments for your dental health needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Routine check-ups, cleanings, and preventative care to maintain long-term oral hygiene and dental health.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Treatments designed to restore dental functionality, protect compromised teeth, and enhance your smile.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Patient Consultations</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Expert advice and personalized consultation sessions to assess your dental health and plan appropriate treatments.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Why Choose Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Trusted care backed by patient satisfaction
            </h2>
            <p class="text-zinc-600 text-base">
              Here is what makes Tooba Dental Clinic a reliable choice for your dental needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Verified 5-Star Rating</h3>
              <p class="text-zinc-600 text-sm">
                Consistently rated 5 out of 5 stars by patients who appreciate our dedicated service quality.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Accessible Timings</h3>
              <p class="text-zinc-600 text-sm">
                Open six days a week from morning until late evening to accommodate your busy schedule.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-lg font-bold text-zinc-900">Convenient Location</h3>
              <p class="text-zinc-600 text-sm">
                Situated in Gizri Village, Defence Housing Authority, Karachi with straightforward access.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Ready to prioritize your dental health?</h2>
          <p class="text-zinc-600 max-w-xl mx-auto text-base">
            Contact Tooba Dental Clinic today to speak with our staff or book your visit.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <UButton as="a" href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-3.5 rounded-xl shadow-md transition-all">
              Contact Us Today
            </UButton>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 font-semibold text-zinc-900 px-6 py-3 rounded-xl border border-zinc-300 bg-white hover:bg-zinc-50 transition-all">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
              <span>{{ b.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Patient Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected reviews from our patients
            </h2>
            <p class="text-zinc-600 text-base">
              Read feedback shared by individuals who have visited our clinic.
            </p>
          </div>

          <div v-if="cleanedReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(review, index) in cleanedReviews" :key="review.review_id || index" class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'" 
                      size="md" 
                    />
                    <div v-else class="size-10 rounded-full bg-zinc-200 text-zinc-700 flex items-center justify-center font-bold text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h4 class="font-semibold text-zinc-900 text-sm">{{ review.Name || 'Verified Patient' }}</h4>
                      <p v-if="review.published_at" class="text-xs text-zinc-500">{{ new Date(review.published_at).toLocaleDateString() }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <template v-for="i in (review.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    </template>
                  </div>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.text_translated || review.Description || 'Rated 5 stars for excellent service.' }}"
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-200 flex items-center justify-between text-xs text-zinc-500">
                <span>Source: Google Reviews</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) hover:underline">
                  View original
                </a>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 bg-zinc-50 rounded-2xl border border-zinc-200 max-w-xl mx-auto">
            <p class="text-zinc-600 font-medium">Tooba Dental Clinic maintains a 5.0 rating across verified patient reviews.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Operating Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening hours
            </h2>
            <p class="text-zinc-600 text-base">
              Plan your visit according to our weekly schedule.
            </p>
          </div>

          <div v-if="b?.open_hours" class="bg-white rounded-2xl border border-zinc-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="(times, day) in b.open_hours" 
                :key="day" 
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': todayDayName === day }"
              >
                <span class="font-medium text-zinc-800 flex items-center gap-2">
                  <span>{{ day }}</span>
                  <UBadge v-if="todayDayName === day" size="xs" color="info" variant="subtle">Today</UBadge>
                </span>
                <span class="text-zinc-600 font-medium">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-white rounded-2xl border border-zinc-200">
            <p class="text-zinc-600">Please contact us directly for current opening hours.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Find Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Location & Directions
            </h2>
            <p class="text-zinc-600 text-base">
              Visit our clinic located in Karachi, Pakistan.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-3xl border border-zinc-200">
              <div class="space-y-2">
                <h3 class="text-xl font-bold text-zinc-900">Clinic Address</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">{{ addressString || 'Karachi, Pakistan' }}</p>
              </div>

              <div v-if="b?.plus_code" class="space-y-1">
                <p class="text-xs font-medium text-zinc-500 uppercase tracking-wider">Plus Code</p>
                <p class="text-sm font-semibold text-zinc-900">{{ b.plus_code }}</p>
              </div>

              <div class="space-y-3 pt-4 border-t border-zinc-200">
                <UButton 
                  v-if="directionsUrl" 
                  as="a" 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  block 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl shadow-xs transition-all flex items-center justify-center gap-2"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </UButton>
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="block text-center text-sm font-semibold text-(--brand-ink) hover:underline pt-2"
                >
                  View on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[420px] rounded-3xl overflow-hidden border border-zinc-200 shadow-sm bg-zinc-100">
              <iframe 
                v-if="mapEmbedUrl" 
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Tooba Dental Clinic location map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-zinc-400">
                <p>Map unavailable</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>FAQ</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently asked questions
            </h2>
            <p class="text-zinc-600 text-base">
              Find answers to common questions about our clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqList" :key="idx" class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs open:ring-1 open:ring-(--brand)">
              <summary class="flex justify-between items-center cursor-pointer font-semibold text-zinc-900 list-none">
                <span>{{ faq.question }}</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              <span>Get in Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Contact Tooba Dental Clinic
            </h2>
            <p class="text-zinc-600 text-base">
              Reach out to us directly or send a message using our form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8 bg-zinc-50 p-8 rounded-3xl border border-zinc-200">
              <h3 class="text-xl font-bold text-zinc-900">Contact Information</h3>
              
              <div class="space-y-6">
                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-zinc-500">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-base font-semibold text-zinc-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="addressString" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-zinc-500">Address</p>
                    <p class="text-base font-semibold text-zinc-900">{{ addressString }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-zinc-500">Working Days</p>
                    <p class="text-base font-semibold text-zinc-900">Monday – Saturday</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 rounded-3xl border border-zinc-200 shadow-sm">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div class="hidden">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="Enter your name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="Enter your email"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number <span class="text-zinc-400 font-normal">(Optional)</span></label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="Enter your phone number"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm">
                  {{ formErrorMessage }}
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-green-50 text-green-700 text-sm space-y-1">
                  <p class="font-semibold">Your email app should have opened with your message.</p>
                  <p class="text-xs">If it did not, contact us directly at <span class="font-semibold">{{ b?.phone || 'our phone number' }}</span>.</p>
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit" 
                    class="w-full h-12 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-md transition-all flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                    :disabled="formStatus === 'sending'"
                  >
                    <span>Send Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-zinc-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 font-bold text-xl text-white">
              <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-4" />
              </span>
              <span>{{ b?.title || 'Tooba Dental Clinic' }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm">
              Providing professional dental healthcare services in {{ b?.complete_address?.borough || 'Karachi' }}. Committed to patient health and quality care.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="font-semibold text-white text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="font-semibold text-white text-sm">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li v-if="addressString" class="text-zinc-400">{{ addressString }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ b?.title || 'Tooba Dental Clinic' }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-zinc-300 transition-colors">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 h-11 bg-zinc-100 hover:bg-zinc-200 text-zinc-900 font-semibold rounded-xl flex items-center justify-center gap-2 text-sm transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
        <span>Call Us</span>
      </a>
      <a 
        v-if="directionsUrl" 
        :href="directionsUrl" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 h-11 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl flex items-center justify-center gap-2 text-sm transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-navigation" class="size-4" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
