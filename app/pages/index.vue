<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Mirha Event's Management",
  category: "Event planner",
  phone: "+92 344 8909118",
  review_count: 32,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 32 },
  latitude: 33.6206526,
  longitude: 73.0862337,
  place_id: "ChIJIcOYxez91WURMtwQqQSTMWY",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdyEi5DZHQzSJeYsI-qV0G-fN_kh48lyvxDQ3JHSc9n2ts5cqtHAFmeLbCegaT_KlgImlx5GFA8LMU7IM0Ccgkx2VKSa_gb17HJN29yj_gOuLv7sbO4Hp6T5H4qg_i528ntOJ7UtL51RnZX=w1200-k-no",
  user_reviews: [
    { Name: "Shazia Rasheed", ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK8LT3jZV7D5OM8Uh81otX1WxG_wsm97zFQgq7GvSwoRayKqg=s120-c-rp-mo-br100", Rating: 5, Description: "It was a good experience.. very creative and upto date services.. prices and rates are highly affordable..loved it", published_at: "2026-11-20T18:31:37.83672Z" },
    { Name: "syed umair shah", ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX0Oc4SH0IBuExyAzZy_PYsbhTNEpywyhF_qsO-XcaWetT0wESp=s120-c-rp-mo-br100", Rating: 5, Description: "We had such a wonderful experience with their event management team! They made the birthday celebration truly special and memorable for us. From the beautiful decorations to the perfect arrangements, everything was exactly how we wanted it. The team was so friendly, helpful, and dedicated, making sure every little detail was taken care of. We genuinely enjoyed every moment without having to worry about anything. Thank you for making our special day so beautiful! Highly recommended to anyone looking to make their celebrations unforgettable. ❤️🎂", published_at: "2026-11-25T16:53:28.198692Z" },
    { Name: "Zain ali Ali", ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKBIn5XbhenCaXNnc0630s-X9dlcDcdKpybF6QjIfT7CygX7A=s120-c-rp-mo-br100", Rating: 5, Description: "We had an absolutely wonderful experience with their event management services for our Nikah ceremony. Everything was arranged beautifully, from the decorations and seating arrangements to the overall event setup. The team was highly professional, cooperative, and attentive to every little detail. They made our special day truly memorable and stress-free. Highly recommended to anyone looking for elegant and well-organized event arrangements. ❤️", published_at: "2026-11-25T16:56:25.499057Z" }
  ]
}

const theme = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

useSeoMeta({
  title: `${business.title} | Event Planner`,
  description: `Professional event planning services by Mirha Event's Management. Creative, dedicated team making your celebrations special and memorable. Rated 5.0/5.0.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="theme">
    <a href="#main" class="sr-only">Skip to content</a>
    
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <span class="font-bold text-xl">{{ business.title }}</span>
        
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.name }}</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-colors">Call Now</a>
        </div>

        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t border-stone-100 bg-white p-6 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">{{ link.name }}</a>
        <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="block text-center py-3 rounded-full bg-(--brand) text-white font-semibold">Call Now</a>
      </div>
    </header>

    <main id="main">
      <section class="relative pt-16 pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
          <div class="space-y-6">
            <h1 class="text-5xl md:text-6xl font-bold tracking-tight text-balance">Creating Memorable Events & Celebrations</h1>
            <p class="text-lg text-stone-600 max-w-lg">Professional event planning services in your neighborhood. From intimate ceremonies to birthday milestones, we handle every detail so you can enjoy every moment.</p>
            <div class="flex items-center gap-4 pt-4">
              <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="px-8 py-4 rounded-full bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors">Call {{ business.phone }}</a>
              <div class="flex items-center gap-1.5 font-semibold">
                <UIcon name="i-lucide-star" class="text-amber-400 size-5" />
                <span>{{ business.review_rating }}.0</span>
                <span class="text-stone-400 font-normal">({{ business.review_count }} reviews)</span>
              </div>
            </div>
          </div>
          <div class="relative aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl">
            <img :src="business.thumbnail" alt="Event setup" class="absolute inset-0 size-full object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="about" class="py-24 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-6 text-center space-y-8">
          <h2 class="text-3xl font-bold">About Our Management</h2>
          <p class="text-xl text-stone-700 leading-relaxed text-balance">
            At Mirha Event's Management, we pride ourselves on delivering creative, up-to-date services. Reviewers consistently highlight our professional staff, cooperative approach, and attention to detail that ensures your special occasions like Nikah ceremonies and birthday parties are stress-free and elegant.
          </p>
        </div>
      </section>

      <section id="reviews" class="py-24 max-w-7xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.user_reviews" :key="review.Name" class="p-8 rounded-3xl bg-white border border-stone-200 shadow-sm space-y-4">
            <div class="flex items-center gap-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold">{{ review.Name }}</p>
                <div class="flex">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="text-amber-400 size-4" />
                </div>
              </div>
            </div>
            <p class="text-stone-600 leading-relaxed whitespace-pre-line text-pretty line-clamp-4">{{ review.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 bg-stone-900 text-stone-200">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-16 items-center">
          <div class="space-y-6">
            <h2 class="text-4xl font-bold text-white">Let's Plan Your Day</h2>
            <p class="text-stone-400">Ready to organize your next celebration? Get in touch with us to discuss your requirements and let our creative team handle the rest.</p>
            <div class="flex flex-col gap-4 pt-4">
              <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="flex items-center gap-3 text-lg hover:text-white transition-colors">
                <UIcon name="i-lucide-phone" /> {{ business.phone }}
              </a>
            </div>
          </div>
          <div class="rounded-3xl overflow-hidden shadow-2xl h-80">
            <iframe
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
              class="size-full"
              loading="lazy"
              title="Location map"
              referrerpolicy="no-referrer-when-downgrade"
            />
          </div>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t border-stone-200 text-center text-sm text-stone-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
