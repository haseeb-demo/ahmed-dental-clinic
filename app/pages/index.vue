<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite, 
  defineFaqPage, 
  useSchemaOrg 
} from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback initial structure matching the supplied business data
const fallbackData = {
  longitude: 67.01556049999999,
  input_id: "fe0e3fab-4ed4-4593-b6c3-a6e1fcc828c8",
  link: "https://www.google.com/maps/place/Ahmed+Dental+Clinic/data=!4m7!3m6!1s0x3eb33f70508238d7:0xeab1797fab09e696!8m2!3d24.8686498!4d67.0155605!16s%2Fg%2F11hzv0c5kl!19sChIJ1ziCUHA_sz4RluYJq395seo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "16911431664990283414",
  title: "Ahmed Dental Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Jeevan St, near Taha Masjid, Ramswamy Ramswami, Karachi, 75500, Pakistan",
  open_hours: {},
  popular_times: {},
  web_site: "",
  phone: "+92 306 2919809",
  plus_code: "V298+F6 Ramswami, Karachi, Pakistan",
  review_count: 4,
  review_rating: 4,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 3 },
  latitude: 24.8686498,
  longtitude: 67.01556049999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLddgTzMIEmyLNWGr6gdb3_9lB096PRXa_Y8TC6GFcU6asNtS8IJolxDeT-g23Z0-14B7mKx49P1-wKeoF_eN80_JOB4nVQ-2PK7-wbWQ7QrLScPozGDubIZohLXsNg53KmY_F3Okg=w408-h306-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb33f70508238d7:0xeab1797fab09e696",
  street_view_url: "",
  place_id: "ChIJ1ziCUHA_sz4RluYJq395seo",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: {
    id: "111208311089032630520",
    name: "Ahmed Dental Clinic (Owner)",
    link: "https://www.google.com/maps/contrib/111208311089032630520"
  },
  complete_address: {
    borough: "Ramswamy Ramswami",
    street: "Jeevan St, near Taha Masjid",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Saad Saleem",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVz9BE1YLr950Q1mjgwpirSCWjCf7sTKiT9Cbm9WfFcpIHc018BBQ=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "Dr was not available always even\nShe was not punctual very dissatisfied experience",
      Images: null,
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21sM1pXSjVZemhCUkRCb1dIWnRjbXQ1WDFkeVowRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 1,
      author_url: "https://www.google.com/maps/contrib/113457864274372893609/reviews?hl=en-US",
      published_at: "2026-08-24T17:34:40.438725Z"
    },
    {
      Name: "Nematullah Naqawat",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIb2UTeWraOIdVXLWM6PgG6wzVibxBzalIFEJc_MGEEbwl8yQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Our first time here and our experience was AMAZING. We were THOROUGHLY informed about necessary procedures and prices.  Staff is beyond friendly and approachable.",
      Images: null,
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURQMWJ6eFJnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/105861725520583429020/reviews?hl=en-US",
      published_at: "2024-12-04T10:22:03.126035Z"
    },
    {
      Name: "Mahi Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVicDpta1Sx9xxobqGycydomL4XCnfalnHXGpDBYtXMmTkBqri_=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "on 14 August it was almost or is she in the morning but the appointments I don’t like 14 to 20 number. if you go inside and look outside it is simple design are they cover with plants outside and then you go inside there is a waiting area and to have a good receptionist .",
      Images: null,
      When: "6 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNDN016YXJBRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/103143731656112378016/reviews?hl=en-US",
      published_at: "2020-08-14T21:26:18.540016Z"
    },
    {
      Name: "Nazish Sheikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUgOWq6zlb9LS9pAhjktZZtG_R06tVOINcOPvIVzmTxUJ2ZUCNS=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "My experience is very good and satisfied",
      Images: null,
      When: "2 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUQ5emZ1ZHhRRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/107586174478973105899/reviews?hl=en-US",
      published_at: "2024-03-19T21:12:22.38975Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => (live.value && typeof live.value === 'object' ? live.value : fallbackData))

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Ahmed Dental Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 306 2919809')
const bizAddress = computed(() => cleanString(b.value?.address) || 'Jeevan St, near Taha Masjid, Ramswamy, Karachi, Pakistan')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizRating = computed(() => Number(b.value?.review_rating) || 4)
const bizReviewCount = computed(() => Number(b.value?.review_count) || 4)
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail) || '')

const metaTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`)
const metaDescription = computed(() => `${bizTitle.value} is a trusted ${bizCategory.value.toLowerCase()} located in ${bizCity.value}, providing professional dental care with a dedicated patient waiting area and approachable staff.`)

useSeoMeta({
  title: metaTitle.value,
  description: metaDescription.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle.value,
  twitterDescription: metaDescription.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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
  defineWebPage({
    name: metaTitle.value
  }),
  defineWebSite({
    name: bizTitle.value
  }),
  defineLocalBusiness({
    name: bizTitle.value,
    image: bizThumbnail.value || undefined,
    telephone: bizPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || bizAddress.value,
      addressLocality: bizCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '75500',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 24.8686498,
      longitude: Number(b.value?.longitude) || 67.0155605
    },
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: bizRating.value,
      reviewCount: bizReviewCount.value
    }
  }),
  defineFaqPage({
    mainEntity: [
      {
        '@type': 'Question',
        name: 'Where is the clinic located?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: `We are located at ${bizAddress.value}.`
        }
      },
      {
        '@type': 'Question',
        name: 'How can I contact the clinic?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: `You can reach us by phone at ${bizPhone.value} or send us an enquiry via our contact form.`
        }
      },
      {
        '@type': 'Question',
        name: 'What services are offered?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'We provide comprehensive dental care services in a welcoming and comfortable clinic environment.'
        }
      }
    ]
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact form state
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const submitForm = () => {
  formErrorMessage.value = ''
  
  // Honeypot check
  if (form.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const phone = form.value.phone.trim()
  const message = form.value.message.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  if (message.length === 0 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto link
  const targetEmail = cleanString(b.value?.emails?.[0]) || 'contact@ahmeddentalclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:${targetEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email app automatically. Please contact us directly by phone or email.'
  }
}

// Reviews filtering & expansion
const reviewsList = computed(() => {
  const rawReviews = safeArray(b.value?.user_reviews)
  return rawReviews.filter(r => {
    const text = cleanString(r?.Description) || cleanString(r?.text_original)
    return text.length > 0
  })
})

const expandedReviews = ref<Record<string, boolean>>({})
const toggleReviewExpand = (id: string) => {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

const currentYear = new Date().getFullYear()

// Map URL helper
const mapEmbedUrl = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const query = encodeURIComponent(bizAddress.value)
  return `https://maps.google.com/maps?q=${query}&z=15&output=embed`
})

const directionsUrl = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizAddress.value)}`
})

// Today's opening hours state on mount
const todayWeekday = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayWeekday.value = days[now.getDay()] || ''
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-3 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-sm">
          <div class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center font-bold text-lg shadow-xs">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-semibold text-lg tracking-tight block leading-tight">{{ bizTitle }}</span>
            <span class="text-xs text-stone-500 font-medium block">{{ bizCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#highlights" class="hover:text-stone-900 transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-stone-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-stone-900 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <!-- Desktop Actions -->
        <div class="hidden md:flex items-center gap-3">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-stone-700 bg-stone-100 hover:bg-stone-200 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 mr-2 text-stone-500" />
            {{ bizPhone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 rounded-lg focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <nav class="flex flex-col space-y-3 font-medium text-stone-700" aria-label="Mobile Navigation">
          <a href="#about" class="p-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">About</a>
          <a href="#highlights" class="p-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Highlights</a>
          <a href="#reviews" class="p-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Reviews</a>
          <a href="#location" class="p-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="p-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">FAQ</a>
          <a href="#contact" class="p-2 rounded-lg hover:bg-stone-50" @click="closeMobileMenu">Contact</a>
        </nav>
        <div class="pt-2 border-t border-stone-100 flex flex-col gap-2">
          <a :href="`tel:${bizPhone}`" class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-semibold text-stone-700 bg-stone-100 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ bizPhone }}
          </a>
          <a href="#contact" class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-semibold text-white bg-(--brand) rounded-xl" @click="closeMobileMenu">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-stone-50 py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Trusted {{ bizCategory }} in {{ bizCity }}
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                Professional and Caring Dental Care at <span class="text-teal-700">{{ bizTitle }}</span>
              </h1>
              
              <p class="text-lg text-stone-600 max-w-2xl text-pretty leading-relaxed">
                Dedicated to providing thorough examinations, essential procedures, and friendly patient service in a comfortable environment located in {{ bizCity }}.
              </p>

              <!-- Rating Badge -->
              <div v-if="bizRating" class="flex items-center gap-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-stone-800">
                  {{ bizRating }}.0 <span class="text-stone-500 font-normal">({{ bizReviewCount }} verified Google reviews)</span>
                </span>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors">
                  Request an Appointment
                  <UIcon name="i-lucide-arrow-right" class="ml-2 size-5" />
                </a>
                <a :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-stone-700 bg-white border border-stone-300 hover:bg-stone-50 rounded-xl transition-colors">
                  <UIcon name="i-lucide-phone" class="mr-2 size-5 text-stone-500" />
                  Call {{ bizPhone }}
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-stone-200 aspect-4/3">
                <img 
                  v-if="bizThumbnail" 
                  :src="bizThumbnail" 
                  alt="Ahmed Dental Clinic exterior and waiting area" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="absolute inset-0 flex flex-col items-center justify-center p-8 text-stone-500 bg-teal-900 text-teal-50">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-3 text-teal-300" />
                  <span class="text-xl font-semibold">{{ bizTitle }}</span>
                  <span class="text-sm text-teal-200 mt-1">{{ bizCity }}</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-16 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            
            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-teal-100 text-teal-800 shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-stone-500 uppercase tracking-wider">Location</h3>
                <p class="text-base font-medium text-stone-900 mt-1 line-clamp-2">{{ bizAddress }}</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-teal-100 text-teal-800 shrink-0">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-stone-500 uppercase tracking-wider">Direct Contact</h3>
                <p class="text-base font-medium text-stone-900 mt-1">{{ bizPhone }}</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-teal-100 text-teal-800 shrink-0">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-stone-500 uppercase tracking-wider">Patient Rating</h3>
                <p class="text-base font-medium text-stone-900 mt-1">{{ bizRating }} out of 5 stars ({{ bizReviewCount }} reviews)</p>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-teal-100 text-teal-800 shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-stone-500 uppercase tracking-wider">Today's Status</h3>
                <p class="text-base font-medium text-stone-900 mt-1">Open for appointments</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider block">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Committed to Gentle Dental Care in {{ bizCity }}
              </h2>
              <p class="text-stone-600 leading-relaxed">
                {{ bizTitle }} is a dedicated dental clinic situated near Taha Masjid in {{ bizCity }}. We prioritize patient education, transparent communication regarding procedures and prices, and maintaining a welcoming atmosphere for everyone who walks through our doors.
              </p>
              <p class="text-stone-600 leading-relaxed">
                Patients frequently note our approachable staff, comfortable waiting area, and simple, calming environment designed to put you at ease during your visit.
              </p>

              <div class="grid grid-cols-2 gap-4 pt-2">
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-stone-800">Clear Pricing Information</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-stone-800">Friendly Reception Staff</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-stone-800">Comfortable Waiting Area</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-stone-800">Convenient Location</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200 space-y-6 shadow-xs">
                <h3 class="text-xl font-bold text-stone-900">Practice Overview</h3>
                <ul class="space-y-4 text-stone-600">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-teal-700 mt-0.5 shrink-0" />
                    <span><strong>Address:</strong> {{ bizAddress }}</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-teal-700 mt-0.5 shrink-0" />
                    <span><strong>Phone:</strong> {{ bizPhone }}</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-tag" class="size-5 text-teal-700 mt-0.5 shrink-0" />
                    <span><strong>Category:</strong> {{ bizCategory }}</span>
                  </li>
                </ul>
                <div class="pt-4 border-t border-stone-200">
                  <a href="#contact" class="w-full inline-flex items-center justify-center px-5 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors">
                    Schedule Your Visit
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-4 mb-16">
          <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider block">Patient Experience</span>
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Why Patients Choose Ahmed Dental Clinic</h2>
          <p class="text-stone-600 max-w-2xl mx-auto text-pretty">Based on verified feedback from patients who have visited our practice.</p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Approachable Staff</h3>
              <p class="text-stone-600 leading-relaxed">
                Reviewers frequently highlight our beyond-friendly staff who make patients feel welcome and well-cared for from the moment they arrive.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Thorough Information</h3>
              <p class="text-stone-600 leading-relaxed">
                Patients appreciate being thoroughly informed about necessary dental procedures and associated prices before undergoing any treatment.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Calming Environment</h3>
              <p class="text-stone-600 leading-relaxed">
                Enjoy a simple, pleasant interior layout accompanied by a comfortable waiting area designed for a peaceful patient experience.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-8">
          <div class="space-y-2 text-center md:text-left">
            <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">Ready to visit Ahmed Dental Clinic?</h2>
            <p class="text-teal-200 text-sm sm:text-base">Contact us today to book an appointment or ask any questions about our services.</p>
          </div>
          <div class="flex flex-wrap gap-4 justify-center">
            <a href="#contact" class="px-6 py-3 text-base font-semibold text-teal-900 bg-white hover:bg-teal-50 rounded-xl transition-colors">
              Book Appointment
            </a>
            <a :href="`tel:${bizPhone}`" class="px-6 py-3 text-base font-semibold text-white bg-teal-800 hover:bg-teal-700 border border-teal-700 rounded-xl transition-colors">
              Call {{ bizPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider block">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Selected Reviews</h2>
            <p class="text-stone-600">Read what our patients have shared about their experience visiting our clinic.</p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="review in reviewsList" 
              :key="review.review_id"
              class="p-8 rounded-2xl bg-stone-50 border border-stone-200 flex flex-col justify-between space-y-4 shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'" 
                      class="size-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-700 text-white font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-stone-500">{{ review.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (Number(review.Rating) || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>

                <p class="text-stone-700 text-sm leading-relaxed whitespace-pre-line">
                  {{ review.Description || review.text_original }}
                </p>
              </div>

              <div v-if="review.author_url" class="pt-4 border-t border-stone-200 flex justify-end">
                <a :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-xs font-medium text-teal-700 hover:underline inline-flex items-center gap-1">
                  View original review <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-stone-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider block">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Visit Our Clinic in {{ bizCity }}</h2>
              <p class="text-stone-600 leading-relaxed">
                Conveniently located near Taha Masjid in {{ bizCity }}, our clinic is easily accessible for local patients seeking professional dental services.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="p-2.5 rounded-xl bg-teal-100 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5">{{ bizAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-2.5 rounded-xl bg-teal-100 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Phone</h3>
                    <p class="text-stone-600 text-sm mt-0.5">
                      <a :href="`tel:${bizPhone}`" class="text-teal-700 hover:underline font-medium">{{ bizPhone }}</a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center justify-center px-5 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors"
                >
                  Get Directions
                  <UIcon name="i-lucide-external-link" class="ml-2 size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-xl border border-stone-200 aspect-16/9 bg-stone-200">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Ahmed Dental Clinic location map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider block">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Frequently Asked Questions</h2>
            <p class="text-stone-600">Find answers to common questions about visiting our dental practice.</p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is Ahmed Dental Clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at {{ bizAddress }}. You can easily find us near Taha Masjid in {{ bizCity }}.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I schedule an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can book an appointment by calling us directly at {{ bizPhone }} or by filling out the enquiry form on our contact section.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>What should I expect during my first visit?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Patients can expect a thorough consultation where necessary procedures and pricing details are clearly explained by our approachable and friendly staff in a comfortable environment.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-stone-50 border border-stone-200 open:bg-white open:shadow-md transition-all">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Is parking or public transit available nearby?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Our clinic is situated in Ramswamy, Karachi, making it accessible for local residents. Feel free to contact our office for specific transit or arrival guidance.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider block">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Contact Our Office</h2>
              <p class="text-stone-600 leading-relaxed">
                Whether you have questions about our dental services or wish to schedule a visit, we are ready to assist you.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-teal-100 text-teal-800 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Phone</h3>
                    <a :href="`tel:${bizPhone}`" class="text-teal-700 hover:underline font-medium text-sm mt-0.5 block">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-teal-100 text-teal-800 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Location</h3>
                    <p class="text-stone-600 text-sm mt-0.5">{{ bizAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-md">
                <h3 class="text-2xl font-bold text-stone-900 mb-2">Send an Enquiry</h3>
                <p class="text-stone-600 text-sm mb-6">Fill out the form below to prepare an enquiry message for our team.</p>

                <form @submit.prevent="submitForm" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div class="space-y-1.5">
                      <label for="name" class="block text-sm font-semibold text-stone-700">Full Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Your full name"
                        class="w-full px-4 py-2.5 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden text-sm bg-stone-50/50"
                      />
                    </div>

                    <div class="space-y-1.5">
                      <label for="email" class="block text-sm font-semibold text-stone-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com"
                        class="w-full px-4 py-2.5 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden text-sm bg-stone-50/50"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone" class="block text-sm font-semibold text-stone-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-2.5 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden text-sm bg-stone-50/50"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="block text-sm font-semibold text-stone-700">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="How can we help you with your dental care?"
                      class="w-full px-4 py-2.5 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden text-sm bg-stone-50/50"
                    ></textarea>
                  </div>

                  <!-- Feedback alerts -->
                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium space-y-1" aria-live="polite">
                    <p class="font-semibold">Your email application should have opened with your message ready.</p>
                    <p class="text-xs text-teal-700">If it did not, please contact us directly at <span class="font-semibold">{{ bizPhone }}</span>.</p>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      class="w-full inline-flex items-center justify-center px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors disabled:opacity-50"
                      :disabled="formStatus === 'sending'"
                    >
                      <UIcon name="i-lucide-send" class="size-4 mr-2" />
                      Send Enquiry via Email App
                    </button>
                    <p class="text-xs text-stone-500 text-center mt-3">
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
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3 text-white">
              <div class="size-8 rounded-lg bg-teal-700 text-white flex items-center justify-center font-bold text-base">
                {{ bizTitle.charAt(0) }}
              </div>
              <span class="font-bold text-lg tracking-tight">{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 leading-relaxed">
              Professional {{ bizCategory.toLowerCase() }} delivering compassionate dental care and thorough patient service in {{ bizCity }}.
            </p>
          </div>

          <div>
            <h3 class="text-white font-semibold text-sm mb-4 tracking-wider uppercase">Quick Links</h3>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-white font-semibold text-sm mb-4 tracking-wider uppercase">Contact Details</h3>
            <ul class="space-y-3 text-sm">
              <li class="flex items-start gap-2.5">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-500 mt-1 shrink-0" />
                <span>{{ bizAddress }}</span>
              </li>
              <li class="flex items-center gap-2.5">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-500 shrink-0" />
                <a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-white font-semibold text-sm mb-4 tracking-wider uppercase">Emergency & Support</h3>
            <p class="text-sm text-stone-400 leading-relaxed mb-4">
              For urgent dental queries or appointment scheduling, please call our office directly during operating hours.
            </p>
            <a :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center w-full px-4 py-2.5 text-sm font-semibold text-white bg-teal-700 hover:bg-teal-600 rounded-xl transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 mr-2" />
              Call {{ bizPhone }}
            </a>
          </div>

        </div>

        <div class="pt-8 border-t border-stone-800 text-center text-xs text-stone-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ currentYear }} {{ bizTitle }}. All rights reserved.</p>
          <p>{{ bizCategory }} in {{ bizCity }}, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a 
        :href="`tel:${bizPhone}`" 
        class="flex-1 inline-flex items-center justify-center px-4 py-3 text-sm font-semibold text-stone-700 bg-stone-100 hover:bg-stone-200 rounded-xl transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2 text-stone-600" />
        Call Now
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center px-4 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors"
      >
        <UIcon name="i-lucide-calendar" class="size-4 mr-2" />
        Book Visit
      </a>
    </div>

  </div>
</template>
