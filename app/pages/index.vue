<script setup lang="ts">
/**
 * Islamabad Creative Event Planner - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Layer ---

const fallback = {
  title: "Islamabad Creative Event Planner",
  category: "Wedding planner",
  categories: ["Wedding planner", "Event management company", "Event venue"],
  address: "street 16, Markaz, F 6 Markaz F-6, Islamabad, 44220, Pakistan",
  phone: "+92 311 8835640",
  review_count: 56,
  review_rating: 4.9,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLc8v6dbvMmQIyWd3U8o_DyjP-DEKXhBvxi7OeuBzDVWtt7Jayyy6wU-_O_2JYd04b-n45WnJaOwL9jAzjILyDza1r6IwLdAyYp2NAqFxoHkVJuXGF3i3cxh98gaP4BQIFsPVjPCdQ=w408-h408-k-no",
  complete_address: {
    street: "street 16, Markaz",
    city: "Islamabad",
    postal_code: "44220",
    country: "PK",
    borough: "F-6 Markaz"
  },
  latitude: 33.7303603,
  longitude: 73.0787922,
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURIcXVMelNREAE",
      Name: "Rouhaan Niaz",
      Rating: 5,
      text_original: "Professional decor service provided in a timely manner. Aesthetic were up-to-date with the current trends and the customer service was top notch! Highly recommend for birthdays, events and short sweet meet ups!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdVUfJylIAbNPcJZ9-SPSV8L07Q7KAhE7j0d8kUdJunC_HogIkVM41ETraYdwz4nMTqdDTySS_fM_5fdJG7NVFrOxL6DMgpo60w6gBW3eGELc2qoRPgxfGOZuNY3cefI3iyPjFZ8w=k-no"
      ],
      published_at: "2024-09-14T17:26:43.662589Z"
    },
    {
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUM3MFlfcmZnEAE",
      Name: "Rizwan Saqib",
      Rating: 5,
      text_original: "I really appreciate Islamabad Creative Event enough for the incredible job they did with our birthday party design! From start to finish, their attention to detail and creativity transformed our vision into a truly memorable celebration.",
      published_at: "2024-08-16T14:46:42.643417Z"
    }
  ]
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value ?? fallback)

// --- Business Logic Helpers ---

function clean(v: unknown): string {
  return typeof v === 'string' ? v.trim() : ''
}

const businessName = computed(() => clean(b.value?.title) || 'Islamabad Creative Event Planner')
const primaryPhone = computed(() => clean(b.value?.phone))
const fullAddress = computed(() => clean(b.value?.address))
const city = computed(() => b.value?.complete_address?.city || 'Islamabad')
const category = computed(() => b.value?.category || 'Wedding Planner')

// Gallery extraction
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  reviews.forEach(r => {
    if (Array.isArray(r?.Images)) {
      r.Images.forEach(img => { if (typeof img === 'string') imgs.push(img) })
    }
  })
  return [...new Set(imgs)].slice(0, 9)
})

// Current status logic
const isMounted = ref(false)
const todayDay = ref('')
onMounted(() => {
  isMounted.value = true
  const date = new Date()
  todayDay.value = date.toLocaleDateString('en-US', { weekday: 'long' })
})

// Directions URL
const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  if (typeof lat === 'number' && typeof lng === 'number') {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return b.value?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

// --- SEO ---

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional ${category.value.toLowerCase()} in ${city.value}. Specialized in creative decor, event management, and floral services for weddings and birthdays.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Top-rated ${category.value.toLowerCase()} in ${city.value}. Discover our creative decor and expert event planning services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude ?? b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// --- Mobile Menu State ---
const isMenuOpen = ref(false)
function toggleMenu() { isMenuOpen.value = !isMenuOpen.value }
function closeMenu() { isMenuOpen.value = false }

onMounted(() => {
  const handleEscape = (e: KeyboardEvent) => { if (e.key === 'Escape') closeMenu() }
  window.addEventListener('keydown', handleEscape)
  onUnmounted(() => window.removeEventListener('keydown', handleEscape))
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-amber-100"
    style="
      --brand: #D4AF37;
      --brand-dark: #B8860B;
      --brand-soft: #FCF8E3;
      --brand-ink: #856404;
    "
  >
    <!-- Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white px-4 py-2 shadow-md rounded-md border border-neutral-200">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 h-16 sm:h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <span class="text-xl sm:text-2xl font-bold tracking-tight text-(--brand-ink) group-hover:opacity-80 transition-opacity">
            {{ businessName }}
          </span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in [{n:'About',h:'#about'},{n:'Services',h:'#services'},{n:'Reviews',h:'#reviews'},{n:'Location',h:'#location'}]" :key="link.h" :href="link.h" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link.n }}
          </a>
          <UButton 
            v-if="primaryPhone" 
            :to="`tel:${primaryPhone}`"
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-neutral-600 hover:bg-neutral-50 rounded-lg transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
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
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-xl"
        >
          <div class="px-4 py-6 flex flex-col gap-4">
            <a v-for="link in [{n:'About',h:'#about'},{n:'Services',h:'#services'},{n:'Reviews',h:'#reviews'},{n:'Location',h:'#location'}]" :key="link.h" :href="link.h" @click="closeMenu" class="text-lg font-medium text-neutral-800 px-2 py-1">
              {{ link.n }}
            </a>
            <div class="pt-4 border-t border-neutral-50 flex flex-col gap-3">
              <UButton 
                v-if="primaryPhone" 
                :to="`tel:${primaryPhone}`"
                block
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white"
              >
                Call Now
              </UButton>
              <UButton 
                variant="outline"
                :to="directionsUrl"
                target="_blank"
                block
                size="xl"
                class="border-neutral-200 text-neutral-700 hover:bg-neutral-50"
              >
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-24 sm:pt-20 sm:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="z-10 text-center lg:text-left">
            <UBadge v-if="b.review_rating" variant="soft" class="mb-6 bg-(--brand-soft) text-(--brand-ink) font-medium rounded-full px-4 py-1">
              <UIcon name="i-lucide-star" class="size-3.5 mr-1 mb-0.5" />
              {{ b.review_rating }} Rating from {{ b.review_count }} Reviews
            </UBadge>
            <h1 class="text-4xl sm:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance leading-tight mb-6">
              {{ businessName }}
            </h1>
            <p class="text-lg sm:text-xl text-neutral-600 mb-10 text-pretty max-w-xl mx-auto lg:mx-0">
              Transforming your celebrations into magical memories. Premier {{ category.toLowerCase() }} in {{ city }} specialized in creative decor, birthdays, and timely event management.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton 
                v-if="primaryPhone" 
                :to="`tel:${primaryPhone}`"
                size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 font-bold shadow-lg"
              >
                Start Planning Now
              </UButton>
              <UButton 
                variant="outline"
                href="#services"
                size="xl"
                class="border-neutral-200 text-neutral-700 hover:bg-neutral-50 px-8 h-14 font-semibold"
              >
                Our Services
              </UButton>
            </div>
          </div>
          <div class="relative group">
            <div class="absolute -inset-4 bg-linear-to-tr from-(--brand-soft) to-transparent rounded-3xl -z-10 group-hover:opacity-100 transition-opacity"></div>
            <div class="aspect-4/3 sm:aspect-video rounded-2xl overflow-hidden shadow-2xl bg-neutral-100">
              <img 
                v-if="b.thumbnail" 
                :src="b.thumbnail" 
                :alt="businessName"
                class="w-full h-full object-cover"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div v-else class="w-full h-full flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-party-popper" class="size-24 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-neutral-50 py-12 border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
          <div v-for="stat in [{l:'Review Rating',v:b.review_rating+' / 5'},{l:'Open Status',v:'Available 24/7'},{l:'Location',v:city},{l:'Reviews',v:b.review_count}]" :key="stat.l">
            <p class="text-3xl font-bold text-neutral-900 mb-1">{{ stat.v }}</p>
            <p class="text-xs font-bold uppercase tracking-widest text-neutral-400">{{ stat.l }}</p>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="aspect-square rounded-2xl overflow-hidden shadow-lg">
                    <img v-if="galleryImages[1]" :src="galleryImages[1]" alt="Event Detail" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
                  <div class="aspect-3/4 rounded-2xl overflow-hidden shadow-lg bg-(--brand-soft)"></div>
                </div>
                <div class="space-y-4">
                  <div class="aspect-3/4 rounded-2xl overflow-hidden shadow-lg">
                    <img v-if="galleryImages[2]" :src="galleryImages[2]" alt="Creative Decor" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
                  <div class="aspect-square rounded-2xl overflow-hidden shadow-lg">
                     <img v-if="galleryImages[0]" :src="galleryImages[0]" alt="Business Thumbnail" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-4">About Us</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6 leading-tight">
                Creative Planning for Your Most Important Moments
              </h3>
              <p class="text-lg text-neutral-600 mb-8 leading-relaxed">
                Based in the heart of Islamabad, we bring a fresh, professional, and up-to-date aesthetic to every event. From intimate meetups to grand weddings and birthdays, our attention to detail and creative vision ensure your celebration is magical.
              </p>
              <ul class="space-y-4 mb-10">
                <li v-for="item in ['Timely Professional Service', 'Up-to-date Trend Aesthetic', 'Custom Floral Arrangements', 'Top-notch Customer Service']" :key="item" class="flex items-center gap-3 text-neutral-700">
                  <div class="bg-amber-100 p-1 rounded-full">
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" />
                  </div>
                  <span class="font-medium">{{ item }}</span>
                </li>
              </ul>
              <UButton :to="`tel:${primaryPhone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8">
                Connect with an Expert
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 sm:py-32 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-6">Comprehensive Event Management</h3>
            <p class="text-lg text-neutral-600">Tailored solutions for every occasion, backed by years of experience and a passion for perfection.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in [
              {t:'Wedding Planning', d:'Full-service planning from venue selection to thematic decor and floral arrangements.', i:'i-lucide-heart'},
              {t:'Birthday Parties', d:'Memorable and magical birthday designs tailored to your unique theme and vision.', i:'i-lucide-cake'},
              {t:'Decor & Floral', d:'Professional aesthetic decor services including bouquets, gajray, and trendy setups.', i:'i-lucide-flower-2'}
            ]" :key="service.t" class="bg-white p-8 rounded-2xl shadow-sm border border-neutral-100 hover:shadow-md transition-shadow group">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.i" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-neutral-900 mb-3">{{ service.t }}</h4>
              <p class="text-neutral-600 leading-relaxed">{{ service.d }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 sm:py-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
              <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Gallery</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-neutral-900">Captured Memories</h3>
            </div>
            <UButton variant="link" :to="b.link" target="_blank" class="text-(--brand-ink) font-bold p-0">
              View more on Google Maps
              <UIcon name="i-lucide-arrow-right" class="size-4 ml-2" />
            </UButton>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 sm:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="img" :class="idx === 0 ? 'col-span-2 row-span-2' : ''" class="rounded-2xl overflow-hidden aspect-square bg-neutral-100 shadow-sm">
              <img :src="img" alt="Gallery item" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" loading="lazy" referrerpolicy="no-referrer" @error="(e: any) => e.target.parentElement.style.display='none'" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 sm:py-32 bg-neutral-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-16 items-start">
            <div>
              <h2 class="text-xs font-bold uppercase tracking-widest text-amber-400 mb-4">Reviews</h2>
              <h3 class="text-4xl font-bold mb-6">Highly Rated by Our Clients</h3>
              <div class="flex items-center gap-4 mb-8">
                <span class="text-5xl font-extrabold text-amber-400">{{ b.review_rating }}</span>
                <div>
                  <div class="flex gap-1 text-amber-400 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <p class="text-sm text-neutral-400 font-medium">Based on {{ b.review_count }} verified reviews</p>
                </div>
              </div>
              <UButton :to="b.link" target="_blank" size="lg" class="bg-amber-400 hover:bg-amber-500 text-neutral-900 font-bold px-8">
                Write a Review
              </UButton>
            </div>
            
            <div class="lg:col-span-2 grid md:grid-cols-2 gap-6">
              <div v-for="review in b.user_reviews.slice(0, 4)" :key="review.review_id" class="bg-neutral-800 p-8 rounded-2xl border border-neutral-700/50">
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                  <div>
                    <p class="font-bold text-lg">{{ review.Name }}</p>
                    <div class="flex gap-0.5 text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                    </div>
                  </div>
                </div>
                <p class="text-neutral-300 leading-relaxed line-clamp-4 italic text-pretty">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-4">Find Us</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-neutral-900 mb-8">Location & Hours</h3>
              
              <div class="space-y-8 mb-12">
                <div class="flex gap-4">
                  <div class="size-12 shrink-0 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900 mb-1">Our Address</h4>
                    <p class="text-neutral-600 leading-relaxed">{{ fullAddress }}</p>
                    <a :href="directionsUrl" target="_blank" class="inline-block mt-2 text-sm font-bold text-(--brand-ink) hover:underline">Get Directions</a>
                  </div>
                </div>
                
                <div class="flex gap-4">
                  <div class="size-12 shrink-0 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="grow">
                    <h4 class="font-bold text-neutral-900 mb-4">Availability</h4>
                    <div class="space-y-2 max-w-sm">
                      <div v-for="(hours, day) in b.open_hours" :key="day" class="flex justify-between text-sm" :class="{'font-bold text-(--brand-ink)': isMounted && todayDay === day}">
                        <span class="text-neutral-500" :class="{'text-(--brand-ink)': todayDay === day}">{{ day }}</span>
                        <span class="text-neutral-900">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="p-8 bg-(--brand-soft) rounded-2xl">
                <h4 class="text-xl font-bold text-(--brand-ink) mb-2">Ready to plan?</h4>
                <p class="text-sm text-neutral-700 mb-6">Speak with our creative team directly today.</p>
                <UButton v-if="primaryPhone" :to="`tel:${primaryPhone}`" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" />
                  {{ primaryPhone }}
                </UButton>
              </div>
            </div>
            
            <div class="h-[400px] lg:h-full min-h-[500px] rounded-3xl overflow-hidden shadow-inner bg-neutral-100 border border-neutral-100">
              <iframe 
                v-if="b.latitude && b.longitude"
                :src="`https://www.google.com/maps/embed/v1/place?key=PLACEHOLDER_KEY&q=${b.latitude},${b.longitude}`"
                class="w-full h-full border-0"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map" class="size-16 text-neutral-200 mb-4" />
                <p class="text-neutral-400 font-medium">Interactive map is available at our Google profile</p>
                <UButton variant="link" :to="b.link" target="_blank" class="text-(--brand-ink) mt-2 font-bold">View on Google Maps</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 sm:py-32 bg-neutral-50">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-4">FAQ</h2>
            <h3 class="text-3xl sm:text-4xl font-bold text-neutral-900">Common Questions</h3>
          </div>
          
          <div class="space-y-4">
            <details v-for="faq in [
              {q: 'What types of events do you plan?', a: 'We specialize in wedding planning, birthday celebrations, corporate events, and intimate meetups in Islamabad.'},
              {q: 'Do you offer floral services?', a: 'Yes, we provide outstanding floral services including custom bouquets and gajray for all occasions.'},
              {q: 'What are your operating hours?', a: 'We are available 24 hours a day, 7 days a week to assist you with your planning needs.'},
              {q: 'Where are you located?', a: 'We are conveniently located in F-6 Markaz, Islamabad.'}
            ]" :key="faq.q" class="group bg-white rounded-xl border border-neutral-200 overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-neutral-900 hover:bg-neutral-50 transition-colors">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white pt-24 pb-12 sm:pb-24">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <h4 class="text-2xl font-bold mb-6 text-amber-400">{{ businessName }}</h4>
            <p class="text-neutral-400 text-lg mb-8 max-w-md leading-relaxed">
              Professional event planners in Islamabad bringing creative vision and up-to-date aesthetics to your special celebrations.
            </p>
            <div class="flex gap-4">
              <UButton v-if="primaryPhone" :to="`tel:${primaryPhone}`" variant="soft" class="bg-white/5 hover:bg-white/10 text-white border-0">
                <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                Call Us
              </UButton>
              <UButton :to="directionsUrl" target="_blank" variant="soft" class="bg-white/5 hover:bg-white/10 text-white border-0">
                <UIcon name="i-lucide-map-pin" class="size-4 mr-2" />
                Directions
              </UButton>
            </div>
          </div>
          
          <div>
            <h5 class="font-bold mb-6 uppercase tracking-widest text-xs text-neutral-500">Quick Links</h5>
            <nav class="flex flex-col gap-4">
              <a href="#about" class="text-neutral-400 hover:text-white transition-colors">About</a>
              <a href="#services" class="text-neutral-400 hover:text-white transition-colors">Services</a>
              <a href="#reviews" class="text-neutral-400 hover:text-white transition-colors">Reviews</a>
              <a href="#location" class="text-neutral-400 hover:text-white transition-colors">Contact</a>
            </nav>
          </div>
          
          <div>
            <h5 class="font-bold mb-6 uppercase tracking-widest text-xs text-neutral-500">Contact Details</h5>
            <p class="text-neutral-400 mb-4">{{ fullAddress }}</p>
            <p v-if="primaryPhone" class="text-neutral-200 font-bold">{{ primaryPhone }}</p>
          </div>
        </div>
        
        <div class="pt-8 border-t border-neutral-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-neutral-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
             <a :href="b.link" target="_blank" class="hover:text-white">Google Profile</a>
             <span class="opacity-20">|</span>
             <span>Photography Credits: Customer Reviews</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 bg-white/95 backdrop-blur-md border-t border-neutral-100 p-4 pb-[env(safe-area-inset-bottom,16px)] shadow-[0_-8px_30px_rgb(0,0,0,0.08)]">
      <div class="flex gap-3">
        <UButton 
          v-if="primaryPhone" 
          :to="`tel:${primaryPhone}`"
          block
          size="xl"
          class="grow bg-(--brand) hover:bg-(--brand-dark) text-white h-12 font-bold"
        >
          <UIcon name="i-lucide-phone" class="size-5 mr-2" />
          Call
        </UButton>
        <UButton 
          :to="directionsUrl"
          target="_blank"
          block
          size="xl"
          variant="outline"
          class="grow border-neutral-200 text-neutral-700 h-12 font-bold"
        >
          <UIcon name="i-lucide-map-pin" class="size-5 mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth focus transitions */
*:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Aspect ratio polyfills for older browsers if needed */
.aspect-4\/3 { aspect-ratio: 4 / 3; }
.aspect-video { aspect-ratio: 16 / 9; }
.aspect-square { aspect-ratio: 1 / 1; }
.aspect-3\/4 { aspect-ratio: 3 / 4; }
</style>
