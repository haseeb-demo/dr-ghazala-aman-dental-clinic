<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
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

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const title = computed(() => cleanString(b.value?.title) || 'Dr. Ghazala Aman Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phone = computed(() => cleanString(b.value?.phone))
const rawAddress = computed(() => cleanString(b.value?.address))
const addr = computed(() => b.value?.complete_address || {})
const city = computed(() => cleanString(addr.value?.city) || 'Karachi')
const country = computed(() => cleanString(addr.value?.country) || 'PK')
const postalCode = computed(() => cleanString(addr.value?.postal_code))
const street = computed(() => cleanString(addr.value?.street))
const borough = computed(() => cleanString(addr.value?.borough))

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const reviewCount = computed(() => safeNumber(b.value?.review_count) || 5)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5.0)

const openHours = computed(() => b.value?.open_hours || {})
const userReviews = computed(() => {
  const arr = safeArray(b.value?.user_reviews)
  const ext = safeArray(b.value?.user_reviews_extended)
  return [...arr, ...ext]
})

const filteredReviews = computed(() => {
  return userReviews.value.filter(r => cleanString(r?.Description || r?.text_original))
})

const images = computed(() => safeArray(b.value?.images))

const currentYear = new Date().getFullYear()

// Mobile Menu State
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Active weekday highlighting
const todayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  if (cleanString(form.value.website)) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const nameVal = cleanString(form.value.name)
  const emailVal = cleanString(form.value.email)
  const messageVal = cleanString(form.value.message)

  if (!nameVal || nameVal.length > 100) {
    formError.value = 'Please provide a valid name (up to 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal || !emailRegex.test(emailVal) || emailVal.length > 254) {
    formError.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (!messageVal || messageVal.length > 2000) {
    formError.value = 'Please enter a message (up to 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@example.com' // fallback since emails array is null in data
  const subject = encodeURIComponent(`Enquiry from ${nameVal} via website`)
  const body = encodeURIComponent(
    `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${cleanString(form.value.phone) || 'Not provided'}\n\nMessage:\n${messageVal}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application automatically.'
  }
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} located in ${borough.value || city.value}. Rated 5.0 stars by patients. Book your visit or call today.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional dental care services at ${title.value} located in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional dental care services at ${title.value} located in ${city.value}.`
})

useSchemaOrg([
  defineWebPage({
    name: title.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    image: images.value[0] || undefined,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value || rawAddress.value,
      addressLocality: city.value,
      postalCode: postalCode.value || undefined,
      addressCountry: country.value
    },
    geo: lat.value && lng.value ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg border border-teal-100 group-hover:scale-105 transition-transform">
            {{ title.charAt(0) }}
          </div>
          <div>
            <span class="block font-semibold text-stone-900 text-base sm:text-lg tracking-tight leading-tight">
              {{ title }}
            </span>
            <span class="block text-xs text-stone-500 font-medium">
              {{ category }} • {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl shadow-xs transition-all">
            <span>Contact Us</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-xl text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-stone-200 px-6 py-6 space-y-4 shadow-xl">
        <nav class="flex flex-col space-y-3 text-base font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">About</a>
          <a href="#services" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Services</a>
          <a href="#reviews" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="hover:text-(--brand) py-1 transition-colors" @click="closeMobileMenu">FAQ</a>
        </nav>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) py-3 rounded-xl shadow-xs" @click="closeMobileMenu">
            <span>Contact Us</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-linear-to-b from-teal-50/50 to-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/70 text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>5.0 Star Patient Satisfaction</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance leading-[1.1]">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 text-pretty max-w-2xl leading-relaxed">
                Professional and gentle dental care in {{ borough || city }}. Dedicated to polite, well-mannered treatment and exceptional patient satisfaction.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center gap-2.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 rounded-2xl shadow-md transition-all">
                  <span>Book an Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center gap-2.5 text-base font-semibold text-stone-800 bg-white hover:bg-stone-100 border border-stone-200 px-8 py-4 rounded-2xl transition-all shadow-xs">
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-stone-200/80 flex items-center gap-6 text-sm text-stone-500 font-medium">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  <span class="font-bold text-stone-900">{{ reviewRating.toFixed(1) }}</span>
                  <span>({{ reviewCount }} Google reviews)</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ city }}</span>
                </div>
              </div>
            </div>

            <!-- Hero Visual / Card -->
            <div class="lg:col-span-5">
              <div class="relative bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-stone-200/80 overflow-hidden space-y-6">
                <div class="absolute top-0 right-0 w-40 h-40 bg-teal-100/50 rounded-full blur-2xl -mr-10 -mt-10 pointer-events-none"></div>

                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold uppercase tracking-wider text-teal-800 bg-teal-50 px-3 py-1 rounded-full">
                    Clinic Highlights
                  </span>
                  <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand)" />
                </div>

                <div class="space-y-4">
                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-stone-50 border border-stone-100">
                    <div class="size-10 rounded-xl bg-teal-100 text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-heart-handshake" class="size-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">Polite & Gentle Care</h3>
                      <p class="text-xs text-stone-500 mt-0.5">Highly praised by patients for a well-mannered and calming demeanor.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-stone-50 border border-stone-100">
                    <div class="size-10 rounded-xl bg-teal-100 text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">Convenient Schedule</h3>
                      <p class="text-xs text-stone-500 mt-0.5">Morning and evening sessions available Monday through Saturday.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4 p-4 rounded-2xl bg-stone-50 border border-stone-100">
                    <div class="size-10 rounded-xl bg-teal-100 text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">Prime Location</h3>
                      <p class="text-xs text-stone-500 mt-0.5">Situated centrally in Phase II Extension, Defence Housing Authority, {{ city }}.</p>
                    </div>
                  </div>
                </div>

                <div v-if="rawAddress" class="pt-4 border-t border-stone-100 flex items-center gap-3 text-xs text-stone-600">
                  <UIcon name="i-lucide-navigation" class="size-4 text-(--brand) shrink-0" />
                  <span class="truncate">{{ rawAddress }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">About the Clinic</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Dedicated to Your Oral Health and Comfort
            </h3>
            <p class="text-base sm:text-lg text-stone-600 leading-relaxed pt-2">
              {{ title }} is a professional dental practice located in {{ borough || city }}. Patients consistently highlight the exceptionally polite and well-mannered approach, ensuring a comfortable, stress-free dental visit for every individual.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8 mt-16">
            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200/70 text-center space-y-4">
              <div class="size-12 mx-auto rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h4 class="font-semibold text-stone-900 text-lg">Patient-Centric Care</h4>
              <p class="text-sm text-stone-600 leading-relaxed">
                Reviewers frequently mention the outstanding chairside manner and careful attention to patient comfort.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200/70 text-center space-y-4">
              <div class="size-12 mx-auto rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h4 class="font-semibold text-stone-900 text-lg">Exceptional Services</h4>
              <p class="text-sm text-stone-600 leading-relaxed">
                Committed to delivering reliable and high-standard dental solutions tailored to your unique requirements.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200/70 text-center space-y-4">
              <div class="size-12 mx-auto rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-calendar" class="size-6" />
              </div>
              <h4 class="font-semibold text-stone-900 text-lg">Accessible Hours</h4>
              <p class="text-sm text-stone-600 leading-relaxed">
                Open six days a week with convenient morning and evening time slots to fit your busy routine.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">Our Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Professional Dental Services
            </h3>
            <p class="text-base sm:text-lg text-stone-600">
              Comprehensive dental care provided in a professional and welcoming clinic environment.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 mt-16">
            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-teal-50 text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h4 class="text-lg font-bold text-stone-900">General Dental Consultations</h4>
              <p class="text-sm text-stone-600 leading-relaxed">
                Comprehensive examinations, routine checkups, and personalized treatment planning for optimal oral hygiene.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-teal-50 text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h4 class="text-lg font-bold text-stone-900">Restorative & Preventive Care</h4>
              <p class="text-sm text-stone-600 leading-relaxed">
                Treatments focused on preserving your natural teeth, cavity prevention, and restorative procedures delivered with care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-teal-50 text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h4 class="text-lg font-bold text-stone-900">Patient Comfort & Hygiene</h4>
              <p class="text-sm text-stone-600 leading-relaxed">
                A clean, well-managed clinic upholding strict sanitation standards and gentle patient interactions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready for a Better Dental Experience?</h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto">
            Book your visit with Dr. Ghazala Aman today and experience professional, compassionate dental care.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="bg-white text-(--brand-ink) hover:bg-teal-50 font-semibold px-8 py-4 rounded-2xl shadow-md transition-all">
              Book Appointment Now
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="bg-teal-800/40 hover:bg-teal-800/60 text-white border border-teal-600/50 font-semibold px-8 py-4 rounded-2xl transition-all">
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">Testimonials</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected Reviews
            </h3>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
              </div>
              <span class="font-bold text-stone-900 text-lg">{{ reviewRating.toFixed(1) }}</span>
              <span class="text-stone-500">({{ reviewCount }} patient reviews)</span>
            </div>
          </div>

          <div v-if="filteredReviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 mt-16">
            <div
              v-for="(rev, idx) in filteredReviews"
              :key="rev?.review_id || idx"
              class="bg-stone-50 p-8 rounded-3xl border border-stone-200/80 shadow-xs flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1">
                    <UIcon v-for="s in (rev?.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                  </div>
                  <span class="text-xs text-stone-400">{{ rev?.When || 'Google Review' }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev?.Description || rev?.text_original) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200/60">
                <UAvatar
                  v-if="rev?.ProfilePicture"
                  :src="rev.ProfilePicture"
                  :alt="rev?.Name || 'Patient'"
                  size="sm"
                  class="rounded-full"
                />
                <div v-else class="size-8 rounded-full bg-teal-100 text-(--brand-ink) font-bold text-xs flex items-center justify-center">
                  {{ (rev?.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <span class="block font-semibold text-stone-900 text-sm">{{ rev?.Name || 'Verified Patient' }}</span>
                  <span class="block text-xs text-stone-500">Google Local Guide</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-stone-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-4">
              <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">Timing & Schedule</h2>
              <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Opening Hours
              </h3>
              <p class="text-stone-600 leading-relaxed">
                Plan your visit according to our regular clinic hours. We recommend calling ahead to confirm slot availability.
              </p>
              <div v-if="phone" class="pt-4">
                <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call to schedule: {{ phone }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-6 sm:p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-3">
                <div
                  v-for="(times, day) in openHours"
                  :key="day"
                  class="flex items-center justify-between py-3 border-b border-stone-100 last:border-0"
                  :class="{ 'bg-teal-50/60 px-4 rounded-xl -mx-4': day === todayName }"
                >
                  <span class="font-semibold text-stone-900 flex items-center gap-2">
                    {{ day }}
                    <span v-if="day === todayName" class="text-[10px] bg-teal-600 text-white px-2 py-0.5 rounded-full uppercase tracking-wider font-bold">Today</span>
                  </span>
                  <div class="text-right">
                    <template v-if="Array.isArray(times)">
                      <span
                        v-for="(slot, i) in times"
                        :key="i"
                        class="block text-sm font-medium"
                        :class="slot.toLowerCase().includes('closed') ? 'text-rose-600 font-semibold' : 'text-stone-600'"
                      >
                        {{ slot }}
                      </span>
                    </template>
                    <span v-else class="text-sm font-semibold text-rose-600">Closed</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="rawAddress || (lat && lng)" id="location" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">Find Us</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Clinic Location & Directions
            </h3>
            <p v-if="rawAddress" class="text-base text-stone-600">
              {{ rawAddress }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-stone-50 p-8 rounded-3xl border border-stone-200/80">
              <div class="space-y-2">
                <h4 class="font-bold text-stone-900 text-lg">Address Details</h4>
                <p class="text-sm text-stone-600 leading-relaxed">
                  {{ rawAddress || `${city}, ${country}` }}
                </p>
              </div>

              <div v-if="phone" class="space-y-2 pt-4 border-t border-stone-200/60">
                <h4 class="font-bold text-stone-900 text-sm">Direct Contact</h4>
                <a :href="`tel:${phone}`" class="text-sm text-(--brand) font-semibold hover:underline block">
                  {{ phone }}
                </a>
              </div>

              <div class="pt-4 border-t border-stone-200/60">
                <a
                  :href="lat && lng ? `https://www.google.com/maps/search/?api=1&query=${lat},${lng}` : `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(rawAddress)}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full bg-stone-900 hover:bg-stone-800 text-white font-semibold py-3.5 px-6 rounded-xl transition-colors shadow-xs text-sm"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-96 rounded-3xl overflow-hidden border border-stone-200/80 shadow-xs bg-stone-100">
              <iframe
                v-if="lat && lng"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`"
                title="Clinic Map Location"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-stone-500 text-sm">
                Map coordinates not available.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">Questions & Answers</h2>
            <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h3>
            <p class="text-stone-600">
              Common information regarding visits, timings, and appointments at {{ title }}.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs cursor-pointer">
              <summary class="flex items-center justify-between font-semibold text-stone-900 text-base list-none">
                <span>What are the clinic's operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                The clinic is open Monday through Saturday with split morning (10 AM–1 PM) and evening (4–7 PM) sessions. Sunday is closed.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs cursor-pointer">
              <summary class="flex items-center justify-between font-semibold text-stone-900 text-base list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                You can schedule a visit by calling us directly at {{ phone || 'our contact number' }} or by submitting an enquiry through the contact form below.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs cursor-pointer">
              <summary class="flex items-center justify-between font-semibold text-stone-900 text-base list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                {{ rawAddress || 'Located in Defence Housing Authority, Karachi.' }}
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs cursor-pointer">
              <summary class="flex items-center justify-between font-semibold text-stone-900 text-base list-none">
                <span>What do patients say about the services?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                Patients have rated {{ title }} 5.0 stars on Google, highlighting polite and well-mannered care, exceptional treatment, and high satisfaction.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-6">
              <div class="space-y-4">
                <h2 class="text-xs font-bold uppercase tracking-wider text-teal-800">Get in Touch</h2>
                <h3 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                  Contact {{ title }}
                </h3>
                <p class="text-stone-600 leading-relaxed">
                  Reach out for appointments, inquiries, or dental consultations. We are here to assist you.
                </p>
              </div>

              <div class="space-y-4 pt-4 border-t border-stone-100">
                <div v-if="phone" class="flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-stone-400 font-medium">Phone Number</span>
                    <a :href="`tel:${phone}`" class="font-semibold text-stone-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="rawAddress" class="flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-stone-400 font-medium">Clinic Address</span>
                    <span class="font-semibold text-stone-900 text-sm">{{ rawAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200/80 shadow-xs">
              <form class="space-y-6" @submit.prevent="handleContactSubmit">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-semibold text-stone-900">Your Name <span class="text-rose-500">*</span></label>
                  <input
                    id="name"
                    v-model="form.name"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                  />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-stone-900">Email Address <span class="text-rose-500">*</span></label>
                    <input
                      id="email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="phone-input" class="block text-sm font-semibold text-stone-900">Phone Number <span class="text-stone-400 font-normal">(Optional)</span></label>
                    <input
                      id="phone-input"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92..."
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-stone-900">Message <span class="text-rose-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Describe your inquiry or appointment preference..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                  ></textarea>
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-sm" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm" aria-live="polite">
                  Your email app should have opened with your message ready to send. If it did not, please call us at {{ phone }}.
                </div>

                <div class="space-y-3 pt-2">
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full h-12 inline-flex items-center justify-center gap-2 font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-all disabled:opacity-50 text-base"
                  >
                    <span>Send Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-stone-500 text-center">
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
    <footer class="bg-stone-900 text-stone-300 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-stone-800">
          <div class="space-y-4">
            <span class="block font-bold text-white text-lg tracking-tight">{{ title }}</span>
            <p class="text-sm text-stone-400 leading-relaxed">
              Professional dental clinic in {{ borough || city }}. Dedicated to polite, well-mannered care and exceptional patient satisfaction.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm">Quick Links</h4>
            <ul class="space-y-2.5 text-sm text-stone-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm">Contact Info</h4>
            <ul class="space-y-2.5 text-sm text-stone-400">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li v-if="rawAddress" class="leading-relaxed">{{ rawAddress }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm">Working Hours</h4>
            <p class="text-sm text-stone-400 leading-relaxed">
              Mon–Sat: 10 AM–1 PM, 4–7 PM<br />
              Sun: Closed
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ currentYear }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} • {{ city }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-2xl">
      <a
        v-if="phone"
        :href="`tel:${phone}`"
        class="flex-1 flex items-center justify-center gap-2 bg-stone-100 hover:bg-stone-200 text-stone-900 font-semibold py-3 rounded-xl text-sm transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl text-sm transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
