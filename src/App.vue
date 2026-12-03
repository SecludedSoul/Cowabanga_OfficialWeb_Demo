<script setup lang="ts">
import { computed, onMounted, onUnmounted, reactive, ref } from 'vue';

interface MenuSlide {
  id: string;
  category: string;
  name: string;
  description: string;
  imageUrl: string;
  imageAlt: string;
}

const BRAND_ASSETS = {
  logoUrl:
    'https://lh3.googleusercontent.com/aida/ALJJyrCikQAwG6D51c2UgxBjjq7lTB30Q8ZJWcqDlUSaPfEy4rWEWNx5g3Ar-5I_3NxURUxyaUrZHzriJEZAAoJcSWa52NjQ6SyOn3Sv771OoWhgk4aADO0S67GJtVOmhEv_KfS34Yxb5SF4nZIEYgAW5ehuDoPhOzFqPh1pSUKxrAehvjO2brrO3hhdTEO2uhyLyfFMR1MQdPAbm0l34ky3Ru3MCiMz7BdQrbPstEe0ZSjxkWcDwd_vXfx1tQ',
  heroImageUrl:
    'https://lh3.googleusercontent.com/aida/ALJJyrCrmWocLm5Gn8OF1FHwB04S-MVA7aa1JXh7wYSQn8DFbsN2y45xzeFfsHHPY3gYSOHYCsbkhkv8CB_I48FRxvzr1ErDVQ00Vx_0W7Vg7Bjh6ZH0bkw-qFKI2UtUqwRJnunYPhiD6qJgzPnk9A_SUDvqUwVW882tlQ3SG8Q_zW5TPgYUi3cP_cpx29QL4hF-ekfQLexUYKfS2f5Fa28Tg-5NpI1vpknQatrJedtQt4zCkT_NFa7bHkWxNXQ7Cw',
  storyImageUrl:
    'https://lh3.googleusercontent.com/aida/ALJJyrBoUn6NVbgmF2xo4I9mTH8_HUpHoHGQerd_onx92gyzB3mdZbvvu0pyERYKIW8BOxuOlZ8W4lIn1dOVyJnUQjmq2zHfaFn5hsB0prqIDfYHUOe6ufpQAa8NSB9J6LeJqu9py0zmFiJ43M42t4I6m5gCUQlwbl5sB1PN6rMXZLzZf5Uc2tYhif01cvG6lxlw_aTEC125yP1iI_Uzmbh7Q5iszknvjj0-GPXz6ErhHTBb9cz1dGXv4N6QGgI',
  mapInfographicUrl:
    'https://lh3.googleusercontent.com/aida/ALJJyrDcei1wsDm-jYmnERHYZOKR0s8VtGIJe7rBTXpoYZGBilsHQa8lm9w9swvzQrcRv4FV2uryysBaz1tcde_nMrrcbPpJOJxwEn0xe6Gc8g35A92Bmj33T3LIOc9kgz2Y2niUaN0ZjdfoGcHQLyuDbZFIkPk_qiuN04zMNEQN6Akq_JoT7eMg5EHMzEfmsGEtPjUBSZfPeJTClVKyVqA3rN6KoHlzfLNOnwQOMRzoFXTyZx13AsHNSw9zh8AKGGd1n3Q_fw',
};

const NAV_LINKS = [
  { label: 'Our Story', href: '#story' },
  { label: 'Menu & Ingredients', href: '#menu' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' },
];

const CRAFT_METRICS = [
  { value: '72H', label: 'Rest Dough' },
  { value: '350°C', label: 'Oven Baked' },
  { value: '9–12"', label: 'Artisan Pies' },
];

const MENU_SLIDES: MenuSlide[] = [
  {
    id: 'margherita',
    category: 'Italian Classic',
    name: 'Margherita',
    description:
      'Fragrant, rich, and refreshing—layering rich marinara and sweet sun-dried tomato puree with stretchy mozzarella, creamy Fior di Latte, and savory Parmigiano Reggiano. Finished with fresh basil, extra virgin olive oil, and a touch of herby jalapeño pesto for a subtle spicy kick.',
    imageUrl:
      'https://lh3.googleusercontent.com/aida/ALJJyrCFSnyUf86hDFAzRKqJaeSeZwWqQHHInefQmBuDCH5aFJD5FWyElgXp3HHNPaz8DgQRRywZOF4DTrkpy727QndYBmMb4L9sdVxKS7AAD-yl_X4Ft1UFr9KPHap_-XSnQrzCsyZ3JPUUIBipWGI4EzWrRKizzFzKl3HuqyJGxhfkPbEcYePaf5TuOFGC8DS5HvmiXRuIfPl_-ew0Jx4kmMdQVICK6rMq1oFqp2gBiCQlpy-NyqZlguzrcIQ',
    imageAlt:
      'Margherita pizza with Fior di Latte, Parmigiano Reggiano, basil, and jalapeno pesto',
  },
  {
    id: 'cowabunga',
    category: 'Korean Fusion',
    name: 'Cowabunga',
    description:
      'Bold, sweet, salty, and spicy all at once—pairing crispy, sauce-coated popcorn chicken and rich gochujang sauce over melted mozzarella and creamy Fior di Latte. Tangy pickled pineapple cuts the heat, while roasted peanuts, toasted sesame seeds, and fresh scallions add a nutty crunch.',
    imageUrl:
      'https://lh3.googleusercontent.com/aida/ALJJyrABAzxNulAof76JHNZdOmEyjCUkdOq7jqmNtu4s5HnnDtkrSEmv2-DlZZQZRZdqPK1TQMOx93amF0u28gI1BcochDrnAB-7pKMRtxaqAAZMV25fmavyfSlM-NeQTMjc47usWmemBUV9hMRh1j8JuIwsxTQLbCj3fDsvvTFnByavw8wm3QrGMH5Zpy6y-Qwj6iAOcFZa54O0aCLH8lKlYK-4QzXrCDgfTiaYuSA6S8pfzhMNOxg3zAx3wc8k97mHog',
    imageAlt:
      'Cowabunga Korean-inspired fusion pizza with gochujang popcorn chicken, pickled pineapple, peanuts, and scallions',
  },
  {
    id: 'pepperoni-plus',
    category: 'Sweet & Fiery',
    name: 'Pepperoni+',
    description:
      'Turning up the volume on an all-time favorite—slow-simmered oregano-scented marinara with house cheese, stretchy mozzarella, and creamy Fior di Latte topped with spiced pepperoni. Zesty pickled jalapeños and a drizzle of spicy honey bring a lingering sweet-and-fiery punch.',
    imageUrl:
      'https://lh3.googleusercontent.com/aida/ALJJyrBbzXDyCq9W3ZvcvPkJIxygALAIGUEQGD8MA1fvwb8QDXVZxqDTpz4JyTto8UJOAWBQZMl9UvLF1e0P6__gzcHVHYE7RJvVayhRGO9wun71hisYqvYrL1GNH6J0BGPIt-eOgdBM9nrBEdz3jdgSrDNqm3hBUacxtte8xrswZHa0Sjpi604Z70Cxps8oSoGMi2OriHd9C1GkZcqqjrClW5Mbb1NH7a4VlvEhiJQVRkejWnqY6j0i3XnMtsP48mtg',
    imageAlt:
      'Pepperoni Plus pizza with spiced pepperoni, pickled jalapenos, and spicy honey',
  },
  {
    id: 'spicy-basil-chicken',
    category: 'Thai Street-Food Fusion',
    name: 'Spicy Basil Chicken Pizza',
    description:
      'Bringing authentic Thai Pad Krapow flavors onto a freshly baked crust—juicy, tender chicken tossed with fragrant garlic, bold chilies, and fresh Thai holy basil. Seasoned with savory oyster sauce, umami-rich fish sauce, and a touch of sugar for bold, balanced street-food flavor.',
    imageUrl:
      'https://lh3.googleusercontent.com/aida/ALJJyrAQVB-ibCVhIActamdsKDaWxIdMu5-eTCEsCz9hR2-YCYnhxw-iKa2UucLMsf6fEvIGUU4RLaZ1AFUBq0TZcpmA_PltlG11usmnQUaRz2dKNVUoHc8sG-FUs0Krq2EdFu1oUkz-s4VOIi_fQVPbx9HJCHym9K9M2pCBtWpxa4wrKUaIm0DoLqOHG9Vb_CrmdfYqsH4veDFgpxaXBqrU8Qg_CMinQvLjVhhRfHkwCg44ew4B5gnQjYdGrj0KxMYP7QJDM9o',
    imageAlt: 'Spicy Basil Chicken Pad Krapow fusion pizza',
  },
  {
    id: 'pepperoni',
    category: 'Worldwide Classic',
    name: 'Pepperoni',
    description:
      'Simple, cheesy, and endlessly satisfying—pairing rich, oregano-infused Italian marinara with a decadent trio of house cheese, stretchy mozzarella, and creamy Fior di Latte. Generously topped with premium, lightly spiced pepperoni for pure, hearty comfort in every bite.',
    imageUrl:
      'https://lh3.googleusercontent.com/aida/ALJJyrD0KSBcYKuAcpQn4yHl4nz2sMGZuMTJqGIltNxq_fV_fRwK5zGI_j7057zHWju8MsMRlItDSbTDHnWNAXpJjNuxyGMKtPpxQN1CNZChWAI6mjf3kqG93524YJtRMPIoDLQ0rG6a6FQKw-_rEOYYIPsuG8MgcOS7Y1zbeGJ9YFrGZbjzlyR1yVq0Ji62UabqtsrDauo-bqZM31vQi1FT7txOkyAJO3rmHcJJYQO5pjnLkArv2qnNzkJN5Q',
    imageAlt: 'Classic Pepperoni pizza with oregano marinara and trio of cheeses',
  },
  {
    id: 'hawaiian',
    category: 'Upgraded Classic',
    name: 'Hawaiian',
    description:
      'Sweet, salty, and tangy in perfect harmony—layering oregano-scented marinara, stretchy mozzarella, and creamy Fior di Latte with smoky bacon and lightly spiced pepperoni. Bursts of sweet, juicy pineapple cut cleanly through the savory richness to brighten every slice.',
    imageUrl:
      'https://lh3.googleusercontent.com/aida/ALJJyrCAAInf1O1tqSUTerWKQ7teAWVd19bs4SzZWOTGhKC6vNdUEUgOIsy85h8hPu3lmfvwrNPIWX1HHUkMVN0MUzhXluurhVIj-1pQGyPl367XoaKYrPXtdIxxbmkdo4hWnOlansAywv4xnQrCWnlEnKbFhMb-pWOWurKi3AAjWkuzgT4sY4rQIodL_CQZ5UZQcql-gYE8AUmaDjPCmkiRUU55YPA64Yr3LoRA3BZddzQdOgj_GEyt4_XTkQWtq9lB',
    imageAlt: 'Hawaiian pizza with smoky bacon, pepperoni, and juicy pineapple',
  },
  {
    id: 'pizza-gg',
    category: '100% Meatless',
    name: 'Pizza GG',
    description:
      'Fresh, fragrant, and 100% meatless—a gourmet white pizza on a velvety base of garlic oil and garlic puree with mozzarella, Fior di Latte, and Parmigiano Reggiano. Roasted broccoli and crunchy baked kale are finished with herby jalapeño pesto and zesty lemon oil.',
    imageUrl:
      'https://lh3.googleusercontent.com/aida/ALJJyrAcIEYao64Y5VEqcT3HtsfQUhqfGO_K6MAs7dXDZ8iziYjApGU52NLZG7KuzatyDU56KoX9-uZqC23srPn1E2ka_UzgSXgOQ7GDkl8q8G1BF6yB8MCKGKmQYqV5CruODTk83u0PsluRFIdUtLh-Hq0VAg1PyiEyZtkwNt7bM60BByZ5NMwfrvtR7G-GG0c03wYcA-D-0cqsJPc0t7TC9QQtJ-TNHAHCUVTplWmZVB3aVls',
    imageAlt:
      'Pizza GG meatless white pizza with roasted broccoli, baked kale, and jalapeno pesto',
  },
];

const LOCATION_INFO = {
  branchName: 'Yaowarat Flagship',
  statusLabel: 'Only Branch',
  address:
    '574 576 ซอย เยาวราช 7, Khwaeng Samphanthawong, Samphanthawong, Bangkok 10100',
  transit: '5 min walk from MRT Wat Mangkon (Exit 1)',
  phone: '093 579 1771',
  phoneHref: 'tel:+66935791771',
  email: 'hello@cowbungabkk.com',
  instagram: '@cowbungabangkok',
  instagramHref: 'https://www.instagram.com/cowbungabangkok/',
  district: 'Yaowarat, Bangkok',
  googleMapsUrl:
    'https://maps.google.com/?q=574+576+Soi+Yaowarat+7+Bangkok+10100',
};

const mobileMenuOpen = ref(false);
const currentIndex = ref(0);
const isPaused = ref(false);
const copiedField = ref<'phone' | 'email' | null>(null);
const failedImages = reactive<Record<string, boolean>>({});
let touchStartX: number | null = null;
let autoTimer: number | null = null;

const totalSlides = MENU_SLIDES.length;

const counterText = computed(() => {
  const num = String(currentIndex.value + 1).padStart(2, '0');
  const total = String(totalSlides).padStart(2, '0');
  return `${num} / ${total}`;
});

function goToSlide(index: number) {
  currentIndex.value = ((index % totalSlides) + totalSlides) % totalSlides;
}

function slideTrack(delta: number) {
  currentIndex.value =
    (((currentIndex.value + delta) % totalSlides) + totalSlides) % totalSlides;
}

function startAuto() {
  stopAuto();
  if (
    isPaused.value ||
    window.matchMedia('(prefers-reduced-motion: reduce)').matches
  ) {
    return;
  }
  autoTimer = window.setInterval(() => {
    slideTrack(1);
  }, 3500);
}

function stopAuto() {
  if (autoTimer !== null) {
    window.clearInterval(autoTimer);
    autoTimer = null;
  }
}

function setPaused(paused: boolean) {
  isPaused.value = paused;
  if (paused) {
    stopAuto();
  } else {
    startAuto();
  }
}

function onSliderKeydown(e: KeyboardEvent) {
  if (e.key === 'ArrowLeft') {
    e.preventDefault();
    slideTrack(-1);
  } else if (e.key === 'ArrowRight') {
    e.preventDefault();
    slideTrack(1);
  }
}

function onTouchStart(e: TouchEvent) {
  touchStartX = e.touches[0]?.clientX ?? null;
  setPaused(true);
}

function onTouchEnd(e: TouchEvent) {
  const endX = e.changedTouches[0]?.clientX ?? null;
  if (touchStartX !== null && endX !== null) {
    const delta = touchStartX - endX;
    if (Math.abs(delta) > 40) {
      slideTrack(delta > 0 ? 1 : -1);
    }
  }
  touchStartX = null;
  setPaused(false);
}

async function handleCopy(field: 'phone' | 'email', text: string) {
  try {
    await navigator.clipboard?.writeText(text);
    copiedField.value = field;
    window.setTimeout(() => {
      if (copiedField.value === field) copiedField.value = null;
    }, 2000);
  } catch {
    // Fallback: native tel:/mailto: links still work
  }
}

onMounted(startAuto);
onUnmounted(stopAuto);
</script>

<template>
  <div class="min-h-screen flex flex-col bg-dark-surface text-dark-on-surface font-body">
    <!-- Top Site Navigation -->
    <header class="sticky top-0 z-40 bg-dark-surface-container-lowest border-b border-dark-outline-variant">
      <div class="max-w-7xl mx-auto px-gutter-md sm:px-page-margin py-gutter-md flex items-center justify-between gap-gutter-lg">
        <a
          href="#top"
          class="flex items-center shrink-0 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-brand-yellow rounded"
          @click="mobileMenuOpen = false"
        >
          <img
            v-if="!failedImages.logo"
            :src="BRAND_ASSETS.logoUrl"
            alt="Cowbunga Bangkok"
            referrerpolicy="no-referrer"
            class="h-11 w-auto object-contain"
            @error="failedImages.logo = true"
          />
          <span v-else class="font-display text-headline-lg-mobile uppercase text-brand-yellow">
            Cowbunga Bangkok
          </span>
        </a>

        <nav aria-label="Primary navigation" class="hidden md:flex items-center gap-gutter-xl">
          <a
            v-for="link in NAV_LINKS"
            :key="link.href"
            :href="link.href"
            class="font-label text-label-lg text-dark-on-surface hover:text-brand-yellow transition-colors duration-state-change ease-state-change whitespace-nowrap shrink-0"
          >
            {{ link.label }}
          </a>
        </nav>

        <div class="flex items-center gap-gutter-sm shrink-0">
          <a
            href="#location"
            class="inline-flex items-center justify-center gap-gutter-sm px-gutter-md sm:px-gutter-lg py-gutter-sm rounded-full bg-brand-yellow text-on-brand-yellow font-label hover:bg-dark-secondary active:scale-95 transition-colors duration-state-change ease-state-change whitespace-nowrap shrink-0"
          >
            <span class="material-symbols-outlined text-title-md" aria-hidden="true">location_on</span>
            <span class="font-label text-label-lg">Visit Our Shop</span>
          </a>

          <button
            type="button"
            class="md:hidden inline-flex items-center justify-center w-11 h-11 rounded-full bg-dark-surface-container-high text-dark-on-surface border border-dark-outline-variant hover:border-brand-yellow hover:text-brand-yellow transition-colors duration-state-change"
            :aria-label="mobileMenuOpen ? 'Close navigation menu' : 'Open navigation menu'"
            :aria-expanded="mobileMenuOpen"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <span class="material-symbols-outlined" aria-hidden="true">
              {{ mobileMenuOpen ? 'close' : 'menu' }}
            </span>
          </button>
        </div>
      </div>

      <nav
        v-if="mobileMenuOpen"
        aria-label="Mobile navigation"
        class="md:hidden border-t border-dark-outline-variant bg-dark-surface-container-low px-gutter-md py-gutter-md flex flex-col gap-gutter-xs"
      >
        <a
          v-for="link in NAV_LINKS"
          :key="link.href"
          :href="link.href"
          class="font-label text-label-lg text-dark-on-surface hover:text-brand-yellow py-gutter-sm px-gutter-sm rounded transition-colors duration-state-change"
          @click="mobileMenuOpen = false"
        >
          {{ link.label }}
        </a>
      </nav>
    </header>

    <main id="top" class="flex-1">
      <!-- Full-Bleed Editorial Hero -->
      <section class="relative overflow-hidden bg-dark-surface-dim border-b border-dark-outline-variant">
        <div class="absolute inset-0">
          <img
            v-if="!failedImages.hero"
            :src="BRAND_ASSETS.heroImageUrl"
            alt="Hot artisan New York style pizza slices on a dark table at Cowbunga Bangkok"
            referrerpolicy="no-referrer"
            class="w-full h-full object-cover object-center"
            @error="failedImages.hero = true"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-dark-surface-dim via-dark-surface/85 to-dark-surface/30" />
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-gutter-md sm:px-page-margin py-section lg:py-24">
          <div class="max-w-2xl flex flex-col items-start gap-gutter-lg">
            <span
              role="status"
              class="inline-flex items-center px-gutter-md py-gutter-xs rounded-full bg-brand-yellow text-on-brand-yellow font-label uppercase"
            >
              <span class="font-label text-label-sm">Bangkok Artisan Slice Shop</span>
            </span>

            <h1 class="font-display text-display-lg-mobile lg:text-display-lg text-dark-on-surface uppercase text-balance">
              HOT SLICES. BANGKOK NIGHTS.
            </h1>

            <p class="font-body text-body-lg text-dark-on-surface-variant max-w-prose text-pretty">
              72-hour rested dough baked blistered and crisp in our 350°C oven. Crafted in Yaowarat, Bangkok for late-night slice seekers and neighborhood gatherings.
            </p>

            <div class="flex flex-wrap items-center gap-gutter-md pt-gutter-xs">
              <a
                href="#story"
                class="inline-flex items-center justify-center px-gutter-lg py-gutter-md rounded-full bg-brand-yellow text-on-brand-yellow font-label hover:bg-dark-secondary active:scale-95 transition-colors duration-state-change ease-state-change whitespace-nowrap shrink-0"
              >
                <span class="font-label text-label-lg">Discover Our Story</span>
              </a>

              <a
                href="#location"
                class="inline-flex items-center justify-center px-gutter-lg py-gutter-md rounded-full border border-brand-yellow text-brand-yellow bg-dark-surface/60 font-label hover:bg-dark-surface-container-high active:scale-95 transition-colors duration-state-change ease-state-change whitespace-nowrap shrink-0"
              >
                <span class="font-label text-label-lg">Location &amp; Contact</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Brand Story Section -->
      <section id="story" class="py-section bg-dark-surface border-b border-dark-outline-variant">
        <div class="max-w-7xl mx-auto px-gutter-md sm:px-page-margin grid grid-cols-1 lg:grid-cols-12 gap-gutter-xl items-center">
          <div class="lg:col-span-6">
            <div class="rounded-xl overflow-hidden border border-dark-outline-variant bg-dark-surface-container">
              <img
                v-if="!failedImages.story"
                :src="BRAND_ASSETS.storyImageUrl"
                alt="Cowbunga Bangkok pizzeria interior with black and yellow accents and pizza oven"
                referrerpolicy="no-referrer"
                class="w-full h-96 object-cover"
                @error="failedImages.story = true"
              />
              <div
                v-else
                class="w-full h-96 flex flex-col items-center justify-center gap-gutter-sm bg-dark-surface-container text-dark-on-surface-variant"
              >
                <span class="material-symbols-outlined text-4xl text-brand-yellow">storefront</span>
                <span class="font-display text-title-md uppercase">Yaowarat Kitchen</span>
              </div>
            </div>
          </div>

          <div class="lg:col-span-6 flex flex-col gap-gutter-lg">
            <div class="flex flex-col gap-gutter-sm">
              <span class="font-label text-label-md text-brand-yellow uppercase tracking-wider">OUR STORY</span>
              <h2 class="font-display text-display-md-mobile lg:text-display-md text-dark-on-surface uppercase text-balance">
                CRAFTED DOUGH MEETS STREET ENERGY
              </h2>
            </div>

            <div class="flex flex-col gap-gutter-md">
              <p class="font-body text-body-lg text-dark-on-surface text-pretty">
                Cowbunga Bangkok started with a simple obsession: bringing classic New York slice-shop swagger together with patient sourdough fermentation in the heart of Yaowarat.
              </p>
              <p class="font-body text-body-md text-dark-on-surface-variant text-pretty">
                Every batch of dough rests for 72 hours before hitting our 350°C oven, giving each 9–12 inch pie an airy, charred cornicione and a crisp undercarriage that holds up from the first bite to the last.
              </p>
            </div>

            <div class="grid grid-cols-3 gap-gutter-md pt-gutter-sm">
              <div
                v-for="metric in CRAFT_METRICS"
                :key="metric.label"
                class="p-gutter-md rounded-lg bg-dark-surface-container-low border border-dark-outline-variant flex flex-col gap-gutter-xs"
              >
                <span class="font-headline text-headline-lg-mobile lg:text-headline-lg text-brand-yellow tabular-nums">
                  {{ metric.value }}
                </span>
                <span class="font-body text-body-sm text-dark-on-surface-variant">
                  {{ metric.label }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Menu & Ingredients Auto Image Slider -->
      <section id="menu" class="py-section bg-dark-surface-container-low border-b border-dark-outline-variant overflow-hidden">
        <div class="max-w-7xl mx-auto px-gutter-md sm:px-page-margin flex flex-col gap-gutter-xl">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-gutter-lg">
            <div class="flex flex-col gap-gutter-xs">
              <span class="font-label text-label-md text-brand-yellow uppercase tracking-wider">
                MENU &amp; INGREDIENTS
              </span>
              <h2 class="font-display text-display-md-mobile lg:text-display-md text-dark-on-surface uppercase">
                CRAFTED BY THE SLICE
              </h2>
            </div>

            <div class="flex items-center gap-gutter-md">
              <span aria-live="polite" class="font-label text-label-md text-dark-on-surface-variant tabular-nums">
                {{ counterText }}
              </span>
              <div class="flex items-center gap-gutter-sm">
                <button
                  type="button"
                  aria-label="Previous slide"
                  class="inline-flex items-center justify-center w-11 h-11 rounded-full bg-dark-surface-container-high text-dark-on-surface border border-dark-outline-variant hover:border-brand-yellow hover:text-brand-yellow active:scale-95 transition-colors duration-state-change cursor-pointer"
                  @click="slideTrack(-1)"
                >
                  <span class="material-symbols-outlined" aria-hidden="true">arrow_back</span>
                </button>
                <button
                  type="button"
                  aria-label="Next slide"
                  class="inline-flex items-center justify-center w-11 h-11 rounded-full bg-dark-surface-container-high text-dark-on-surface border border-dark-outline-variant hover:border-brand-yellow hover:text-brand-yellow active:scale-95 transition-colors duration-state-change cursor-pointer"
                  @click="slideTrack(1)"
                >
                  <span class="material-symbols-outlined" aria-hidden="true">arrow_forward</span>
                </button>
              </div>
            </div>
          </div>

          <div
            role="region"
            aria-roledescription="carousel"
            aria-label="Signature Pizza Menu"
            tabindex="0"
            class="overflow-hidden rounded-xl border border-brand-yellow bg-dark-surface-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-brand-yellow"
            @mouseenter="setPaused(true)"
            @mouseleave="setPaused(false)"
            @focus="setPaused(true)"
            @blur="setPaused(false)"
            @keydown="onSliderKeydown"
            @touchstart.passive="onTouchStart"
            @touchend.passive="onTouchEnd"
          >
            <div
              class="flex transition-transform duration-surface-enter ease-surface-enter"
              :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
            >
              <article
                v-for="slide in MENU_SLIDES"
                :key="slide.id"
                class="w-full shrink-0 grid grid-cols-1 lg:grid-cols-12 items-stretch"
              >
                <div class="lg:col-span-7">
                  <img
                    v-if="!failedImages[slide.id]"
                    :src="slide.imageUrl"
                    :alt="slide.imageAlt"
                    referrerpolicy="no-referrer"
                    class="w-full h-80 lg:h-96 object-cover"
                    @error="failedImages[slide.id] = true"
                  />
                  <div
                    v-else
                    class="w-full h-80 lg:h-96 flex flex-col items-center justify-center gap-gutter-sm bg-dark-surface-container-high text-dark-on-surface-variant"
                  >
                    <span class="material-symbols-outlined text-4xl text-brand-yellow">local_pizza</span>
                    <span class="font-display text-title-md uppercase">{{ slide.name }}</span>
                  </div>
                </div>
                <div class="lg:col-span-5 p-gutter-lg sm:p-gutter-xl flex flex-col justify-center gap-gutter-md">
                  <span class="font-label text-label-sm text-brand-yellow uppercase">
                    {{ slide.category }}
                  </span>
                  <h3 class="font-headline text-headline-lg-mobile lg:text-headline-lg text-dark-on-surface uppercase">
                    {{ slide.name }}
                  </h3>
                  <p class="font-body text-body-md text-dark-on-surface-variant text-pretty">
                    {{ slide.description }}
                  </p>
                </div>
              </article>
            </div>
          </div>

          <!-- Dot Indicators -->
          <div class="flex items-center justify-center gap-gutter-xs" aria-label="Slide indicators">
            <button
              v-for="(slide, idx) in MENU_SLIDES"
              :key="slide.id"
              type="button"
              :aria-label="`Go to slide ${idx + 1}: ${slide.name}`"
              :aria-current="idx === currentIndex ? 'true' : undefined"
              class="inline-flex items-center justify-center py-gutter-sm px-gutter-xs cursor-pointer"
              @click="goToSlide(idx)"
            >
              <span
                :class="
                  idx === currentIndex
                    ? 'block w-8 h-2 rounded-full bg-brand-yellow transition-all duration-state-change'
                    : 'block w-2 h-2 rounded-full bg-dark-outline-variant hover:bg-brand-yellow transition-all duration-state-change'
                "
              />
            </button>
          </div>
        </div>
      </section>

      <!-- Location & Map Infographic Section -->
      <section id="location" class="py-section bg-dark-surface border-b border-dark-outline-variant">
        <div class="max-w-7xl mx-auto px-gutter-md sm:px-page-margin flex flex-col gap-gutter-xl">
          <div class="flex flex-col gap-gutter-xs">
            <span class="font-label text-label-md text-brand-yellow uppercase tracking-wider">LOCATION</span>
            <h2 class="font-display text-display-md-mobile lg:text-display-md text-dark-on-surface uppercase">
              FIND US IN YAOWARAT
            </h2>
          </div>

          <div class="rounded-xl bg-dark-surface-container border border-dark-outline-variant overflow-hidden grid grid-cols-1 lg:grid-cols-12 items-stretch">
            <div class="lg:col-span-7 bg-dark-surface-dim border-b lg:border-b-0 lg:border-r border-dark-outline-variant">
              <img
                v-if="!failedImages.map"
                :src="BRAND_ASSETS.mapInfographicUrl"
                alt="Map location infographic showing Cowbunga Bangkok on Soi Yaowarat 7 near MRT Wat Mangkon"
                referrerpolicy="no-referrer"
                class="w-full h-80 lg:h-full object-cover"
                @error="failedImages.map = true"
              />
              <div
                v-else
                class="w-full h-80 lg:h-full flex flex-col items-center justify-center gap-gutter-sm text-dark-on-surface-variant"
              >
                <span class="material-symbols-outlined text-4xl text-brand-yellow">map</span>
                <span class="font-display text-title-md uppercase">574–576 Soi Yaowarat 7</span>
              </div>
            </div>

            <div class="lg:col-span-5 p-gutter-lg sm:p-gutter-xl flex flex-col justify-between gap-gutter-lg">
              <div class="flex flex-col gap-gutter-md">
                <div class="flex items-center justify-between gap-gutter-sm">
                  <h3 class="font-headline text-headline-lg-mobile lg:text-headline-lg text-dark-on-surface uppercase">
                    {{ LOCATION_INFO.branchName }}
                  </h3>
                  <span
                    role="status"
                    class="inline-flex items-center px-gutter-sm py-gutter-xs rounded-full bg-success text-on-success font-label uppercase shrink-0"
                  >
                    <span class="font-label text-label-sm">{{ LOCATION_INFO.statusLabel }}</span>
                  </span>
                </div>

                <div class="flex flex-col gap-gutter-sm pt-gutter-xs">
                  <div class="flex items-start gap-gutter-sm">
                    <span class="material-symbols-outlined text-brand-yellow shrink-0" aria-hidden="true">location_on</span>
                    <p class="font-body text-body-md text-dark-on-surface-variant">{{ LOCATION_INFO.address }}</p>
                  </div>

                  <div class="flex items-center gap-gutter-sm">
                    <span class="material-symbols-outlined text-brand-yellow shrink-0" aria-hidden="true">train</span>
                    <p class="font-body text-body-md text-dark-on-surface-variant">{{ LOCATION_INFO.transit }}</p>
                  </div>

                  <div class="flex items-center gap-gutter-sm">
                    <span class="material-symbols-outlined text-brand-yellow shrink-0" aria-hidden="true">call</span>
                    <a
                      :href="LOCATION_INFO.phoneHref"
                      class="font-body text-body-md text-dark-on-surface hover:text-brand-yellow transition-colors duration-state-change tabular-nums"
                    >
                      {{ LOCATION_INFO.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-gutter-md border-t border-dark-outline-variant flex items-center justify-between gap-gutter-md">
                <a
                  :href="LOCATION_INFO.googleMapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-gutter-sm px-gutter-lg py-gutter-sm rounded-full bg-brand-yellow text-on-brand-yellow font-label hover:bg-dark-secondary active:scale-95 transition-colors duration-state-change ease-state-change whitespace-nowrap shrink-0"
                >
                  <span class="material-symbols-outlined text-title-md" aria-hidden="true">directions</span>
                  <span class="font-label text-label-lg">Open in Google Maps</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-section bg-dark-surface-container-low">
        <div class="max-w-7xl mx-auto px-gutter-md sm:px-page-margin">
          <div class="rounded-xl bg-dark-surface-container border border-brand-yellow p-gutter-lg sm:p-gutter-xl grid grid-cols-1 lg:grid-cols-12 gap-gutter-xl items-center">
            <div class="lg:col-span-6 flex flex-col gap-gutter-sm">
              <span class="font-label text-label-md text-brand-yellow uppercase">CONTACT US</span>
              <h2 class="font-headline text-headline-lg-mobile lg:text-headline-lg text-dark-on-surface uppercase">
                SAY HELLO TO COWBUNGA BANGKOK
              </h2>
              <p class="font-body text-body-md text-dark-on-surface-variant max-w-prose">
                Reach out to our Yaowarat flagship for press inquiries, collaborations, or neighborhood events.
              </p>
            </div>

            <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-gutter-md">
              <div class="p-gutter-md rounded-lg bg-dark-surface-container-low border border-dark-outline-variant hover:border-brand-yellow transition-colors duration-state-change flex items-center justify-between gap-gutter-sm">
                <a :href="LOCATION_INFO.phoneHref" class="flex items-center gap-gutter-md min-w-0">
                  <span class="material-symbols-outlined text-brand-yellow shrink-0" aria-hidden="true">call</span>
                  <div class="flex flex-col min-w-0">
                    <span class="font-label text-label-sm text-dark-outline uppercase">Phone</span>
                    <span class="font-body text-body-md text-dark-on-surface tabular-nums truncate">
                      {{ LOCATION_INFO.phone }}
                    </span>
                  </div>
                </a>
                <button
                  type="button"
                  aria-label="Copy phone number"
                  class="inline-flex items-center justify-center w-9 h-9 rounded-full text-dark-on-surface-variant hover:text-brand-yellow hover:bg-dark-surface-container-high transition-colors duration-state-change shrink-0 cursor-pointer"
                  @click="handleCopy('phone', LOCATION_INFO.phone)"
                >
                  <span class="material-symbols-outlined text-title-md" aria-hidden="true">
                    {{ copiedField === 'phone' ? 'check' : 'content_copy' }}
                  </span>
                </button>
              </div>

              <div class="p-gutter-md rounded-lg bg-dark-surface-container-low border border-dark-outline-variant hover:border-brand-yellow transition-colors duration-state-change flex items-center justify-between gap-gutter-sm">
                <a :href="`mailto:${LOCATION_INFO.email}`" class="flex items-center gap-gutter-md min-w-0">
                  <span class="material-symbols-outlined text-brand-yellow shrink-0" aria-hidden="true">mail</span>
                  <div class="flex flex-col min-w-0">
                    <span class="font-label text-label-sm text-dark-outline uppercase">Email</span>
                    <span class="font-body text-body-md text-dark-on-surface truncate">
                      {{ LOCATION_INFO.email }}
                    </span>
                  </div>
                </a>
                <button
                  type="button"
                  aria-label="Copy email address"
                  class="inline-flex items-center justify-center w-9 h-9 rounded-full text-dark-on-surface-variant hover:text-brand-yellow hover:bg-dark-surface-container-high transition-colors duration-state-change shrink-0 cursor-pointer"
                  @click="handleCopy('email', LOCATION_INFO.email)"
                >
                  <span class="material-symbols-outlined text-title-md" aria-hidden="true">
                    {{ copiedField === 'email' ? 'check' : 'content_copy' }}
                  </span>
                </button>
              </div>

              <a
                :href="LOCATION_INFO.instagramHref"
                target="_blank"
                rel="noopener noreferrer"
                class="p-gutter-md rounded-lg bg-dark-surface-container-low border border-dark-outline-variant hover:border-brand-yellow transition-colors duration-state-change flex items-center gap-gutter-md"
              >
                <span class="material-symbols-outlined text-brand-yellow shrink-0" aria-hidden="true">photo_camera</span>
                <div class="flex flex-col min-w-0">
                  <span class="font-label text-label-sm text-dark-outline uppercase">Instagram</span>
                  <span class="font-body text-body-md text-dark-on-surface truncate">{{ LOCATION_INFO.instagram }}</span>
                </div>
              </a>

              <a
                href="#location"
                class="p-gutter-md rounded-lg bg-dark-surface-container-low border border-dark-outline-variant hover:border-brand-yellow transition-colors duration-state-change flex items-center gap-gutter-md"
              >
                <span class="material-symbols-outlined text-brand-yellow shrink-0" aria-hidden="true">location_on</span>
                <div class="flex flex-col min-w-0">
                  <span class="font-label text-label-sm text-dark-outline uppercase">District</span>
                  <span class="font-body text-body-md text-dark-on-surface truncate">{{ LOCATION_INFO.district }}</span>
                </div>
              </a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Editorial Footer -->
    <footer class="bg-dark-surface-container-lowest border-t border-dark-outline-variant py-gutter-xl">
      <div class="max-w-7xl mx-auto px-gutter-md sm:px-page-margin flex flex-col md:flex-row items-start md:items-center justify-between gap-gutter-lg">
        <a href="#top" class="flex items-center">
          <img
            v-if="!failedImages.footerLogo"
            :src="BRAND_ASSETS.logoUrl"
            alt="Cowbunga Bangkok"
            referrerpolicy="no-referrer"
            class="h-9 w-auto object-contain"
            @error="failedImages.footerLogo = true"
          />
          <span v-else class="font-display text-title-md uppercase text-brand-yellow">
            Cowbunga Bangkok
          </span>
        </a>

        <div class="flex flex-wrap items-center gap-gutter-lg text-dark-on-surface-variant">
          <a
            v-for="link in NAV_LINKS"
            :key="link.href"
            :href="link.href"
            class="font-body text-body-sm hover:text-brand-yellow transition-colors duration-state-change"
          >
            {{ link.label }}
          </a>
        </div>

        <p class="font-body text-body-sm text-dark-outline">
          © 2026 Cowbunga Bangkok. All rights reserved.
        </p>
      </div>
    </footer>
  </div>
</template>