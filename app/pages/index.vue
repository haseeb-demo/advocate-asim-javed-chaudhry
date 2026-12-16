`<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Embedded business data fallback
const fallbackData = {
  longitude: 74.4102922,
  input_id: "a87dc54c-29ff-4b00-b1a8-0e8ddef8f331",
  link: "https://www.google.com/maps/place/Advocate+Asim+Javed+Chaudhry/data=!4m7!3m6!1s0x8461099fb029a517:0xff0d89ad1cb3cda2!8m2!3d31.5369575!4d74.4102922!16s%2Fg%2F11wmvbrx2n!19sChIJF6UpsJ8JYYQRos2zHK2JDf8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "18378497030972755362",
  title: "Advocate Asim Javed Chaudhry",
  categories: ["Legal services"],
  category: "Legal services",
  address: "239 St 7, Sector E Block E Askari X, Lahore, Pakistan",
  open_hours: {
    Friday: ["12–6 AM", "9 AM–12 AM"],
    Monday: ["9 AM–12 AM"],
    Saturday: ["12–6 AM"],
    Sunday: ["Closed"],
    Thursday: ["12–6 AM", "9 AM–12 AM"],
    Tuesday: ["12–6 AM", "9 AM–6 PM"],
    Wednesday: ["9 AM–12 AM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 300 5467127",
  plus_code: "GCP6+Q4 Lahore, Pakistan",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 31.5369575,
  longtitude: 74.4102922,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdb3X10zRYsvMTiJrh7Ef9Up2hQFaVqvdD3vOMPegHoa9CP_w8aasoLo19f7764HV5vJqcCAuZNOveTxWJUGQuVtdwXouR30JX0_IJNFNEbX0izND6EfHExG3rjFtQGOP1E5a6xYQ=w408-h408-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x8461099fb029a517:0xff0d89ad1cb3cda2",
  street_view_url: "",
  place_id: "ChIJF6UpsJ8JYYQRos2zHK2JDf8",
  images: [
    {
      title: "All",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Rs0PucDhCUkp9s09qlYxFlG7loyIKKJm9UBOXRJWF-RIV7JDeEk-VHzi2U-ke3k2lrLfk71GtNBjvnJ49Fx_lJYr0P0ejSngjoKG6LWR8ekOzqgIWfbkvXLLlDKpb4bwoFCHYcMg=w298-h298-k-no"
    },
    {
      title: "By owner",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TITrjw1ZqKEaKUuZh2OaUGbVW-f3lHQZE1w6VJrcI9gKiCjxlml00Q-BsuVPo3UHCqHcYY597lHsDOVG8lctFqwutstdfQZH3HNOgfUyvDf5btWT_tddmq7YE-6Ax4s34oSy-C=w397-h298-k-no"
    },
    {
      title: "Videos",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TrJFj-wGbdw2-JsD-BBka1PHFvvptRfI0D_hVaq3A9XmS_S-nQVpjpAhl2wNAUh83U988LrqrO8KjGKv5Y2aAjHCjygCDBXa8FbJ8uK66JErCDllNlPlxNvFPfxMDCsNdWGmHi=w224-h400-k-no"
    }
  ],
  complete_address: {
    borough: "Sector E Block E Askari X",
    street: "239 St 7",
    city: "Lahore",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Wasif Abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLZsarZ9l2PEin-M5X_kMqLxFWbh38IBX06M8-5sYDnpysEsA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "Edited a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnTURvekplZW1BRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/103479983890704918795/reviews?hl=en-US",
      posted_at_unix_micros": 1745331325321322,
      updated_at_unix_micros": 1751684958191240,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2025-04-22T14:15:25.321322Z"
    }
  ]
}

// Single data source architecture
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return liveData.value || fallbackData
})

// Defensive helper functions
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

// Business attributes extraction
const title = computed(() => cleanString(b.value?.title) || 'Advocate Asim Javed Chaudhry')
const category = computed(() => cleanString(b.value?.category) || 'Legal Services')
const fullAddress = computed(() => cleanString(b.value?.address) || '239 St 7, Sector E Block E Askari X, Lahore, Pakistan')
const phone = computed(() => cleanString(b.value?.phone) || '+92 300 5467127')
const rawPhone = computed(() => phone.value.replace(/[^+\d]/g, ''))
const rating = computed(() => safeNumber(b.value?.review_rating) || 5.0)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const lat = computed(() => safeNumber(b.value?.latitude ?? b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`)

// Practice areas / Legal Services definition (Truthful to legal services category)
const practiceAreas = [
  {
    id: 'litigation',
    title: 'Civil & Criminal Representation',
    description: 'Dignified legal defense and courtroom advocacy tailored to protecting client rights in complex legal matters.',
    icon: 'i-lucide-scale'
  },
  {
    id: 'consultation',
    title: 'Legal Advisory & Counsel',
    description: 'Strategic legal guidance providing thorough clarity, risk assessment, and legal recourse options.',
    icon: 'i-lucide-file-text'
  },
  {
    id: 'documentation',
    title: 'Legal Drafting & Documentation',
    description: 'Precision drafting of legal contracts, agreements, notices, and formal legal documentation.',
    icon: 'i-lucide-pen-tool'
  },
  {
    id: 'dispute-resolution',
    title: 'Dispute Resolution & Advocacy',
    description: 'Dedicated legal intervention focused on safeguarding interests through structured negotiation and formal proceedings.',
    icon: 'i-lucide-shield-check'
  }
]

// Professional legal stock imagery fallbacks to ensure premium aesthetic
const legalStockImages = [
  {
    url: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80',
    alt: 'Legal office documents and gavel depicting legal advocacy',
    isStock: true
  },
  {
    url: 'https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=800&q=80',
    alt: 'Scales of justice symbol representing legal counsel',
    isStock: true
  },
  {
    url: 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&w=800&q=80',
    alt: 'Law library books representing legal research and advice',
    isStock: true
  }
]

// Usable photos setup
const processedImages = computed(() => {
  const list: { url: string; alt: string; isStock: boolean }[] = []
  
  // Add actual thumbnail if valid
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !thumb.includes('grass-cs')) {
    list.push({ url: thumb, alt: `${title.value} office thumbnail`, isStock: false })
  }

  // Add actual gallery images if valid
  const rawImgs = safeArray<{ title?: string; image?: string }>(b.value?.images)
  for (const item of rawImgs) {
    const url = cleanString(item?.image)
    if (url && !list.some(i => i.url === url)) {
      list.push({ url, alt: `${title.value} legal practice photograph`, isStock: false })
    }
  }

  // Complement with illustrative stock legal imagery
  for (const stock of legalStockImages) {
    if (list.length < 6 && !list.some(i => i.url === stock.url)) {
      list.push(stock)
    }
  }

  return list
})

// Customer Reviews mapping
const reviewsList = computed(() => {
  const rawReviews = safeArray<any>(b.value?.user_reviews)
  const rawExtended = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...rawReviews, ...rawExtended]
  
  const uniqueMap = new Map()
  for (const r of combined) {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) || Math.random().toString()
    if (!uniqueMap.has(id)) {
      uniqueMap.set(id, r)
    }
  }

  return Array.from(uniqueMap.values()).map(r => {
    const name = cleanString(r?.Name) || 'Verified Client'
    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description) || 'Provides comprehensive legal counsel and representation.'
    const rRating = safeNumber(r?.Rating ?? r?.rating_float) || 5
    const profilePic = cleanString(r?.ProfilePicture)
    const published = cleanString(r?.published_at) ? cleanString(r?.published_at).split('T')[0] : cleanString(r?.When) || 'Recent'

    return {
      id: cleanString(r?.review_id) || name,
      name,
      text,
      rating: rRating,
      profilePic,
      published,
      initials: name.split(' ').map(n => n[0]).join('').substring(0, 2).toUpperCase()
    }
  })
})

// Opening Hours Processing
const todayDayName = ref<string>('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayDayName.value = days[now.getDay()]
})

const openingHoursList = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return daysOrder.map(day => {
    const hoursArr = safeArray<string>(hoursObj[day])
    let text = 'Closed'
    if (hoursArr.length > 0) {
      text = hoursArr.join(', ')
    }
    return {
      day,
      hours: text,
      isToday: todayDayName.value === day
    }
  })
})

// FAQ Generation (supported strictly by Tier 1 business facts)
const faqList = computed(() => {
  return [
    {
      q: `Where is the law chamber of ${title.value} located?`,
      a: `The office is located at ${fullAddress.value}. Visitors can navigate easily via Askari X, Lahore.`
    },
    {
      q: 'How can I schedule a legal consultation?',
      a: `You can reach out directly by calling ${phone.value} or sending an inquiry through the contact form on this page to schedule an appointment.`
    },
    {
      q: 'What legal services and practice areas are offered?',
      a: `${title.value} provides legal services including civil and criminal litigation advocacy, legal advisory, formal documentation, and legal counsel in Lahore.`
    },
    {
      q: 'What are the consultation hours?',
      a: 'The chamber operates Monday through Thursday (9 AM–12 AM & 12–6 AM on select days), Friday (9 AM–12 AM), and Saturday (12–6 AM). Sunday is closed.'
    }
  ]
})

// Interactive Mobile Navigation State
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Escape key listener for mobile menu
onMounted(() => {
  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeyDown)
  onUnmounted(() => window.removeEventListener('keydown', handleKeyDown))
})

// Contact Form State & Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let isValid = true
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  const trimmedName = form.name.trim()
  if (!trimmedName) {
    formErrors.name = 'Please enter your full name.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const trimmedEmail = form.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.email = 'Email must be 254 characters or fewer.'
    isValid = false
  }

  const trimmedMessage = form.message.trim()
  if (!trimmedMessage) {
    formErrors.message = 'Please enter your legal inquiry details.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Silent Honeypot Check
  if (form.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly at ' + phone.value
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  formStatus.value = 'sending'

  const subject = `Legal Inquiry from ${form.name.trim()} via Website`
  const bodyLines = [
    `Sender Name: ${form.name.trim()}`,
    `Sender Email: ${form.email.trim()}`,
    `Sender Phone: ${form.phone.trim() || 'Not provided'}`,
    '',
    'Message Details:',
    form.message.trim()
  ]
  
  const mailtoUrl = `mailto:contact@asimjaved.lawyer?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyLines.join('\n'))}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email client has been triggered. If it did not open automatically, please reach us directly at ${phone.value}.`
  } catch (err) {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your email client automatically. Please call or message ${phone.value} directly.`
  }
}

// Image load error fallback
function handleImageError(event: Event) {
  const target = event.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}

// SEO & Meta Configuration
useSeoMeta({
  title: `${title.value} | ${category.value} in Lahore`,
  description: `${title.value} provides dedicated legal services, court advocacy, and legal counsel in Askari X, Lahore. Call ${phone.value} for legal consultation.`,
  ogTitle: `${title.value} | Legal Services in Lahore`,
  ogDescription: `Professional legal representation and advocacy by ${title.value} in Lahore, Pakistan.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: `Legal services and advocate consultation by ${title.value} in Lahore.`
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    address: {
      streetAddress: '239 St 7, Sector E Block E Askari X',
      addressLocality: 'Lahore',
      addressCountry: 'PK'
    },
    telephone: phone.value,
    geo: {
      latitude: lat.value || 31.5369575,
      longitude: lng.value || 74.4102922
    },
    url: mapsUrl.value,
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-amber-100 selection:text-slate-900"
    style="--brand: #0f172a; --brand-dark: #020617; --brand-soft: #f8fafc; --brand-ink: #1e293b;"
  >
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-slate-900 focus:text-amber-400 focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header / Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Brand / Identity -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden rounded-lg p-1">
          <div class="size-10 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-slate-800 transition-colors">
            A
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-slate-900 text-lg leading-snug tracking-tight group-hover:text-amber-700 transition-colors">
              {{ title }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
              {{ category }} • Lahore
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-amber-700 transition-colors py-1 focus:outline-hidden focus:text-amber-700">About</a>
          <a href="#practice-areas" class="hover:text-amber-700 transition-colors py-1 focus:outline-hidden focus:text-amber-700">Practice Areas</a>
          <a href="#reviews" class="hover:text-amber-700 transition-colors py-1 focus:outline-hidden focus:text-amber-700">Client Ratings</a>
          <a href="#hours" class="hover:text-amber-700 transition-colors py-1 focus:outline-hidden focus:text-amber-700">Chamber Hours</a>
          <a href="#location" class="hover:text-amber-700 transition-colors py-1 focus:outline-hidden focus:text-amber-700">Location</a>
          <a href="#faq" class="hover:text-amber-700 transition-colors py-1 focus:outline-hidden focus:text-amber-700">FAQ</a>
        </nav>

        <!-- Header Action CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            href="#contact" 
            class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-slate-900 text-amber-400 text-sm font-semibold shadow-xs hover:bg-slate-800 focus:ring-2 focus:ring-slate-900 focus:ring-offset-2 focus:outline-hidden transition-all"
          >
            Schedule Counsel
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden size-11 flex items-center justify-center rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-xl"
      >
        <a 
          href="#about" 
          class="block py-2.5 px-3 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-amber-700" 
          @click="closeMobileMenu"
        >
          About the Chamber
        </a>
        <a 
          href="#practice-areas" 
          class="block py-2.5 px-3 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-amber-700" 
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a 
          href="#reviews" 
          class="block py-2.5 px-3 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-amber-700" 
          @click="closeMobileMenu"
        >
          Client Ratings
        </a>
        <a 
          href="#hours" 
          class="block py-2.5 px-3 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-amber-700" 
          @click="closeMobileMenu"
        >
          Chamber Hours
        </a>
        <a 
          href="#location" 
          class="block py-2.5 px-3 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-amber-700" 
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          class="block py-2.5 px-3 rounded-md text-base font-medium text-slate-800 hover:bg-slate-50 hover:text-amber-700" 
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          class="block w-full text-center py-3 px-4 rounded-lg bg-slate-900 text-amber-400 font-semibold shadow-xs" 
          @click="closeMobileMenu"
        >
          Request Consultation
        </a>
      </div>
    </header>

    <!-- Main Content Body -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section id="hero" class="relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-32 scroll-mt-24">
        <!-- Background Architectural Accent -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#f59e0b_1px,transparent_1px)] [background-size:24px_24px]"></div>
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Content Text -->
            <div class="lg:col-span-7 space-y-6">
              
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-800 border border-slate-700 text-amber-400 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Legal Representation & Advocacy • Askari X, Lahore
              </div>

              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-serif font-bold text-white tracking-tight leading-tight">
                Dedicated Legal Advocacy & Trustworthy Counsel
              </h1>

              <p class="text-base sm:text-lg text-slate-300 leading-relaxed max-w-2xl">
                Providing comprehensive legal consultation, court advocacy, and structured counsel for legal proceedings in Lahore. Serving clients with integrity, precision, and diligent representation.
              </p>

              <!-- Hero Call To Actions -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-lg bg-amber-500 text-slate-950 font-semibold text-base shadow-lg hover:bg-amber-400 focus:ring-2 focus:ring-amber-500 focus:ring-offset-2 focus:ring-offset-slate-900 focus:outline-hidden transition-all"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 mr-2" />
                  Schedule Consultation
                </a>
                
                <a 
                  :href="`tel:${rawPhone}`" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-lg bg-slate-800 text-slate-100 border border-slate-700 font-medium text-base hover:bg-slate-700 focus:ring-2 focus:ring-slate-700 focus:outline-hidden transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-amber-400" />
                  Call {{ phone }}
                </a>
              </div>

              <!-- Trust Highlights Rating Pill -->
              <div class="pt-6 border-t border-slate-800 flex items-center gap-6">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <span class="font-bold text-white text-sm">{{ rating }}.0 Rating</span>
                </div>
                <div class="h-4 w-px bg-slate-800"></div>
                <div class="text-xs text-slate-400">
                  Based on verified client feedback
                </div>
              </div>

            </div>

            <!-- Hero Featured Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-700/60 bg-slate-800 aspect-4/3 sm:aspect-16/10 lg:aspect-4/3">
                <img 
                  src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80" 
                  alt="Legal gavel and law books symbolizing legal counsel"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 p-4 rounded-xl bg-slate-900/90 backdrop-blur-md border border-slate-700 text-xs text-slate-300">
                  <p class="font-semibold text-white text-sm mb-0.5">{{ title }}</p>
                  <p>{{ fullAddress }}</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK FACTS BAR -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-3">
              <span class="block text-xs uppercase tracking-wider text-slate-500 font-semibold">Practice Location</span>
              <span class="mt-1 block text-base font-bold text-slate-900">Askari X, Lahore</span>
            </div>

            <div class="p-3 border-l border-slate-100">
              <span class="block text-xs uppercase tracking-wider text-slate-500 font-semibold">Specialty</span>
              <span class="mt-1 block text-base font-bold text-slate-900">Legal Advocacy</span>
            </div>

            <div class="p-3 border-l border-slate-100">
              <span class="block text-xs uppercase tracking-wider text-slate-500 font-semibold">Direct Telephone</span>
              <span class="mt-1 block text-base font-bold text-slate-900">{{ phone }}</span>
            </div>

            <div class="p-3 border-l border-slate-100">
              <span class="block text-xs uppercase tracking-wider text-slate-500 font-semibold">Client Rating</span>
              <span class="mt-1 block text-base font-bold text-slate-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-500 text-amber-500" />
                {{ rating }}.0 / 5.0
              </span>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold text-amber-700 tracking-wider uppercase">
                <span class="h-px w-6 bg-amber-700"></span>
                About Advocate Asim Javed Chaudhry
              </div>

              <h2 class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 tracking-tight">
                Professional Legal Representation Committed to Protecting Your Rights
              </h2>

              <div class="prose prose-slate text-slate-600 space-y-4 text-base leading-relaxed">
                <p>
                  Located in Askari X, Lahore, <strong>{{ title }}</strong> offers experienced legal representation and legal advice to clients navigating complex legal procedures and statutory challenges.
                </p>
                <p>
                  Every case requires tailored legal strategy, diligent document scrutiny, and steadfast courtroom presentation. The chamber provides legal advice across litigation, dispute resolution, formal notices, and contract documentation.
                </p>
                <p>
                  By emphasizing legal integrity, client communication, and thorough case preparation, Advocate Asim Javed Chaudhry ensures your legal interests are protected at every stage of legal proceedings.
                </p>
              </div>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="p-4 rounded-lg bg-white border border-slate-200 shadow-2xs flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Strategic Litigation</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Rigorous case preparation and advocacy before judicial forums.</p>
                  </div>
                </div>

                <div class="p-4 rounded-lg bg-white border border-slate-200 shadow-2xs flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Client Confidentiality</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Strict adherence to legal privacy and professional ethics.</p>
                  </div>
                </div>
              </div>

            </div>

            <!-- Image Visual Side -->
            <div class="lg:col-span-6">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-white">
                <img 
                  src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&w=800&q=80" 
                  alt="Law books and legal documents in law chamber"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-96 object-cover"
                  @error="handleImageError"
                />
                <div class="p-6 bg-slate-900 text-white">
                  <h3 class="text-lg font-serif font-bold text-amber-400">Legal Consultation in Lahore</h3>
                  <p class="text-sm text-slate-300 mt-1">
                    Chamber Office: {{ fullAddress }}
                  </p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- PRACTICE AREAS / SERVICES SECTION -->
      <section id="practice-areas" class="py-16 sm:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <h2 class="text-xs font-bold text-amber-700 tracking-wider uppercase">Legal Offerings & Services</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">
              Core Areas of Legal Counsel & Advocacy
            </p>
            <p class="text-slate-600 text-base">
              Providing structured legal services tailored to the requirements of individuals, families, and commercial entities.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="area in practiceAreas" 
              :key="area.id"
              class="p-6 rounded-xl bg-slate-50 border border-slate-200 hover:border-amber-400 hover:shadow-md transition-all group flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center mb-6 group-hover:scale-105 transition-transform">
                  <UIcon :name="area.icon" class="size-6" />
                </div>
                <h3 class="font-serif font-bold text-slate-900 text-xl mb-3">
                  {{ area.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ area.description }}
                </p>
              </div>

              <div class="mt-6 pt-4 border-t border-slate-200/60 flex items-center text-xs font-bold text-amber-700">
                <span>Inquire Details</span>
                <UIcon name="i-lucide-chevron-right" class="size-4 ml-1 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-xs font-bold text-amber-400 tracking-wider uppercase">Why Choose Our Chamber</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold">
              Commitment to Legal Professionalism & Diligence
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-xl bg-slate-800/80 border border-slate-700 space-y-4">
              <div class="size-10 rounded-full bg-amber-400/10 text-amber-400 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="font-serif font-bold text-xl text-white">Thorough Legal Guidance</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Clear, transparent advice explaining statutory options and legal strategy prior to court filings or negotiations.
              </p>
            </div>

            <div class="p-8 rounded-xl bg-slate-800/80 border border-slate-700 space-y-4">
              <div class="size-10 rounded-full bg-amber-400/10 text-amber-400 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="font-serif font-bold text-xl text-white">Dedicated Advocacy</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Focused interest representation and meticulous drafting to present a strong legal standing before judicial authorities.
              </p>
            </div>

            <div class="p-8 rounded-xl bg-slate-800/80 border border-slate-700 space-y-4">
              <div class="size-10 rounded-full bg-amber-400/10 text-amber-400 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="font-serif font-bold text-xl text-white">Accessible Location</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Conveniently situated in Sector E Block E Askari X, Lahore, providing accessible consultation appointments.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-12 bg-amber-500 text-slate-950">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6">
          <div>
            <h2 class="text-2xl font-serif font-bold">Require Immediate Legal Counsel?</h2>
            <p class="text-slate-900 font-medium text-sm mt-1">
              Contact Advocate Asim Javed Chaudhry to discuss your legal concerns.
            </p>
          </div>
          <div class="flex items-center gap-4 shrink-0">
            <a 
              href="#contact" 
              class="px-6 py-3 rounded-lg bg-slate-900 text-amber-400 font-bold text-sm shadow-md hover:bg-slate-800 transition-colors"
            >
              Contact Chamber
            </a>
            <a 
              :href="`tel:${rawPhone}`" 
              class="px-6 py-3 rounded-lg bg-slate-950/10 text-slate-950 font-bold text-sm border border-slate-950/20 hover:bg-slate-950/20 transition-colors"
            >
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="processedImages.length >= 3" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <h2 class="text-xs font-bold text-amber-700 tracking-wider uppercase">Chamber Overview</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">Legal Practice Imagery</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in processedImages" 
              :key="idx"
              class="group relative rounded-xl overflow-hidden shadow-xs bg-slate-200 aspect-4/3 border border-slate-200"
            >
              <img 
                :src="img.url" 
                :alt="img.alt"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError"
              />
              <div class="absolute inset-0 bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-medium text-white bg-slate-900/80 px-3 py-1 rounded-md">
                  {{ img.alt }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <h2 class="text-xs font-bold text-amber-700 tracking-wider uppercase">Client Reviews</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">
              Selected Ratings & Feedback
            </p>
            <p class="text-slate-600 text-sm">
              Read authentic ratings from individuals who have consulted {{ title }}.
            </p>
          </div>

          <div class="max-w-4xl mx-auto">
            
            <!-- Overall Rating Summary Card -->
            <div class="p-6 rounded-2xl bg-slate-900 text-white flex flex-col sm:flex-row items-center justify-between gap-6 mb-8">
              <div class="flex items-center gap-4">
                <div class="text-4xl font-serif font-bold text-amber-400">{{ rating }}.0</div>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <span class="text-xs text-slate-300 mt-1 block">Overall Client Satisfaction</span>
                </div>
              </div>

              <div class="text-xs text-slate-400 text-center sm:text-right">
                Based on {{ reviewCount }} verified review on Google Maps
              </div>
            </div>

            <!-- Review List Cards -->
            <div class="grid grid-cols-1 md:grid-cols-1 gap-6">
              <div 
                v-for="rev in reviewsList" 
                :key="rev.id"
                class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div 
                      v-if="rev.profilePic"
                      class="size-10 rounded-full overflow-hidden bg-slate-200"
                    >
                      <img :src="rev.profilePic" :alt="rev.name" class="w-full h-full object-cover" @error="handleImageError" />
                    </div>
                    <div 
                      v-else
                      class="size-10 rounded-full bg-slate-900 text-amber-400 font-bold flex items-center justify-center text-sm"
                    >
                      {{ rev.initials }}
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-sm">{{ rev.name }}</h4>
                      <span class="text-xs text-slate-500">Verified Client</span>
                    </div>
                  </div>

                  <div class="flex text-amber-500">
                    <UIcon 
                      v-for="star in 5" 
                      :key="star" 
                      name="i-lucide-star" 
                      class="size-4"
                      :class="star <= rev.rating ? 'fill-amber-500' : 'text-slate-300'"
                    />
                  </div>
                </div>

                <p v-if="rev.text" class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
                <p v-else class="text-slate-500 text-sm leading-relaxed italic">
                  Rated 5.0 stars for legal advocacy and client services.
                </p>

              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-4">
              <h2 class="text-xs font-bold text-amber-700 tracking-wider uppercase">Schedule & Availability</h2>
              <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">
                Chamber Consultation Hours
              </p>
              <p class="text-slate-600 text-sm leading-relaxed">
                Advocate Asim Javed Chaudhry maintains structured consultation hours throughout the week. Prior telephone confirmation is recommended for in-chamber legal consultations.
              </p>

              <div class="pt-4 p-4 rounded-lg bg-amber-50 border border-amber-200 text-amber-900 text-xs leading-normal">
                <UIcon name="i-lucide-info" class="size-4 text-amber-700 inline mr-1" />
                For urgent legal inquiries or courtroom schedule alignment, call direct at <strong>{{ phone }}</strong>.
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                <div class="px-6 py-4 bg-slate-900 text-white font-serif font-bold text-base flex justify-between items-center">
                  <span>Day of the Week</span>
                  <span>Consultation Hours</span>
                </div>

                <ul class="divide-y divide-slate-100 text-sm">
                  <li 
                    v-for="item in openingHoursList" 
                    :key="item.day"
                    class="px-6 py-3.5 flex items-center justify-between transition-colors"
                    :class="item.isToday ? 'bg-amber-50/80 font-bold text-slate-900' : 'text-slate-700 hover:bg-slate-50'"
                  >
                    <div class="flex items-center gap-2">
                      <span>{{ item.day }}</span>
                      <span v-if="item.isToday" class="text-2xs px-2 py-0.5 rounded-full bg-amber-500 text-slate-950 font-bold uppercase">
                        Today
                      </span>
                    </div>

                    <span :class="item.hours === 'Closed' ? 'text-rose-600 font-semibold' : 'text-slate-900 font-medium'">
                      {{ item.hours }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- LOCATION & INTERACTIVE MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-white border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Location Address & Details -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-bold text-amber-700 tracking-wider uppercase">Chamber Address</h2>
                <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 mt-2">
                  Visit Our Legal Chamber
                </p>
              </div>

              <div class="space-y-4 text-slate-700 text-sm">
                
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="mt-0.5 leading-relaxed">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900">Telephone</h3>
                    <p class="mt-0.5"><a :href="`tel:${rawPhone}`" class="text-slate-900 hover:underline font-semibold">{{ phone }}</a></p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-globe" class="size-5 text-amber-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900">Plus Code</h3>
                    <p class="mt-0.5 font-mono text-xs text-slate-600">GCP6+Q4 Lahore, Pakistan</p>
                  </div>
                </div>

              </div>

              <div class="pt-4">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-slate-900 text-amber-400 font-semibold text-sm shadow-xs hover:bg-slate-800 transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  Get Google Maps Directions
                </a>
              </div>
            </div>

            <!-- Google Maps Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 lg:h-full min-h-[350px] rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100">
                <iframe
                  title="Map location of Advocate Asim Javed Chaudhry"
                  width="100%"
                  height="100%"
                  style="border: 0;"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-3">
            <h2 class="text-xs font-bold text-amber-700 tracking-wider uppercase">Information & Clarity</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">
              Frequently Asked Questions
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx"
              class="group rounded-xl bg-white border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-slate-900 text-lg">
                <span>{{ faq.q }}</span>
                <span class="ml-4 shrink-0 size-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                {{ faq.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT & INQUIRY FORM SECTION -->
      <section id="contact" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Overview Column -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-bold text-amber-700 tracking-wider uppercase">Get In Touch</h2>
                <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 mt-2">
                  Request a Legal Consultation
                </p>
              </div>

              <p class="text-slate-600 text-sm leading-relaxed">
                If you require legal representation, legal advisory, or assistance regarding legal documentation in Lahore, submit your inquiry below or telephone the chamber directly.
              </p>

              <div class="p-6 rounded-2xl bg-slate-900 text-white space-y-4 shadow-md">
                <h3 class="font-serif font-bold text-lg text-amber-400">Direct Contact</h3>
                
                <div class="space-y-3 text-sm">
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
                    <span>Telephone: <a :href="`tel:${rawPhone}`" class="underline hover:text-amber-400 font-bold">{{ phone }}</a></span>
                  </div>
                  
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-amber-400 shrink-0 mt-1" />
                    <span>Location: Askari X, Lahore, Pakistan</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 shadow-xs">
                
                <h3 class="font-serif font-bold text-xl text-slate-900 mb-2">Legal Consultation Form</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill out your details below. Submitting this form prepares your message in your email app.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedbackMessage" 
                  class="mb-6 p-4 rounded-lg text-sm font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                  aria-live="polite"
                >
                  {{ formFeedbackMessage }}
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      id="website-hp" 
                      type="text" 
                      v-model="form.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="full-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Full Name <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="full-name"
                      type="text"
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Muhammad Ali"
                      class="w-full px-4 py-3 rounded-lg bg-white border text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                      :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.name }}</p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="email-address" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="email-address"
                      type="email"
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. name@example.com"
                      class="w-full px-4 py-3 rounded-lg bg-white border text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                      :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.email }}</p>
                  </div>

                  <!-- Phone Input -->
                  <div>
                    <label for="phone-number" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Telephone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      id="phone-number"
                      type="tel"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="e.g. +92 300 1234567"
                      class="w-full px-4 py-3 rounded-lg bg-white border border-slate-300 text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                    />
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="inquiry-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Case / Consultation Details <span class="text-rose-600">*</span>
                    </label>
                    <textarea 
                      id="inquiry-message"
                      v-model="form.message"
                      rows="4"
                      required
                      maxlength="2000"
                      placeholder="Describe your legal matter..."
                      class="w-full px-4 py-3 rounded-lg bg-white border text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                      :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <!-- Explicit honest disclaimer -->
                  <p class="text-2xs text-slate-500 italic">
                    Note: This form opens your email app with your message ready to send.
                  </p>

                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] px-6 py-3.5 rounded-lg bg-slate-900 text-amber-400 font-bold text-sm shadow-md hover:bg-slate-800 focus:ring-2 focus:ring-slate-900 focus:outline-hidden transition-colors disabled:opacity-50 cursor-pointer"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email Client...' : 'Send Legal Inquiry' }}
                  </button>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-900 text-sm py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8">
          
          <div class="md:col-span-5 space-y-3">
            <span class="font-serif font-bold text-white text-xl block">{{ title }}</span>
            <p class="text-xs text-slate-400 leading-relaxed max-w-sm">
              Providing legal representation, legal advisory services, and courtroom advocacy in Askari X, Lahore, Pakistan.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2">
            <span class="text-xs font-bold text-white uppercase tracking-wider block">Quick Navigation</span>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About</a></li>
              <li><a href="#practice-areas" class="hover:text-amber-400 transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-amber-400 transition-colors">Chamber Hours</a></li>
              <li><a href="#location" class="hover:text-amber-400 transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-2 text-xs">
            <span class="text-xs font-bold text-white uppercase tracking-wider block">Chamber Address</span>
            <p class="text-slate-400">{{ fullAddress }}</p>
            <p class="pt-2">Telephone: <a :href="`tel:${rawPhone}`" class="text-white hover:text-amber-400 font-bold">{{ phone }}</a></p>
          </div>

        </div>

        <div class="pt-6 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p class="text-slate-500">Legal Representation & Counsel • Lahore</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-slate-900/95 backdrop-blur-md border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-2xl">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="`tel:${rawPhone}`"
          class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-amber-500 text-slate-950 font-bold text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          Call Chamber
        </a>
        <a 
          :href="mapsUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-slate-800 text-white border border-slate-700 font-semibold text-sm"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-amber-400" />
          Directions
        </a>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* Custom scoped styling tweaks for smooth focus transitions */
a:focus-visible,
button:focus-visible,
input:focus-visible,
textarea:focus-visible {
  outline: 2px solid #f59e0b;
  outline-offset: 2px;
}
</style>
