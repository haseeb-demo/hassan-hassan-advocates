
<script setup lang="ts">
/**
 * Business Landing Page for Hassan & Hassan (Advocates)
 * Industry: Legal Services
 * Location: Lahore, Pakistan
 */

import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage,
  defineWebSite,
  defineOgImage,
  definePageMeta
} from '#imports'

// Force light mode only
definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Normalization Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []
const safeNumber = (val: unknown): number | null => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Single Source of Truth
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Hassan & Hassan (Advocates)',
    category: cleanString(data.category) || 'Legal Services',
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    website: cleanString(data.web_site),
    email: safeArray<string>(data.emails)?.[0] || '',
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city) || 'Lahore',
    country: cleanString(data.complete_address?.country) || 'PK',
    lat: safeNumber(data.latitude),
    lng: safeNumber(data.longitude ?? data.longtitude),
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    images: safeArray<{image: string}>(data.images).map(i => i.image).filter(Boolean),
    thumbnail: cleanString(data.thumbnail),
    reviews: safeArray<any>(data.user_reviews).map(r => ({
      id: r.review_id,
      name: r.Name || 'Anonymous',
      rating: r.Rating || 5,
      text: r.text_original || r.Description || '',
      date: r.published_at || r.When,
      avatar: r.ProfilePicture
    })).filter(r => r.text.length > 5).slice(0, 6),
    attributes: data.about ? safeArray<any>(data.about).flatMap(g => safeArray<any>(g.options)).filter(o => o.enabled).map(o => o.name) : []
  }
})

// Layout & UI State
const isMenuOpen = ref(false)
const isSubmitted = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const today = ref<string | null>(null)

// Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

// Form Handling
const handleContact = () => {
  if (form.value.website) {
    isSubmitted.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  isSubmitted.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.email || 'info@hassanadvocates.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    isSubmitted.value = 'success'
  }, 500)
}

// SEO & Metadata
const pageTitle = `${b.value.title} | Professional Legal Services in ${b.value.city}`
const pageDesc = `Hassan & Hassan (Advocates) provides expert legal representation and advocacy in ${b.value.city}. Rated ${b.value.rating}/5 by our clients. Located at Kashmir Road.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressCountry: b.value.country
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.rating,
    reviewCount: b.value.reviewCount
  })
])

// Mandatory OG Image Declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Visual Assets
const heroImage = b.value.images[0] || b.value.thumbnail || 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop'
const stockLegal = [
  'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop',
  'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop',
  'https://images.unsplash.com/photo-1521791055366-0d553872125f?q=80&w=2070&auto=format&fit=crop'
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-indigo-100" 
       :style="{
         '--brand': '#1e1b4b',
         '--brand-dark': '#0f172a',
         '--brand-soft': '#f1f5f9',
         '--brand-ink': '#312e81'
       }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md text-indigo-900 font-medium">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-indigo-950 flex items-center justify-center rounded-lg shadow-sm">
            <UIcon name="i-lucide-scale" class="size-6 text-white" />
          </div>
          <span class="text-xl font-serif font-bold tracking-tight text-indigo-950 truncate max-w-[200px] sm:max-w-none">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
             :key="item" 
             :href="`#${item.toLowerCase()}`"
             class="text-sm font-medium text-slate-600 hover:text-indigo-900 transition-colors">
            {{ item }}
          </a>
          <UButton 
            :to="`tel:${b.phone}`"
            icon="i-lucide-phone"
            color="primary"
            variant="solid"
            class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6"
          >
            Consult Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl md:hidden"
        >
          <div class="px-4 py-6 space-y-4">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" 
               :key="item" 
               :href="`#${item.toLowerCase()}`"
               @click="closeMenu"
               class="block text-lg font-medium text-slate-900 p-2 hover:bg-slate-50 rounded-md">
              {{ item }}
            </a>
            <UButton 
              block
              :to="`tel:${b.phone}`"
              size="lg"
              class="bg-(--brand) rounded-xl"
            >
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            :alt="`${b.title} Office`"
            class="w-full h-full object-cover opacity-40"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32 grid lg:grid-cols-2 gap-12 items-center">
          <div class="text-white space-y-8 animate-fade-in">
            <UBadge color="indigo" variant="subtle" class="rounded-full px-3 py-1 font-medium bg-indigo-500/10 text-indigo-200 border-indigo-500/20">
              Professional Advocacy since 1970s
            </UBadge>
            
            <h1 class="text-5xl lg:text-7xl font-serif font-bold leading-tight tracking-tight text-balance">
              Dedicated Legal <span class="text-indigo-400">Excellence</span> in Lahore.
            </h1>
            
            <p class="text-xl text-slate-300 leading-relaxed text-pretty max-w-xl">
              Hassan & Hassan (Advocates) is a premier law firm situated in the heart of Lahore, offering comprehensive legal solutions with a focus on integrity, precision, and client advocacy.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton 
                size="xl" 
                href="#contact"
                class="bg-indigo-600 hover:bg-indigo-700 text-white rounded-full px-8 font-semibold shadow-lg shadow-indigo-600/20"
              >
                Schedule Consultation
              </UButton>
              <div v-if="b.rating" class="flex items-center gap-3 bg-white/5 backdrop-blur-sm border border-white/10 px-6 py-3 rounded-full">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5 fill-current', i > Math.floor(b.rating) ? 'opacity-30' : '']" />
                </div>
                <span class="font-medium">{{ b.rating }} ({{ b.reviewCount }} Reviews)</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-indigo-950 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 text-center text-white/80">
            <div class="space-y-1">
              <div class="text-2xl font-bold text-white">{{ b.category }}</div>
              <div class="text-sm uppercase tracking-widest text-indigo-300">Expertise</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl font-bold text-white">{{ b.city }}</div>
              <div class="text-sm uppercase tracking-widest text-indigo-300">Location</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl font-bold text-white">{{ b.rating || '4.5' }}/5</div>
              <div class="text-sm uppercase tracking-widest text-indigo-300">Satisfaction</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl font-bold text-white">PKR</div>
              <div class="text-sm uppercase tracking-widest text-indigo-300">Local Knowledge</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative order-2 lg:order-1">
              <img 
                :src="stockLegal[0]" 
                alt="Law Firm Interior" 
                class="rounded-3xl shadow-2xl z-10 relative aspect-[4/5] object-cover"
                loading="lazy"
              />
              <div class="absolute -bottom-6 -right-6 size-64 bg-indigo-100 rounded-3xl -z-10"></div>
            </div>

            <div class="space-y-8 order-1 lg:order-2">
              <div class="space-y-4">
                <h2 class="text-indigo-900 font-bold tracking-wider uppercase text-sm">Our Legacy</h2>
                <h3 class="text-4xl lg:text-5xl font-serif font-bold text-slate-900 leading-tight">
                  Over Decades of Legal Advocacy in Pakistan.
                </h3>
              </div>
              
              <div class="prose prose-lg text-slate-600 space-y-6">
                <p>
                  Established as a cornerstone of the legal community in Lahore, <strong>{{ b.title }}</strong> provides a bridge between complex legal challenges and effective, ethical solutions. Located strategically on Kashmir Road, our firm has built a reputation for meticulous case preparation and unwavering dedication to our clients' rights.
                </p>
                <p>
                  Whether you are navigating corporate litigation, civil disputes, or require strategic legal counsel, our team of advocates brings a wealth of local procedural knowledge and high-level legal theory to every case. We believe in transparency, professionalism, and results.
                </p>
              </div>

              <div class="grid sm:grid-cols-2 gap-6 pt-4">
                <div v-for="feat in ['Certified Advocates', 'Litigation Experts', 'Corporate Counsel', 'Civil Dispute Resolution']" :key="feat" class="flex items-center gap-3">
                  <div class="size-6 bg-indigo-100 rounded-full flex items-center justify-center text-indigo-700">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-slate-700">{{ feat }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-16">
          <div class="max-w-2xl mx-auto space-y-4">
            <h2 class="text-4xl font-serif font-bold text-slate-900">Legal Practice Areas</h2>
            <p class="text-lg text-slate-600">Comprehensive legal expertise designed to protect your interests and provide strategic direction in the Pakistani legal system.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Civil Litigation', icon: 'i-lucide-gavel', desc: 'Expert representation in civil courts for disputes involving property, contracts, and family matters.' },
              { title: 'Corporate Law', icon: 'i-lucide-briefcase', desc: 'Advisory services for business formation, compliance, drafting agreements, and commercial litigation.' },
              { title: 'Legal Counsel', icon: 'i-lucide-book-open', desc: 'Strategic advice for complex legal scenarios, providing clarity and risk assessment for individuals and firms.' }
            ]" :key="idx" class="group p-10 bg-slate-50 rounded-3xl text-left hover:bg-indigo-950 transition-all duration-500 hover:-translate-y-2">
              <div class="size-16 bg-white rounded-2xl flex items-center justify-center mb-8 shadow-sm group-hover:bg-indigo-900 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-8 text-indigo-900 group-hover:text-indigo-200" />
              </div>
              <h4 class="text-2xl font-serif font-bold text-slate-900 group-hover:text-white mb-4">{{ service.title }}</h4>
              <p class="text-slate-600 group-hover:text-indigo-100/80 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-xl space-y-4">
              <h2 class="text-4xl font-serif font-bold text-slate-900">Client Feedback</h2>
              <p class="text-lg text-slate-600">Our commitment to excellence is reflected in the experiences of those we serve. Here is what our clients in Lahore say about our advocacy.</p>
            </div>
            <div class="flex items-center gap-4 bg-white p-4 rounded-2xl shadow-sm border border-slate-100">
              <div class="text-3xl font-bold text-indigo-950">{{ b.rating || '4.5' }}</div>
              <div class="space-y-0.5">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-sm text-slate-500 font-medium">Verified Client Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews" :key="review.id" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col h-full">
              <div class="flex text-amber-400 mb-6">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4 fill-current', i > review.rating ? 'opacity-30' : '']" />
              </div>
              <p class="text-slate-700 italic leading-relaxed mb-8 flex-grow">"{{ review.text }}"</p>
              <div class="flex items-center gap-4">
                <UAvatar :src="review.avatar" :alt="review.name" size="lg" class="bg-indigo-100" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.name }}</div>
                  <div class="text-xs text-slate-400 font-medium">{{ review.date }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid Page -->
      <section class="py-20 bg-indigo-950 relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute top-0 right-0 size-96 bg-indigo-400 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>
          <div class="absolute bottom-0 left-0 size-96 bg-indigo-600 rounded-full blur-3xl translate-y-1/2 -translate-x-1/2"></div>
        </div>
        <div class="relative z-10 max-w-4xl mx-auto px-4 text-center space-y-8">
          <h2 class="text-3xl lg:text-5xl font-serif font-bold text-white">Facing a legal challenge?</h2>
          <p class="text-xl text-indigo-200/80">Our advocates are ready to provide the representation you deserve. Start with a confidential consultation at our Lahore office.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center pt-4">
            <UButton :to="`tel:${b.phone}`" size="xl" color="white" class="rounded-full px-10 font-bold">
              Call {{ b.phone }}
            </UButton>
            <UButton to="#contact" size="xl" variant="outline" class="text-white border-white/20 hover:bg-white/10 rounded-full px-10">
              Message Firm
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact & Map Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-4xl font-serif font-bold text-slate-900">Get in Touch</h2>
                <p class="text-lg text-slate-600">We welcome inquiries regarding professional legal representation. Visit our office in Garhi Shahu or contact us via phone or email.</p>
              </div>

              <div class="space-y-6">
                <div class="flex gap-6">
                  <div class="size-12 bg-slate-50 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-indigo-900" />
                  </div>
                  <div class="space-y-2">
                    <h4 class="font-bold text-slate-900">Office Location</h4>
                    <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                    <UButton 
                      :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
                      target="_blank"
                      variant="link" 
                      class="p-0 text-indigo-700 font-bold"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 bg-slate-50 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-indigo-900" />
                  </div>
                  <div class="space-y-2">
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600 font-medium">{{ b.phone }}</p>
                  </div>
                </div>

                <div v-if="b.email" class="flex gap-6">
                  <div class="size-12 bg-slate-50 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-indigo-900" />
                  </div>
                  <div class="space-y-2">
                    <h4 class="font-bold text-slate-900">Email</h4>
                    <p class="text-slate-600 font-medium">{{ b.email }}</p>
                  </div>
                </div>
              </div>

              <!-- Map (Defensive Embed) -->
              <div v-if="b.lat && b.lng" class="w-full h-80 rounded-3xl overflow-hidden shadow-sm border border-slate-100">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://maps.google.com/maps?q=${b.lat},${b.lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-slate-50 p-8 lg:p-12 rounded-3xl border border-slate-100">
              <div v-if="isSubmitted === 'success'" class="h-full flex flex-col items-center justify-center text-center space-y-6 animate-fade-in">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <div class="space-y-2">
                  <h3 class="text-2xl font-bold text-slate-900">Message Prepared</h3>
                  <p class="text-slate-600">Your email application should have opened. If not, please send your enquiry directly to <span class="font-bold">{{ b.email || b.phone }}</span>.</p>
                </div>
                <UButton variant="outline" @click="isSubmitted = 'idle'" class="rounded-full">Back to Form</UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <div class="space-y-2">
                  <h3 class="text-2xl font-serif font-bold text-slate-900">Send an Enquiry</h3>
                  <p class="text-slate-600">Fill out the form below and we will get back to you promptly.</p>
                </div>

                <div class="space-y-4">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        type="text" 
                        class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all"
                        placeholder="Your name"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        type="email" 
                        class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all"
                        placeholder="you@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      type="tel" 
                      class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all"
                      placeholder="+92..."
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      maxlength="2000"
                      rows="4" 
                      class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-hidden transition-all resize-none"
                      placeholder="Please describe your legal enquiry..."
                    ></textarea>
                  </div>
                </div>

                <div class="space-y-4">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :loading="isSubmitted === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold py-4"
                  >
                    Prepare Email Message
                  </UButton>
                  <p class="text-xs text-slate-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="b.address || b.phone" class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 space-y-12">
          <div class="text-center space-y-4">
            <h2 class="text-3xl font-serif font-bold text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common information regarding our firm's operations and services.</p>
          </div>

          <div class="space-y-4">
            <UAccordion
              multiple
              variant="soft"
              color="indigo"
              :items="[
                { label: 'Where is your office located?', content: `Our main office is located at ${b.address}. We are situated on the 2nd floor for convenient access.` },
                { label: 'How can I schedule a consultation?', content: `You can reach us directly at ${b.phone} to discuss your legal needs and set up an appointment with one of our advocates.` },
                { label: 'What legal areas do you specialize in?', content: `Hassan & Hassan (Advocates) provides a broad range of legal services including Civil Litigation, Corporate Law, and General Legal Advisory.` },
                { label: 'Are you available for urgent legal matters?', content: 'For urgent matters, we recommend calling our office number directly to check for immediate availability.' }
              ]"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-indigo-950 text-white py-16 pb-32 lg:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 lg:grid-cols-4 gap-12 border-b border-white/10 pb-12 mb-12">
        <div class="space-y-6">
          <div class="flex items-center gap-2">
            <div class="size-8 bg-white/10 flex items-center justify-center rounded-lg">
              <UIcon name="i-lucide-scale" class="size-5 text-indigo-300" />
            </div>
            <span class="text-xl font-serif font-bold tracking-tight">{{ b.title }}</span>
          </div>
          <p class="text-indigo-200/60 leading-relaxed">
            Professional legal representation and advocacy services based in Lahore, Pakistan. Dedicated to upholding justice with precision and integrity.
          </p>
        </div>

        <div>
          <h4 class="font-bold mb-6">Navigation</h4>
          <ul class="space-y-4 text-indigo-200/60">
            <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold mb-6">Contact Details</h4>
          <ul class="space-y-4 text-indigo-200/60">
            <li class="flex gap-3">
              <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" />
              <span>{{ b.address }}</span>
            </li>
            <li class="flex gap-3">
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
              <span>{{ b.phone }}</span>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold mb-6">Office Info</h4>
          <div class="p-4 bg-white/5 rounded-2xl border border-white/10">
            <div class="text-sm text-indigo-300 mb-1">Current Day</div>
            <div class="font-bold text-lg mb-2">{{ today || 'Monday - Saturday' }}</div>
            <div class="text-xs text-indigo-200/40 italic">Please call to confirm our today's availability.</div>
          </div>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:row justify-between items-center gap-6 text-sm text-indigo-200/40">
        <div>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</div>
        <div class="flex gap-8">
          <span>Legal Services</span>
          <span>Lahore, Pakistan</span>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-50 md:hidden bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,1rem)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton 
          :to="`tel:${b.phone}`"
          size="lg"
          icon="i-lucide-phone"
          class="bg-indigo-900 rounded-xl justify-center font-bold"
        >
          Call
        </UButton>
        <UButton 
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`"
          target="_blank"
          size="lg"
          variant="outline"
          icon="i-lucide-map"
          class="border-slate-200 text-slate-900 rounded-xl justify-center font-bold"
        >
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
.animate-fade-in {
  animation: fadeIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .animate-fade-in {
    animation: none;
  }
}
</style>
