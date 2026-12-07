
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: 'Chines Dental Clinic & Lab',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'SA 918, Sector 7a Sector 8 A Korangi Industrial Area, Karachi, Pakistan',
  complete_address: {
    street: 'SA 918',
    borough: 'Sector 7a Sector 8 A Korangi Industrial Area',
    city: 'Karachi',
    postal_code: '',
    state: '',
    country: 'PK'
  },
  latitude: 24.8465484,
  longitude: 67.1339631,
  phone: '+92 346 0916205',
  web_site: '',
  emails: [],
  review_count: 5,
  review_rating: 5,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfp_vo9ob68mEYfO4d-PBcjdpywjYJ3ihagxUNmqbwtFpfx5vyfz4IiHqvHra9vQupXs1yD_9Dy012r-zJFMQPl044NdC6Z5IihnDt1o3JOWVIt8Q0QWEXZxU0BAv60nUyPAi0L3A=w426-h240-k-no',
  open_hours: {
    Monday: ['9 AM–8 PM'],
    Tuesday: ['9 AM–8 PM'],
    Wednesday: ['9 AM–8 PM'],
    Thursday: ['9 AM–8 PM'],
    Friday: ['9 AM–8 PM'],
    Saturday: ['9 AM–8 PM'],
    Sunday: ['9 AM–8 PM']
  },
  user_reviews: [
    {
      Name: 'Rashhedrahar Rasheedrahar',
      Rating: 5,
      Description: 'Best dental services in our area',
      published_at: '2018-12-15T13:22:51.051301Z'
    },
    {
      Name: 'ashfaq ahmad',
      Rating: 5,
      Description: 'Perfect clinic about Dental, surgery',
      published_at: '2018-11-22T12:27:00.497747Z'
    },
    {
      Name: 'Nasir Khan',
      Rating: 5,
      Description: 'Nice',
      published_at: '2018-11-23T12:03:50.408175Z'
    }
  ]
})

const businessTitle = computed(() => b.value?.title || 'Chines Dental Clinic & Lab')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessAddress = computed(() => b.value?.address || 'Korangi Industrial Area, Karachi')
const businessPhone = computed(() => b.value?.phone || '+92 346 0916205')
const businessRating = computed(() => b.value?.review_rating || 5)
const businessReviewCount = computed(() => b.value?.review_count || 5)
const businessThumbnail = computed(() => b.value?.thumbnail || '')

const cityStr = computed(() => b.value?.complete_address?.city || 'Karachi')
const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${cityStr.value}`)
const seoDescription = computed(() => `Professional dental care, surgical treatments, and laboratory services at ${businessTitle.value} in ${cityStr.value}. Rated ${businessRating.value} out of 5 stars by local patients.`)

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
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
  defineLocalBusiness({
    name: businessTitle.value,
    image: businessThumbnail.value,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8465484,
      longitude: b.value?.longitude || 67.1339631
    },
    priceRange: '$$'
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const d = new Date()
    activeDay.value = days[d.getDay()] || ''
  } catch {
    activeDay.value = ''
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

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

  const recipient = (Array.isArray(b.value?.emails) && b.value.emails[0]) || 'info@chinesdental.local'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}

const cleanedReviews = computed(() => {
  const revs = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return revs
    .filter(r => r && typeof r.Description === 'string' && r.Description.trim().length > 0)
    .slice(0, 6)
})

const mapSrc = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = encodeURIComponent(businessAddress.value)
  return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`
})

const telUrl = computed(() => {
  const phone = businessPhone.value
  return phone ? `tel:${phone.replace(/[^\+\d]/g, '')}` : '#'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ businessTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-neutral-900 text-base sm:text-lg block tracking-tight leading-snug">{{ businessTitle }}</span>
            <span class="text-xs text-neutral-500 font-medium block">{{ businessCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="telUrl" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl border border-neutral-200 text-sm font-semibold text-neutral-700 hover:bg-neutral-50 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 mr-2 text-neutral-500" />
            Call Clinic
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) shadow-xs transition-all">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-200 shadow-xl py-6 px-6 space-y-4">
        <nav class="flex flex-col space-y-3 text-base font-medium text-neutral-700">
          <a href="#about" class="hover:text-(--brand-ink) py-1" @click="mobileMenuOpen = false">About</a>
          <a href="#services" class="hover:text-(--brand-ink) py-1" @click="mobileMenuOpen = false">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) py-1" @click="mobileMenuOpen = false">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) py-1" @click="mobileMenuOpen = false">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) py-1" @click="mobileMenuOpen = false">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) py-1" @click="mobileMenuOpen = false">FAQ</a>
          <a href="#contact" class="hover:text-(--brand-ink) py-1" @click="mobileMenuOpen = false">Contact & Booking</a>
        </nav>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a :href="telUrl" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl border border-neutral-200 text-sm font-semibold text-neutral-800 bg-neutral-50">
            <UIcon name="i-lucide-phone" class="size-4 mr-2 text-neutral-500" />
            {{ businessPhone }}
          </a>
          <a href="#contact" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl bg-(--brand) text-white text-sm font-semibold shadow-xs" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-neutral-50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-4" />
                Top-Rated {{ businessCategory }}
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 text-balance leading-[1.1]">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty font-normal leading-relaxed">
                Professional dental care and surgery services located in the heart of {{ cityStr }}. Committed to your oral health with expert clinical experience.
              </p>

              <!-- Rating Badge -->
              <div v-if="businessRating" class="flex items-center justify-center lg:justify-start gap-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </template>
                </div>
                <span class="text-sm font-semibold text-neutral-800">
                  {{ businessRating }}.0 <span class="text-neutral-500 font-normal">({{ businessReviewCount }} verified patient reviews)</span>
                </span>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-md hover:bg-(--brand-dark) transition-all text-base">
                  Book an Appointment
                  <UIcon name="i-lucide-arrow-right" class="size-5 ml-2" />
                </a>
                <a :href="telUrl" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl border border-neutral-300 text-neutral-700 font-semibold hover:bg-neutral-50 transition-all text-base">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-neutral-500" />
                  Call Clinic
                </a>
              </div>

              <!-- Quick Meta info -->
              <div class="pt-6 border-t border-neutral-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-left max-w-xl mx-auto lg:mx-0">
                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-lg bg-neutral-100 flex items-center justify-center text-neutral-600 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Location</span>
                    <span class="text-xs font-semibold text-neutral-800 line-clamp-1">{{ businessAddress }}</span>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-lg bg-neutral-100 flex items-center justify-center text-neutral-600 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Open Hours</span>
                    <span class="text-xs font-semibold text-neutral-800">9 AM – 8 PM Daily</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-r from-cyan-500/10 to-blue-500/10 rounded-3xl blur-xl -z-10"></div>
                <div class="rounded-3xl overflow-hidden shadow-2xl border border-neutral-200 bg-neutral-100 aspect-4/3 relative">
                  <img
                    v-if="businessThumbnail"
                    :src="businessThumbnail"
                    :alt="businessTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  >
                  <div v-else class="absolute inset-0 flex flex-col items-center justify-center text-neutral-400 p-6 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-2 text-(--brand-ink)" />
                    <span class="text-sm font-medium">Professional Dental Care & Laboratory</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-extrabold text-cyan-400">5.0 ★</div>
              <div class="text-sm text-neutral-400 font-medium">Patient Rating</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-extrabold text-white">100%</div>
              <div class="text-sm text-neutral-400 font-medium">Dedication to Care</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-extrabold text-cyan-400">7 Days</div>
              <div class="text-sm text-neutral-400 font-medium">Open Weekly</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-extrabold text-white">Expert</div>
              <div class="text-sm text-neutral-400 font-medium">Dental Surgery & Lab</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-neutral-100 text-neutral-800 text-xs font-semibold tracking-wide uppercase">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
                Committed to healthy, confident smiles in Karachi
              </h2>
              <p class="text-base sm:text-lg text-neutral-600 leading-relaxed font-normal">
                Located conveniently in the Korangi Industrial Area, <span class="font-semibold text-neutral-900">{{ businessTitle }}</span> provides comprehensive dental care and laboratory services. Patients regularly highlight our professional approach, gentle surgery procedures, and welcoming atmosphere.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-center gap-3 text-neutral-700 font-medium">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Full-service dental treatments and clinical surgery</span>
                </div>
                <div class="flex items-center gap-3 text-neutral-700 font-medium">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>Convenient daily hours from 9 AM to 8 PM</span>
                </div>
                <div class="flex items-center gap-3 text-neutral-700 font-medium">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span>On-site laboratory support for efficient treatments</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-3xl p-8 border border-neutral-200 space-y-6 shadow-sm">
                <h3 class="text-xl font-bold text-neutral-900">Clinic Overview</h3>
                <div class="space-y-4 divide-y divide-neutral-200/80">
                  <div class="flex justify-between pt-3">
                    <span class="text-neutral-500 font-medium">Primary Category</span>
                    <span class="font-semibold text-neutral-900">{{ businessCategory }}</span>
                  </div>
                  <div class="flex justify-between pt-3">
                    <span class="text-neutral-500 font-medium">Service Area</span>
                    <span class="font-semibold text-neutral-900 text-right">{{ cityStr }}</span>
                  </div>
                  <div class="flex justify-between pt-3">
                    <span class="text-neutral-500 font-medium">Phone Support</span>
                    <a :href="telUrl" class="font-semibold text-(--brand-ink) hover:underline">{{ businessPhone }}</a>
                  </div>
                  <div class="flex justify-between pt-3">
                    <span class="text-neutral-500 font-medium">Patient Satisfaction</span>
                    <span class="font-semibold text-amber-600">5 / 5 Stars</span>
                  </div>
                </div>
                <div class="pt-2">
                  <a href="#contact" class="w-full inline-flex items-center justify-center px-5 py-3 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors shadow-xs">
                    Get in Touch with Us
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-32 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Professional Dental Services & Surgery
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              We offer comprehensive dental health solutions tailored to individual patient needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Dental Care</h3>
              <p class="text-neutral-600 leading-relaxed">
                Routine check-ups, cleaning, preventive advice, and everyday oral hygiene maintenance for the entire family.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Surgery</h3>
              <p class="text-neutral-600 leading-relaxed">
                Expert surgical procedures performed with care and precision, ensuring patient comfort and safety throughout.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-cpu" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">On-Site Laboratory</h3>
              <p class="text-neutral-600 leading-relaxed">
                Integrated lab facilities allowing precise diagnostics and prompt turnaround times for restorative dental work.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Why Patients Trust Us</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Dedicated to Quality Care & Patient Comfort
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
              <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Highly Rated by Locals</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Consistently reviewed with 5 stars by local patients who highlight our professional service.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
              <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Convenient Daily Hours</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Open every day from Monday through Sunday, 9 AM to 8 PM, fitting easily into your routine.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100 space-y-3">
              <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Accessible Location</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Centrally situated in Sector 7a / Sector 8 A Korangi Industrial Area, Karachi.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Banner -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Ready for a healthier smile?</h2>
          <p class="text-cyan-100 text-lg max-w-2xl mx-auto">
            Contact our clinic today to book your consultation or learn more about our dental procedures.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="px-6 py-3.5 rounded-xl bg-white text-(--brand-ink) font-semibold shadow-md hover:bg-neutral-100 transition-colors">
              Book Appointment Now
            </a>
            <a :href="telUrl" class="px-6 py-3.5 rounded-xl border border-white/40 text-white font-semibold hover:bg-white/10 transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-32 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Patient Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
                Selected Reviews
              </h2>
              <p class="text-neutral-600 text-base">
                Read what local patients say about their experience at {{ businessTitle }}.
              </p>
            </div>
            <div class="flex items-center gap-3 bg-white p-4 rounded-2xl border border-neutral-200 shadow-xs shrink-0">
              <div class="text-3xl font-extrabold text-neutral-900">5.0</div>
              <div>
                <div class="flex text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  </template>
                </div>
                <span class="text-xs text-neutral-500 font-medium">Based on {{ businessReviewCount }} Google reviews</span>
              </div>
            </div>
          </div>

          <div v-if="cleanedReviews.length > 0" class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in cleanedReviews" :key="idx" class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <template v-for="i in (rev.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    </template>
                  </div>
                  <span class="text-xs text-neutral-400 font-medium">{{ rev.published_at ? new Date(rev.published_at).toLocaleDateString() : 'Verified Patient' }}</span>
                </div>
                <p class="text-neutral-700 text-base italic leading-relaxed">
                  "{{ rev.Description }}"
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center gap-3">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm shrink-0">
                  {{ rev.Name ? rev.Name.charAt(0) : 'P' }}
                </div>
                <div>
                  <span class="font-semibold text-neutral-900 text-sm block">{{ rev.Name || 'Local Patient' }}</span>
                  <span class="text-xs text-neutral-500 block">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-neutral-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-32 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-base">
              We are open every day of the week to serve your dental care needs.
            </p>
          </div>

          <div class="bg-neutral-50 rounded-3xl border border-neutral-200 p-6 sm:p-8 shadow-xs">
            <div class="space-y-4 divide-y divide-neutral-200/80">
              <div
                v-for="(hours, day) in (b?.open_hours || {
                  Monday: ['9 AM–8 PM'],
                  Tuesday: ['9 AM–8 PM'],
                  Wednesday: ['9 AM–8 PM'],
                  Thursday: ['9 AM–8 PM'],
                  Friday: ['9 AM–8 PM'],
                  Saturday: ['9 AM–8 PM'],
                  Sunday: ['9 AM–8 PM']
                })"
                :key="day"
                class="flex items-center justify-between pt-4 first:pt-0"
                :class="{ 'font-bold text-(--brand-ink)': day === activeDay }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="day === activeDay" class="text-xs bg-(--brand-soft) text-(--brand-ink) px-2 py-0.5 rounded-full font-semibold">Today</span>
                </div>
                <span class="text-neutral-700">{{ Array.isArray(hours) ? hours.join(', ') : hours }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-32 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
                Clinic Location & Directions
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Visit our clinic conveniently situated in the industrial area of Karachi. We look forward to welcoming you.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs border border-neutral-200 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Complete Address</span>
                    <span class="text-neutral-800 font-semibold text-base">{{ businessAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs border border-neutral-200 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Phone Number</span>
                    <a :href="telUrl" class="text-(--brand-ink) font-semibold text-base hover:underline">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="mapDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-xs hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-lg border border-neutral-200 bg-white aspect-16/10 relative">
                <iframe
                  :src="mapSrc"
                  class="w-full h-full border-0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-32 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Find quick answers regarding our operating hours, location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-neutral-900 text-lg">
                What are your opening hours?
                <span class="transition-transform group-open:rotate-180 text-neutral-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 leading-relaxed">
                We are open every day of the week, Monday through Sunday, from 9:00 AM to 8:00 PM.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-neutral-900 text-lg">
                Where is the clinic located?
                <span class="transition-transform group-open:rotate-180 text-neutral-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 leading-relaxed">
                Our clinic is located at {{ businessAddress }}.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-neutral-900 text-lg">
                How can I book an appointment?
                <span class="transition-transform group-open:rotate-180 text-neutral-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 leading-relaxed">
                You can easily contact us by phone at {{ businessPhone }} or fill out the enquiry form on our website to prepare a message directly to our clinic email.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-neutral-900 text-lg">
                What dental services do you offer?
                <span class="transition-transform group-open:rotate-180 text-neutral-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 leading-relaxed">
                We provide general dental care, dental surgery procedures, and comprehensive on-site laboratory services.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Booking Section -->
      <section id="contact" class="py-20 lg:py-32 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
                Contact & Appointment Booking
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Have questions or need to schedule a dental visit? Reach out to our team directly through phone or send us an enquiry.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs border border-neutral-200 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Phone</span>
                    <a :href="telUrl" class="text-neutral-800 font-semibold text-base hover:text-(--brand-ink)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs border border-neutral-200 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Address</span>
                    <span class="text-neutral-800 font-semibold text-base">{{ businessAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white shadow-xs border border-neutral-200 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-medium block">Hours</span>
                    <span class="text-neutral-800 font-semibold text-base">Monday – Sunday: 9 AM – 8 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-sm">
                <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
                <p class="text-neutral-600 text-sm mb-6">
                  Fill out the form below to prepare your message in your email application.
                </p>

                <form class="space-y-5" @submit.prevent="handleContactSubmit">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input id="website-hp" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div class="space-y-1.5">
                      <label for="contact-name" class="block text-sm font-semibold text-neutral-700">Full Name <span class="text-red-500">*</span></label>
                      <input
                        id="contact-name"
                        v-model="contactForm.name"
                        type="text"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Your name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-neutral-900 text-sm"
                      >
                    </div>

                    <div class="space-y-1.5">
                      <label for="contact-email" class="block text-sm font-semibold text-neutral-700">Email Address <span class="text-red-500">*</span></label>
                      <input
                        id="contact-email"
                        v-model="contactForm.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-neutral-900 text-sm"
                      >
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-phone" class="block text-sm font-semibold text-neutral-700">Phone Number (Optional)</label>
                    <input
                      id="contact-phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-neutral-900 text-sm"
                    >
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-message" class="block text-sm font-semibold text-neutral-700">Message / Appointment Request <span class="text-red-500">*</span></label>
                    <textarea
                      id="contact-message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-neutral-900 text-sm resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-3.5 rounded-xl bg-red-50 text-red-700 text-sm font-medium">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-3.5 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium">
                    Your email app should have opened with your message. If it did not, please call us directly at {{ businessPhone }}.
                  </div>

                  <div>
                    <button
                      type="submit"
                      class="w-full inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-md hover:bg-(--brand-dark) transition-colors text-base"
                    >
                      Send Message via Email App
                      <UIcon name="i-lucide-send" class="size-4 ml-2" />
                    </button>
                    <p class="text-xs text-neutral-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white pt-16 pb-24 md:pb-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-neutral-800">
          <div class="space-y-4 md:col-span-2">
            <span class="font-bold text-xl tracking-tight block">{{ businessTitle }}</span>
            <p class="text-neutral-400 text-sm max-w-sm leading-relaxed">
              Professional dental clinic and laboratory providing expert clinical care and surgical treatments in {{ cityStr }}.
            </p>
          </div>

          <div class="space-y-3">
            <span class="font-semibold text-sm uppercase tracking-wider text-neutral-300 block">Quick Links</span>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <span class="font-semibold text-sm uppercase tracking-wider text-neutral-300 block">Contact Info</span>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a :href="telUrl" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li class="leading-relaxed">{{ businessAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-neutral-400 transition-colors">Privacy Policy</a>
            <a href="#about" class="hover:text-neutral-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 z-50 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="telUrl"
          class="inline-flex items-center justify-center px-4 py-3 rounded-xl border border-neutral-300 text-neutral-800 text-sm font-semibold bg-white shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand-ink)" />
          Call Now
        </a>
        <a
          href="#contact"
          class="inline-flex items-center justify-center px-4 py-3 rounded-xl bg-(--brand) text-white text-sm font-semibold shadow-xs"
        >
          <UIcon name="i-lucide-calendar" class="size-4 mr-2" />
          Book Visit
        </a>
      </div>
    </div>
  </div>
</template>
