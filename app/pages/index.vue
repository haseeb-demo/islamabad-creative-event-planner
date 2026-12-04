<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

// Business source data (verbatim values for fields used)
const business = {
  title: "Islamabad Creative Event Planner",
  category: "Wedding planner",
  categories: [
    "Wedding planner",
    "Event management company",
    "Event venue"
  ],
  address: "street 16, Markaz, F 6 Markaz F-6, Islamabad, 44220, Pakistan",
  complete_address: {
    borough: "F-6 Markaz F 6 Markaz F-6",
    street: "street 16, Markaz",
    city: "Islamabad",
    postal_code: "44220",
    state: "",
    country: "PK"
  },
  phone: "+92 311 8835640",
  plus_code: "P3JH+4G Islamabad, Pakistan",
  review_count: 56,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 1,
    "4": 2,
    "5": 53
  },
  latitude: 33.7303603,
  longitude: 73.0787922,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLc8v6dbvMmQIyWd3U8o_DyjP-DEKXhBvxi7OeuBzDVWtt7Jayyy6wU-_O_2JYd04b-n45WnJaOwL9jAzjILyDza1r6IwLdAyYp2NAqFxoHkVJuXGF3i3cxh98gaP4BQIFsPVjPCdQ=w408-h408-k-no",
  open_hours: {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        {
          name: "Wheelchair accessible parking lot",
          enabled: true
        }
      ]
    }
  ],
  place_id: "ChIJ-Rgz6FK_3zgReSNU1ePcPF0",
  link: "https://www.google.com/maps/place/Islamabad+Creative+Event+Planner/data=!4m7!3m6!1s0x38dfbf52e83318f9:0x5d3cdce3d5542379!8m2!3d33.7303603!4d73.0787922!16s%2Fg%2F11vm7j1m_q!19sChIJ-Rgz6FK_3zgReSNU1ePcPF0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "Rouhaan Niaz",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJCJ_FeZwj8mIZTOBkj3YpggKoUtJzBL-Mxp1d6tM_TwFntwA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Professional decor service provided in a timely manner. Aesthetic were up-to-date with the current trends and the customer service was top notch! Highly recommend for birthdays, events and short sweet meet ups! Extra gifts i.e bouquets, gajray can also be prepared by the vendor. Highly satisfying service",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdVUfJylIAbNPcJZ9-SPSV8L07Q7KAhE7j0d8kUdJunC_HogIkVM41ETraYdwz4nMTqdDTySS_fM_5fdJG7NVFrOxL6DMgpo60w6gBW3eGELc2qoRPgxfGOZuNY3cefI3iyPjFZ8w=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdIdunVMvCENtesznd-tI_8EmjZWnJI41iiSdpRl4FGt8mkN99CSlzz4ul3y_kHjiPuYorZY20frCez50XUGWpM1SVczobvgYU4m5Uq_r2lUG-R6k9QUqaciKMmtArT_RxG5IWL=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfTrxciIeQWcqOKGsx4bqb7_EipOW9CUqzIRkSYxrZQoDrZESaq0b7ZIdpNdWvoCAW3pT8MeoMessAt0VzQKi1DYLd7nbbPRxW4AeXmphUPyQzbUSZ7MIFlyRVhOPcmRMShiA_8Ow=k-no"
      ],
      published_at: "2024-09-14T17:26:43.662589Z",
      text_original: "Professional decor service provided in a timely manner. Aesthetic were up-to-date with the current trends and the customer service was top notch! Highly recommend for birthdays, events and short sweet meet ups! Extra gifts i.e bouquets, gajray can also be prepared by the vendor. Highly satisfying service"
    },
    {
      Name: "Rizwan Saqib",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU6nSJyLvjDkgmYUGjCWfLF0IkUj6KBUbQKZvZ7diajKKhzkvKnmA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I really appreciate Islamabad Creative Event enough for the incredible job they did with our birthday party design! From start to finish, their attention to detail and creativity transformed our vision into a truly memorable celebration. The decor was absolutely stunning and perfectly tailored to our theme, making the entire event feel magical. Their professionalism and dedication to excellence are unmatched. I wholeheartedly recommend Islamabad Creative Event to anyone looking to make their special occasions unforgettable. Thank you for making our day so extraordinary!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc8v6dbvMmQIyWd3U8o_DyjP-DEKXhBvxi7OeuBzDVWtt7Jayyy6wU-_O_2JYd04b-n45WnJaOwL9jAzjILyDza1r6IwLdAyYp2NAqFxoHkVJuXGF3i3cxh98gaP4BQIFsPVjPCdQ=k-no"
      ],
      published_at: "2024-08-16T14:46:42.643417Z",
      text_original: "I really appreciate Islamabad Creative Event enough for the incredible job they did with our birthday party design! From start to finish, their attention to detail and creativity transformed our vision into a truly memorable celebration. The decor was absolutely stunning and perfectly tailored to our theme, making the entire event feel magical. Their professionalism and dedication to excellence are unmatched. I wholeheartedly recommend Islamabad Creative Event to anyone looking to make their special occasions unforgettable. Thank you for making our day so extraordinary!"
    },
    {
      Name: "Syed Sulaman Bukhari",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWAMI6w-P1LI53i4x6oS_oVIQGRO_0A5pxZtcAYlgxtr9YpBRk=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent work, beautiful designing. Recommended for everyone.\nOutstanding floral services and throughout our event the team help us to create a memorable event for our guests.\nWill book another event soon next month. Thank you!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcrZ9uekyNJOZe_IFiXzVf5QMXfKs9XOqEPwoQQS5GBaHH_A_xA4fdNqUKp5BlzXpG3mVFtUvKFN9m_7d4iX04FDJwctLDMwtHOr0lmtCCcGWZEexKsM_JO8AxsukckYGk--Ag=k-no"
      ],
      published_at: "2024-07-20T22:14:39.558768Z",
      text_original: "Excellent work, beautiful designing. Recommended for everyone.\nOutstanding floral services and throughout our event the team help us to create a memorable event for our guests.\nWill book another event soon next month. Thank you!"
    },
    {
      Name: "Khan.nooralam Khan.nooralam",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIsYomJc41spOQlUato0S5cTZ0E5SkDxzdjzpuNOmXv4OkE8A=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Planning a birthday celebration can be both exciting and daunting, especially when you want every detail to be perfect. Fortunately, Creative Event Planner in Islamabad proved to be the ideal partner for turning my vision into reality. Here’s a detailed review of my experience with their services:\n\nInitial Consultation and Planning\nFrom the outset, Creative Event Planner demonstrated professionalism and a keen understanding of my requirements. The initial consultation was thorough, with the planner taking careful notes of my preferences, theme ideas, budget considerations, and specific requests. They were attentive to detail and offered insightful suggestions to enhance the event.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdMuambFifqwKwgpqdAtUAO7nvseEKKDZ9tgC6Xv34Xi1Cqyebg2yfFsbVVi8THka8xZKZc6D6LCrLzHng8B4wTURIWWkLtgGgpi1hMtAWDhVVOQiQZEYoz91J29InbfxRcC3w=k-no"
      ],
      published_at: "2024-07-10T04:37:57.035442Z",
      text_original: "Planning a birthday celebration can be both exciting and daunting, especially when you want every detail to be perfect. Fortunately, Creative Event Planner in Islamabad proved to be the ideal partner for turning my vision into reality. Here’s a detailed review of my experience with their services:\n\nInitial Consultation and Planning\nFrom the outset, Creative Event Planner demonstrated professionalism and a keen understanding of my requirements. The initial consultation was thorough, with the planner taking careful notes of my preferences, theme ideas, budget considerations, and specific requests. They were attentive to detail and offered insightful suggestions to enhance the event."
    },
    {
      Name: "Asna Sayeed Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK5vG-JuV7WjzSFEc5KNtAqeErgFTkB8u-l3JNBCL8goLsf6Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Highly professional and very skilled. They kept us informed throughout the process and made sure everything was done on time and to a high standard. The results were better than we expected.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdvvMPvIyD30yHECGiS8lmW8Ks7ehTrJLLjzoJMWnTj6iPmNxom71KlBIm7DMYuugBaG-Hg7QGDWfBkv4GQKTGoFm9aRCVRBTYjCvyZ0I5Q6V6LdzM1D9GiidSQpGah3bdr_pLF=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLe9H2QwMJV0uQYLJ2MasSt0Gx958lzTV6pNrPlpUUq63C4yQwNrZIixWJvW0P5nx16jWTXN9vEIQH_9RJneqltDtMsm1VZGED5Ys15CJvdeGsKJQeuZFkUAN0MdDpd8fmBXIlG2=k-no"
      ],
      published_at: "2024-09-04T10:35:45.51197Z",
      text_original: "Highly professional and very skilled. They kept us informed throughout the process and made sure everything was done on time and to a high standard. The results were better than we expected."
    }
  ]
}

// SEO & Metadata setup
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Top-rated wedding planner and event management company in F-6 Markaz, Islamabad. Rated ${business.review_rating} stars on Google across ${business.review_count} reviews. Decor, floral services, and event design.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Top-rated wedding planner and event management company in F-6 Markaz, Islamabad. Rated ${business.review_rating} stars on Google across ${business.review_count} reviews. Decor, floral services, and event design.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in Islamabad`,
  twitterDescription: `Top-rated wedding planner and event management company in F-6 Markaz, Islamabad. Rated ${business.review_rating} stars on Google across ${business.review_count} reviews.`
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
    name: business.title,
    category: business.category,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// Cleaned Address & Links
const cleanedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    'F-6 Markaz',
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

const phoneDigits = computed(() => business.phone.replace(/[^\d+]/g, ''))
const telLink = computed(() => `tel:${phoneDigits.value}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)
const mapEmbedSrc = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

// Enabled Attributes
const enabledAttributes = computed(() => {
  const list: string[] = []
  business.about.forEach(group => {
    group.options.forEach(opt => {
      if (opt.enabled) {
        list.push(opt.name)
      }
    })
  })
  return list
})

// Gallery Images extraction & deduplication
interface GalleryItem {
  url: string
  alt: string
  author: string
}

const galleryImages = computed<GalleryItem[]>(() => {
  const items: GalleryItem[] = []
  const seen = new Set<string>()

  if (business.thumbnail) {
    seen.add(business.thumbnail)
    items.push({
      url: business.thumbnail,
      alt: `${business.title} – ${business.category}`,
      author: business.title
    })
  }

  business.user_reviews.forEach(rev => {
    if (rev.Images && rev.Images.length > 0) {
      rev.Images.forEach((imgUrl) => {
        if (imgUrl && !seen.has(imgUrl)) {
          seen.add(imgUrl)
          items.push({
            url: imgUrl,
            alt: `Event decor & styling shared by ${rev.Name} in a Google review`,
            author: rev.Name
          })
        }
      })
    }
  })

  return items.slice(0, 8)
})

// Star calculation helper
const getStarWidthPercentage = (rating: number) => {
  const percentage = (rating / 5) * 100
  return `${Math.min(Math.max(percentage, 0), 100)}%`
}

// Format published date
const formatDate = (isoString?: string) => {
  if (!isoString) return ''
  try {
    const d = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

// Review expansion state
const expandedReviews = ref<Record<number, boolean>>({})
const toggleReviewExpand = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

// Image broken handler tracking
const brokenImages = ref<Record<string, boolean>>({})
const handleImageError = (url: string) => {
  brokenImages.value[url] = true
}

// Navigation links
const navItems = computed(() => [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Gallery', href: '#gallery' },
  { name: 'Why Us', href: '#why-us' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Location', href: '#location' }
])

// Mobile Menu state & accessibility
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// SSR Hydration Safety for Timezone & Mounted highlight
const isMounted = ref(false)
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', handleKeydown)
  try {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'Long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    todayWeekday.value = null
  }
})

// Current year for footer
const currentYear = new Date().getFullYear()

// Primary offerings derived from Tier 1 & Tier 2 facts
const servicesList = [
  {
    title: "Wedding Design & Stage Decor",
    description: "Tailored wedding themes, stage backdrops, aesthetic lighting, and floral styling customized for your special day.",
    icon: "i-lucide-sparkles"
  },
  {
    title: "Birthday Party & Celebration Design",
    description: "Complete birthday planning and themed decor created with precision and care to make milestone celebrations memorable.",
    icon: "i-lucide-heart"
  },
  {
    title: "Floral Styling, Bouquets & Gajray",
    description: "Fresh floral arrangements, handcrafted bridal bouquets, traditional gajray, and decorative venue florals.",
    icon: "i-lucide-flower-2"
  },
  {
    title: "Event Management & Coordination",
    description: "Timely setup, professional customer service, and full event execution for gatherings and special meetups in Islamabad.",
    icon: "i-lucide-calendar"
  }
]

// Why Choose Us points backed by Tier 1/2 reviews
const valueProps = [
  {
    title: "Up-to-Date Modern Aesthetics",
    description: "Client reviews highlight decor that stays aligned with current trends, bringing fresh creativity to every event.",
    quote: "Aesthetic were up-to-date with the current trends and the customer service was top notch!",
    author: "Rouhaan Niaz"
  },
  {
    title: "Timely & Professional Execution",
    description: "Consistent praise for punctual setup, clear communication, and delivering results above client expectations.",
    quote: "They kept us informed throughout the process and made sure everything was done on time.",
    author: "Asna Sayeed Khan"
  },
  {
    title: "Tailored Floral & Custom Gifts",
    description: "Specialized floral setups alongside customized extra items such as fresh flower bouquets and traditional gajray.",
    quote: "Outstanding floral services and throughout our event the team help us to create a memorable event.",
    author: "Syed Sulaman Bukhari"
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-rose-900 selection:text-white"
    :style="{
      '--brand': '#9f1239',
      '--brand-dark': '#881337',
      '--brand-soft': '#fff1f2',
      '--brand-ink': '#9f1239'
    }"
  >
    <!-- Skip to main content link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 px-4 py-2 bg-rose-900 text-white rounded-md shadow-md focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-rose-900"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-stone-200 shadow-xs transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#" class="group flex items-center gap-3 focus:outline-hidden focus:ring-2 focus:ring-rose-900 focus:ring-offset-2 rounded-sm">
          <div class="size-10 rounded-full bg-(--brand-soft) border border-rose-200 flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-sparkles" class="size-5 text-(--brand-ink)" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-lg leading-tight tracking-tight text-stone-900 group-hover:text-(--brand-ink) transition-colors">
              {{ business.title }}
            </span>
            <span class="text-xs text-stone-500 font-medium">F-6 Markaz, Islamabad</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center space-x-1 lg:space-x-2" aria-label="Main Navigation">
          <a 
            v-for="item in navItems" 
            :key="item.href"
            :href="item.href"
            class="px-3 py-2 text-sm font-medium text-stone-600 hover:text-stone-900 hover:bg-stone-100/80 rounded-md transition-colors focus:outline-hidden focus:ring-2 focus:ring-rose-900"
          >
            {{ item.name }}
          </a>
        </nav>

        <!-- Desktop Action Button -->
        <div class="hidden md:flex items-center space-x-3">
          <a
            :href="telLink"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all hover:shadow-md focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-rose-900 active:scale-[0.98]"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2.5 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-rose-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <div class="space-y-1">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-700 hover:bg-stone-100 hover:text-stone-900 transition-colors"
            @click="closeMobileMenu"
          >
            {{ item.name }}
          </a>
        </div>
        <div class="pt-2 border-t border-stone-100 flex flex-col gap-2">
          <a
            :href="telLink"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-lg text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-lg text-base font-semibold text-stone-700 bg-stone-100 hover:bg-stone-200"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-white py-12 md:py-20 lg:py-24 border-b border-stone-200 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) border border-rose-200 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-sparkles" class="size-3.5 shrink-0" aria-hidden="true" />
                <span>Premier Event Planning & Decor in Islamabad</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 leading-[1.12]">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl leading-relaxed text-pretty">
                Crafting memorable wedding stages, birthday celebrations, and floral styling in F-6 Markaz, Islamabad. Professional decor tailored with modern trends and dedicated client service.
              </p>

              <!-- Rating Badge -->
              <div class="flex flex-wrap items-center gap-4 py-1">
                <div class="flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-stone-100 border border-stone-200/80">
                  <span class="text-base font-bold text-stone-900">{{ business.review_rating }}</span>
                  <div class="flex items-center text-amber-500" aria-label="Rating: 4.9 out of 5 stars">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                  </div>
                  <span class="text-xs text-stone-500 font-medium">({{ business.review_count }} Google Reviews)</span>
                </div>

                <div class="flex items-center gap-2 text-xs text-stone-600 font-medium">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" aria-hidden="true" />
                  <span>50+ 5-Star Rated Customer Experiences</span>
                </div>
              </div>

              <!-- Hero Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-rose-900 active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300/70 transition-all focus:outline-hidden focus:ring-2 focus:ring-stone-400 active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-stone-600 shrink-0" aria-hidden="true" />
                  <span>Get Directions (F-6 Markaz)</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Display -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-2xl bg-linear-to-tr from-rose-200/50 to-amber-100/50 blur-xl opacity-70"></div>
                <div class="relative rounded-2xl border border-stone-200 bg-white p-3 shadow-xl overflow-hidden">
                  <div class="aspect-4/3 rounded-xl overflow-hidden bg-stone-100 relative">
                    <img
                      v-if="business.thumbnail && !brokenImages[business.thumbnail]"
                      :src="business.thumbnail"
                      :alt="`${business.title} – ${business.category}`"
                      width="600"
                      height="450"
                      fetchpriority="high"
                      loading="eager"
                      decoding="async"
                      class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-500"
                      @error="handleImageError(business.thumbnail)"
                    />
                    <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-stone-100">
                      <UIcon name="i-lucide-sparkles" class="size-12 text-stone-400 mb-2" />
                      <span class="text-sm text-stone-600 font-medium">{{ business.title }}</span>
                    </div>
                  </div>
                  <div class="p-4 flex items-center justify-between text-xs text-stone-600 border-t border-stone-100 mt-2">
                    <div class="flex items-center gap-1.5">
                      <UIcon name="i-lucide-map-pin" class="size-3.5 text-stone-500" />
                      <span>F-6 Markaz, Islamabad</span>
                    </div>
                    <div class="flex items-center gap-1.5 font-medium text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-full">
                      <UIcon name="i-lucide-clock" class="size-3.5" />
                      <span>Open 24 Hours</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-900 text-white py-6 border-b border-stone-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 divide-y md:divide-y-0 md:divide-x divide-stone-800 text-center md:text-left">
            
            <div class="flex items-center justify-center md:justify-start gap-3 pt-2 md:pt-0">
              <div class="p-2.5 rounded-lg bg-stone-800 text-amber-400 shrink-0">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
              </div>
              <div>
                <div class="text-xl font-bold">{{ business.review_rating }} / 5.0</div>
                <div class="text-xs text-stone-400">{{ business.review_count }} Verified Google Reviews</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3 pt-4 md:pt-0 md:pl-6">
              <div class="p-2.5 rounded-lg bg-stone-800 text-rose-400 shrink-0">
                <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-base font-bold text-stone-100">Wedding & Event Planner</div>
                <div class="text-xs text-stone-400">Decor & Floral Specialist</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3 pt-4 md:pt-0 md:pl-6">
              <div class="p-2.5 rounded-lg bg-stone-800 text-emerald-400 shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-base font-bold text-stone-100">
                  <span v-if="isMounted">Open 24 Hours Daily</span>
                  <span v-else>Always Available</span>
                </div>
                <div class="text-xs text-stone-400">Mon – Sun Operations</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3 pt-4 md:pt-0 md:pl-6">
              <div class="p-2.5 rounded-lg bg-stone-800 text-sky-400 shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-base font-bold text-stone-100">F-6 Markaz</div>
                <div class="text-xs text-stone-400">Islamabad, Pakistan</div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 md:py-24 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
                <span>About Our Services</span>
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 leading-tight">
                Dedicated Event Planning & Custom Decor in Islamabad
              </h2>

              <p class="text-stone-600 text-base sm:text-lg leading-relaxed">
                Islamabad Creative Event Planner provides professional decor services tailored for weddings, birthday parties, stage designs, and special events. Located in F-6 Markaz, our team handles planning and execution with attentive customer service and up-to-date aesthetics.
              </p>

              <p class="text-stone-600 text-base leading-relaxed">
                From fresh floral styling and bridal bouquets to handcrafted gajray and custom theme setups, we work closely with clients to deliver detailed and memorable celebrations.
              </p>

              <!-- Attributes List -->
              <div v-if="enabledAttributes.length > 0" class="pt-2">
                <h3 class="text-sm font-bold text-stone-900 uppercase tracking-wider mb-3">Facility & Accessibility</h3>
                <ul class="space-y-2">
                  <li v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-2.5 text-sm text-stone-700">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" aria-hidden="true" />
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>

              <div class="pt-4 flex items-center gap-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
                  <span>Contact Event Planner</span>
                </a>
              </div>
            </div>

            <!-- About Image / Feature Visual -->
            <div class="lg:col-span-6">
              <div class="bg-stone-100 rounded-2xl p-6 border border-stone-200 space-y-4">
                <div class="aspect-16/10 rounded-xl overflow-hidden bg-stone-200 relative">
                  <img
                    v-if="galleryImages[0] && !brokenImages[galleryImages[0].url]"
                    :src="galleryImages[0].url"
                    :alt="galleryImages[0].alt"
                    width="600"
                    height="375"
                    loading="lazy"
                    decoding="async"
                    class="w-full h-full object-cover"
                    @error="handleImageError(galleryImages[0].url)"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center p-6 text-stone-400">
                    <UIcon name="i-lucide-sparkles" class="size-16" />
                  </div>
                </div>

                <div class="grid grid-cols-2 gap-4">
                  <div class="bg-white p-4 rounded-xl border border-stone-200">
                    <div class="text-2xl font-bold text-stone-900 font-serif">53+</div>
                    <div class="text-xs text-stone-500 font-medium">5-Star Customer Reviews</div>
                  </div>
                  <div class="bg-white p-4 rounded-xl border border-stone-200">
                    <div class="text-2xl font-bold text-stone-900 font-serif">24/7</div>
                    <div class="text-xs text-stone-500 font-medium">Continuous Availability</div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 md:py-24 bg-stone-100/70 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
              <span>Our Services</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Event Management & Decor Offerings
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Customized event setup and decor services for weddings, birthday parties, and gatherings in Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-6 lg:gap-8">
            <div
              v-for="service in servicesList"
              :key="service.title"
              class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 font-serif">{{ service.title }}</h3>
                <p class="text-stone-600 text-sm sm:text-base leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Islamabad Service</span>
                <a
                  :href="telLink"
                  class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>Inquire Now</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" v-if="galleryImages.length >= 3" class="py-16 md:py-24 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-xs font-semibold text-(--brand-ink) mb-3">
                <span>Event Showcase</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
                Photos Shared by Clients
              </h2>
              <p class="text-stone-600 text-base mt-2">
                Real customer images shared in Google reviews highlighting decor setups and floral work.
              </p>
            </div>
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline shrink-0"
            >
              <span>View all photos on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>

          <!-- Responsive Image Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <template v-for="(img, idx) in galleryImages" :key="img.url">
              <div 
                v-if="!brokenImages[img.url]"
                class="group relative aspect-4/3 rounded-xl overflow-hidden bg-stone-100 border border-stone-200 shadow-xs"
              >
                <img
                  :src="img.url"
                  :alt="img.alt"
                  width="400"
                  height="300"
                  loading="lazy"
                  decoding="async"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                  @error="handleImageError(img.url)"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/70 via-black/20 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                  <span class="text-xs text-white font-medium">Shared by {{ img.author }}</span>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 md:py-24 bg-stone-900 text-white border-b border-stone-800 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-stone-800 text-xs font-semibold text-rose-300">
              <span>Why Clients Recommend Us</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-100">
              Proven Excellence in Event Planning
            </h2>
            <p class="text-stone-400 text-base sm:text-lg">
              Attributed feedback from verified client reviews on Google.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="prop in valueProps"
              :key="prop.title"
              class="bg-stone-800/80 p-8 rounded-2xl border border-stone-700/70 flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="size-10 rounded-lg bg-stone-700 text-amber-400 flex items-center justify-center">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-stone-100 font-serif">{{ prop.title }}</h3>
                <p class="text-stone-300 text-sm leading-relaxed">
                  {{ prop.description }}
                </p>
              </div>

              <div class="pt-4 border-t border-stone-700/50 space-y-2">
                <blockquote class="text-xs italic text-stone-400">
                  "{{ prop.quote }}"
                </blockquote>
                <div class="text-xs font-semibold text-rose-300">— {{ prop.author }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 md:py-24 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
              <span>Client Reviews</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Selected Guest Feedback
            </h2>
            <p class="text-stone-600 text-base">
              Real review experiences posted by clients on Google Maps.
            </p>
          </div>

          <!-- Overall Rating & Breakdown -->
          <div class="bg-stone-50 border border-stone-200 rounded-2xl p-6 sm:p-8 mb-12 max-w-4xl mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
              
              <!-- Left: Big Rating Number -->
              <div class="md:col-span-5 text-center md:text-left space-y-2 md:border-r border-stone-200 md:pr-8">
                <div class="text-5xl font-bold text-stone-900 font-serif">{{ business.review_rating }}</div>
                <div class="flex items-center justify-center md:justify-start gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <div class="text-sm font-semibold text-stone-700">Overall Google Rating</div>
                <div class="text-xs text-stone-500">Based on {{ business.review_count }} verified reviews</div>
              </div>

              <!-- Right: Distribution Bars -->
              <div class="md:col-span-7 space-y-2">
                <div v-for="ratingVal in [5, 4, 3, 2, 1]" :key="ratingVal" class="flex items-center gap-3 text-xs">
                  <span class="w-12 font-medium text-stone-600 flex items-center gap-1">
                    <span>{{ ratingVal }}</span>
                    <UIcon name="i-lucide-star" class="size-3 text-amber-500 fill-amber-500" />
                  </span>
                  <div class="flex-1 h-2.5 bg-stone-200 rounded-full overflow-hidden">
                    <div 
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: getStarWidthPercentage(business.reviews_per_rating[ratingVal as keyof typeof business.reviews_per_rating] || 0) }"
                    ></div>
                  </div>
                  <span class="w-8 text-right font-medium text-stone-500">
                    {{ business.reviews_per_rating[ratingVal as keyof typeof business.reviews_per_rating] || 0 }}
                  </span>
                </div>
              </div>

            </div>
          </div>

          <!-- Review Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-12">
            <div
              v-for="(review, index) in business.user_reviews"
              :key="review.published_at || index"
              class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- User Profile & Rating -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture && !brokenImages[review.ProfilePicture]"
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      class="size-10 rounded-full object-cover border border-stone-200"
                      @error="handleImageError(review.ProfilePicture)"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ review.Name.charAt(0) }}
                    </div>
                    <div>
                      <div class="text-sm font-bold text-stone-900 leading-snug">{{ review.Name }}</div>
                      <div class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>

                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                  </div>
                </div>

                <!-- Review Text with Expansion -->
                <div class="text-sm text-stone-700 leading-relaxed whitespace-pre-line">
                  <p :class="{ 'line-clamp-4': !expandedReviews[index] }">
                    {{ review.text_original }}
                  </p>
                  <button
                    v-if="review.text_original.length > 200"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden"
                    @click="toggleReviewExpand(index)"
                  >
                    {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <div class="pt-3 border-t border-stone-100 flex items-center justify-between text-xs text-stone-400">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600" />
              </div>
            </div>
          </div>

          <!-- Read all reviews link -->
          <div class="text-center">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl border border-stone-300 text-sm font-semibold text-stone-700 hover:bg-stone-100 transition-colors"
            >
              <span>Read all {{ business.review_count }} reviews on Google</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 md:py-24 bg-stone-50 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
              <span>Operating Hours</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Hours of Operation
            </h2>
            <p class="text-stone-600 text-base">
              Islamabad Creative Event Planner is accessible around the clock for client inquiries and event coordination.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200 shadow-xs overflow-hidden">
            <div class="p-6 sm:p-8 space-y-4">
              <div class="flex items-center justify-between border-b border-stone-100 pb-4">
                <div class="flex items-center gap-2 text-stone-900 font-semibold">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  <span>Weekly Schedule</span>
                </div>
                <div v-if="isMounted && todayWeekday" class="text-xs font-bold px-3 py-1 rounded-full bg-emerald-100 text-emerald-800">
                  Today is {{ todayWeekday }}
                </div>
              </div>

              <div class="divide-y divide-stone-100">
                <div
                  v-for="(ranges, day) in business.open_hours"
                  :key="day"
                  class="py-3.5 flex items-center justify-between text-sm transition-colors px-2 rounded-lg"
                  :class="[
                    isMounted && todayWeekday === day 
                      ? 'bg-(--brand-soft) font-bold text-stone-900' 
                      : 'text-stone-700 hover:bg-stone-50'
                  ]"
                >
                  <span class="flex items-center gap-2">
                    <span>{{ day }}</span>
                    <span v-if="isMounted && todayWeekday === day" class="text-xs px-2 py-0.5 rounded-md bg-(--brand-ink) text-white font-medium">
                      Today
                    </span>
                  </span>
                  <div class="font-mono text-xs sm:text-sm font-semibold text-emerald-700">
                    {{ ranges.join(', ') }}
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-stone-100 px-6 py-4 border-t border-stone-200 text-xs text-stone-600 text-center">
              Timezone: {{ business.timezone }} · For urgent inquiries, call <a :href="telLink" class="font-bold underline text-stone-900">{{ business.phone }}</a>
            </div>
          </div>

        </div>
      </section>

      <!-- Visit Us / Map Section -->
      <section id="location" class="py-16 md:py-24 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-xs font-semibold text-(--brand-ink)">
                <span>Location & Visit</span>
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
                Visit Our Office in Islamabad
              </h2>

              <p class="text-stone-600 text-base leading-relaxed">
                Located in F-6 Markaz, we welcome clients for event consultations, decor planning, and floral design discussions.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="text-xs font-bold text-stone-500 uppercase tracking-wider">Address</div>
                    <div class="text-sm font-medium text-stone-900 mt-0.5">{{ cleanedAddress }}</div>
                    <div class="text-xs text-stone-500 mt-1">Plus Code: {{ business.plus_code }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <div class="text-xs font-bold text-stone-500 uppercase tracking-wider">Direct Phone</div>
                    <a :href="telLink" class="text-sm font-semibold text-stone-900 hover:text-(--brand-ink) underline mt-0.5 block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-2 flex flex-col sm:flex-row gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="bg-stone-100 rounded-2xl border border-stone-200 overflow-hidden shadow-md">
                <div class="aspect-16/11 w-full relative">
                  <iframe
                    :src="mapEmbedSrc"
                    width="100%"
                    height="100%"
                    style="border:0;"
                    allowfullscreen
                    loading="lazy"
                    referrerpolicy="no-referrer-when-downgrade"
                    :title="`Map showing ${business.title}`"
                    class="w-full h-full"
                  ></iframe>
                </div>
                <div class="p-4 bg-white border-t border-stone-200 flex items-center justify-between text-xs text-stone-600">
                  <span>Coordinates: {{ business.latitude }}, {{ business.longitude }}</span>
                  <a :href="business.link" target="_blank" rel="noopener noreferrer" class="font-semibold text-(--brand-ink) hover:underline flex items-center gap-1">
                    <span>View Listing</span>
                    <UIcon name="i-lucide-external-link" class="size-3.5" />
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Banner Section -->
      <section class="py-16 md:py-20 bg-linear-to-br from-stone-900 via-rose-950 to-stone-900 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <div class="size-12 rounded-full bg-rose-900/40 border border-rose-700/50 flex items-center justify-center mx-auto text-rose-300">
            <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
          </div>

          <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold leading-tight">
            Ready to Plan Your Next Event?
          </h2>

          <p class="text-stone-300 text-base sm:text-lg max-w-2xl mx-auto leading-relaxed">
            Contact Islamabad Creative Event Planner today to discuss stage decor, birthday setups, and custom floral arrangements in F-6 Markaz.
          </p>

          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              :href="telLink"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold text-stone-900 bg-white hover:bg-stone-100 shadow-lg transition-all"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-rose-900" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>

            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold text-white bg-rose-900/60 hover:bg-rose-900 border border-rose-700/60 transition-all"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-950 text-stone-400 py-12 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-stone-800">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-full bg-rose-900/40 border border-rose-800 flex items-center justify-center text-rose-300">
                <UIcon name="i-lucide-sparkles" class="size-4" aria-hidden="true" />
              </div>
              <span class="font-serif font-bold text-lg text-stone-100">{{ business.title }}</span>
            </div>
            <p class="text-xs text-stone-400 leading-relaxed max-w-sm">
              Wedding planner, event management company, and floral styling vendor located in F-6 Markaz, Islamabad, Pakistan.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <div class="text-xs font-bold uppercase tracking-wider text-stone-200">Quick Links</div>
            <ul class="space-y-2 text-xs">
              <li v-for="item in navItems" :key="item.href">
                <a :href="item.href" class="hover:text-white transition-colors">{{ item.name }}</a>
              </li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-3">
            <div class="text-xs font-bold uppercase tracking-wider text-stone-200">Contact & Hours</div>
            <div class="text-xs space-y-1.5">
              <div>{{ cleanedAddress }}</div>
              <div>Phone: <a :href="telLink" class="text-stone-200 hover:underline">{{ business.phone }}</a></div>
              <div class="text-emerald-400 font-medium pt-1">Open 24 Hours Daily</div>
            </div>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <div>
            &copy; {{ currentYear }} {{ business.title }}. All rights reserved.
          </div>
          <div class="flex items-center gap-4">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-stone-300">Google Maps Listing</a>
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-stone-300">Get Directions</a>
          </div>
        </div>

      </div>
    </footer>
  </div>
</template>
