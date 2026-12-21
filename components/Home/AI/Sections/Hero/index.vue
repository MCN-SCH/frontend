<script setup>
import { ref, onMounted, onBeforeUnmount, computed } from 'vue'
import {
  ArrowUpRight,
  ChevronLeft,
  ChevronRight,
  Sparkles,
  BrainCircuit,
  Network,
  Cloud,
  ShieldCheck,
  Globe2,
  Microscope,
  Lightbulb,
  FlaskConical,
  GraduationCap,
} from 'lucide-vue-next'

const props = defineProps({
  showKoreanText: {
    type: Boolean,
    default: true,
  },
  title: {
    type: String,
    default: 'AI Convergence Technology',
  },
  subTitle: {
    type: String,
    default: 'Research Center',
  },
  laboratory: {
    type: String,
    default: 'Soonchunhyang University',
  },
})

const emit = defineEmits(['scrollTo'])

const currentSlide = ref(0)
let slideInterval = null

const slides = [
  {
    number: '01',
    category: 'ARTIFICIAL INTELLIGENCE',
    title: 'Intelligent AI for a Smarter Future',
    koreanTitle: '더 나은 미래를 위한 지능형 인공지능',
    description:
      'Exploring intelligent algorithms, machine learning, and deep learning to develop innovative solutions for complex real-world challenges.',
    icon: BrainCircuit,
    tags: ['Machine Learning', 'Deep Learning', 'AI Models'],
  },
  {
    number: '02',
    category: 'NEXT-GENERATION NETWORKS',
    title: 'Connecting Intelligence Everywhere',
    koreanTitle: '어디서나 연결되는 지능형 기술',
    description:
      'Investigating intelligent communication systems, next-generation networks, and connected technologies for an increasingly digital world.',
    icon: Network,
    tags: ['6G Networks', 'IoT', 'Wireless Systems'],
  },
  {
    number: '03',
    category: 'CLOUD & EDGE COMPUTING',
    title: 'Building Distributed Intelligence',
    koreanTitle: '분산 지능형 컴퓨팅 기술',
    description:
      'Developing scalable computing architectures and distributed intelligence through cloud, edge, and collaborative computing technologies.',
    icon: Cloud,
    tags: ['Cloud Computing', 'Edge AI', 'Distributed Systems'],
  },
  {
    number: '04',
    category: 'TRUST & SECURITY',
    title: 'Creating a Secure Digital Future',
    koreanTitle: '안전하고 신뢰할 수 있는 디지털 미래',
    description:
      'Exploring trustworthy AI, intelligent security, and privacy-preserving technologies to support reliable digital ecosystems.',
    icon: ShieldCheck,
    tags: ['AI Security', 'Privacy', 'Trustworthy AI'],
  },
]

const activeSlide = computed(() => slides[currentSlide.value])

function nextSlide() {
  currentSlide.value = (currentSlide.value + 1) % slides.length
}

function previousSlide() {
  currentSlide.value = (currentSlide.value - 1 + slides.length) % slides.length
}

function goToSlide(index) {
  currentSlide.value = index
}

function navigateTo(section) {
  emit('scrollTo', section)
}

onMounted(() => {
  slideInterval = setInterval(nextSlide, 6000)
})

onBeforeUnmount(() => {
  if (slideInterval) {
    clearInterval(slideInterval)
    slideInterval = null
  }
})

</script>

<template>
  <section
    class="relative isolate flex min-h-screen items-center overflow-hidden text-slate-900 dark:text-slate-100"
    aria-labelledby="blue-hero-title"
  >
    <div
      class="pointer-events-none absolute inset-0 -z-10 bg-gradient-to-b from-sky-100/60 via-blue-100/[0.35] to-sky-100/70 dark:from-blue-950/70 dark:via-slate-950/40 dark:to-blue-950/75"
      aria-hidden="true"
    ></div>

    <div class="mx-auto w-full max-w-6xl px-5 pb-8 pt-24 sm:px-10">
      <div class="pb-6 pt-2 text-center">
        <div class="flex items-center justify-center gap-3 text-xs font-bold uppercase tracking-[0.17em] text-blue-700 dark:text-blue-300">
          <span class="h-px w-8 bg-blue-500/60 dark:bg-blue-300/60"></span>
          {{ laboratory }}
          <span class="h-px w-8 bg-blue-500/60 dark:bg-blue-300/60"></span>
        </div>
        <h1 id="blue-hero-title" class="mx-auto mt-5 max-w-7xl text-4xl font-extrabold leading-[1.06] tracking-[-0.055em] sm:text-5xl lg:text-6xl xl:text-7xl">
          <span class="text-slate-900 dark:text-white">{{ title }}</span>{{ ' ' }}
          <span class="bg-gradient-to-r from-blue-700 via-blue-600 to-cyan-600 bg-clip-text text-transparent dark:from-blue-300 dark:via-sky-300 dark:to-cyan-300">
            {{ subTitle }}
          </span>
        </h1>
        <div class="mx-auto mt-5 h-1 w-16 rounded-full bg-gradient-to-r from-blue-600 to-cyan-400 dark:from-blue-400 dark:to-cyan-300" aria-hidden="true"></div>
        <p v-if="showKoreanText" class="mx-auto mt-4 max-w-2xl text-base leading-relaxed text-slate-700 sm:text-lg dark:text-blue-100">
          {{ $t('ai_hero_text') }}
        </p>
        <div class="mt-6 flex flex-wrap justify-center gap-3">
          <button type="button" @click="navigateTo('research')"
            class="inline-flex min-h-[48px] items-center gap-2 rounded-lg bg-blue-700 px-5 text-sm font-bold text-white shadow-lg shadow-blue-700/20 transition hover:bg-blue-800 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-blue-500 dark:bg-blue-500 dark:text-white dark:hover:bg-blue-600">
            Explore research <ArrowUpRight :size="18" />
          </button>
          <button type="button" @click="navigateTo('contact')"
            class="inline-flex min-h-[48px] items-center gap-2 rounded-lg border border-blue-300/70 bg-white/40 px-5 text-sm font-bold text-blue-800 transition hover:bg-white/70 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-blue-500 dark:border-blue-400/40 dark:bg-blue-900/[0.35] dark:text-blue-200 dark:hover:bg-blue-800/50">
            Collaborate with us <ArrowUpRight :size="16" />
          </button>
        </div>
      </div>

      <div class="mb-4 flex flex-wrap items-center justify-between gap-3 rounded-xl border border-blue-200/70 bg-white/[0.35] px-4 py-3 backdrop-blur-sm dark:border-blue-400/20 dark:bg-blue-950/[0.35]">
        <div class="flex items-center gap-3">
          <div class="grid h-10 w-10 shrink-0 place-items-center rounded-lg bg-blue-100 text-blue-700 dark:bg-blue-800/60 dark:text-blue-200">
            <GraduationCap :size="22" :stroke-width="1.7" />
          </div>
          <div>
            <p class="text-sm font-bold text-slate-900 dark:text-white">Soonchunhyang University</p>
            <p class="text-xs text-slate-600 dark:text-slate-300">University research center</p>
          </div>
        </div>
        <p class="text-sm font-medium text-blue-800 dark:text-blue-200">
          Explore our interdisciplinary research areas
        </p>
      </div>
      <section
        class="rounded-2xl border border-white/80 bg-white/[0.55] p-4 shadow-xl shadow-blue-900/10 backdrop-blur-xl sm:p-6 dark:border-blue-300/20 dark:bg-slate-900/[0.65] dark:shadow-black/25"
        aria-label="Research highlights"
      >
        <div class="flex items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <span class="h-2 w-2 rounded-full bg-blue-500 ring-4 ring-blue-500/[0.15] dark:bg-blue-400"></span>
            <h2 class="text-sm font-bold text-blue-800 dark:text-blue-200">Research highlights</h2>
          </div>
          <div class="flex gap-2">
            <button type="button" aria-label="Previous highlight" @click="previousSlide"
              class="grid h-8 w-8 place-items-center rounded-full border border-blue-300/70 text-blue-700 hover:bg-blue-100/70 dark:border-blue-400/30 dark:text-blue-200 dark:hover:bg-blue-800/50">
              <ChevronLeft :size="18" />
            </button>
            <button type="button" aria-label="Next highlight" @click="nextSlide"
              class="grid h-8 w-8 place-items-center rounded-full border border-blue-300/70 text-blue-700 hover:bg-blue-100/70 dark:border-blue-400/30 dark:text-blue-200 dark:hover:bg-blue-800/50">
              <ChevronRight :size="18" />
            </button>
          </div>
        </div>

        <div class="mt-4 grid grid-cols-2 gap-2 lg:grid-cols-4">
          <button v-for="(slide, index) in slides" :key="slide.number" type="button"
            @click="goToSlide(index)" :aria-pressed="currentSlide === index"
            class="flex items-center gap-3 min-h-[60px] rounded-xl border p-3 text-left text-[11px] font-bold leading-snug tracking-wide transition focus-visible:outline focus-visible:outline-2 focus-visible:outline-blue-500"
            :class="currentSlide === index
              ? 'border-blue-600 bg-blue-700 text-white dark:border-blue-400 dark:bg-blue-600'
              : 'border-blue-200/80 bg-white/40 text-slate-700 hover:bg-blue-100/60 dark:border-blue-400/20 dark:bg-blue-950/[0.35] dark:text-blue-100 dark:hover:bg-blue-900/50'">
            <component :is="slide.icon" class="h-5 w-5 shrink-0" :stroke-width="1.7" />
            {{ slide.category }}
          </button>
        </div>

        <div class="mt-4 min-h-[210px] rounded-xl border border-blue-200/70 bg-blue-50/[0.45] p-3 dark:border-blue-400/20 dark:bg-blue-950/30 sm:p-4">
          <Transition name="slide-fade" mode="out-in">
            <div :key="currentSlide" class="grid min-h-[180px] items-stretch gap-4 md:grid-cols-[minmax(200px,0.75fr)_minmax(0,1.6fr)] md:gap-6">
              <!-- Each topic uses the same preview dimensions. -->
              <div
                class="relative flex min-h-[150px] items-center justify-center overflow-hidden rounded-lg border border-blue-300/60 bg-gradient-to-br from-sky-100 via-blue-100 to-indigo-200 text-blue-700 dark:border-blue-400/30 dark:from-blue-950 dark:via-blue-900 dark:to-indigo-950 dark:text-blue-200"
                aria-hidden="true"
              >
                <svg viewBox="0 0 240 160" class="absolute inset-0 h-full w-full" fill="none" stroke="currentColor" stroke-width="1.2">
                  <g opacity=".22" stroke-dasharray="3 5">
                    <circle cx="120" cy="80" r="58" />
                    <circle cx="120" cy="80" r="43" />
                    <path d="M15 80h210M120 10v140" />
                  </g>
                  <g v-if="currentSlide === 0" opacity=".75">
                    <path d="M53 47l43 18 24-38 31 36 36-20M53 47l22 57 21-39 24 39 31-41 24 42 12-62M75 104l45 23 55-22M96 65l24 39 31-41M120 27v77" />
                    <g fill="currentColor">
                      <circle cx="53" cy="47" r="4" /><circle cx="96" cy="65" r="4" />
                      <circle cx="120" cy="27" r="4" /><circle cx="151" cy="63" r="4" />
                      <circle cx="187" cy="43" r="4" /><circle cx="75" cy="104" r="4" />
                      <circle cx="120" cy="104" r="4" /><circle cx="175" cy="105" r="4" />
                      <circle cx="120" cy="127" r="4" />
                    </g>
                  </g>
                  <g v-else-if="currentSlide === 1" opacity=".75">
                    <path d="M120 80L58 43m62 37 61-40m-61 40 65 35m-65-35-62 38M58 43l0 75m123-78 4 75" />
                    <g fill="currentColor">
                      <circle cx="120" cy="80" r="7" /><circle cx="58" cy="43" r="5" />
                      <circle cx="181" cy="40" r="5" /><circle cx="185" cy="115" r="5" />
                      <circle cx="58" cy="118" r="5" />
                    </g>
                  </g>
                  <g v-else-if="currentSlide === 2" opacity=".8">
                    <path d="M65 58l55-25 55 25-55 25zM65 58v15l55 25 55-25V58M65 83v15l55 25 55-25V83M65 108l55 25 55-25M120 83v15m0 25v10" />
                    <circle cx="120" cy="58" r="5" fill="currentColor" />
                  </g>
                  <g v-else opacity=".8">
                    <path d="M120 24l45 17v34c0 29-19 47-45 61-26-14-45-32-45-61V41z" />
                    <path d="M120 38l32 12v25c0 21-13 36-32 48-19-12-32-27-32-48V50zM106 78l10 10 20-23" />
                  </g>
                </svg>
                <span class="absolute bottom-2 left-3 font-mono text-[10px] font-semibold tracking-widest opacity-80">
                  FIG. {{ activeSlide.number }}
                </span>
              </div>

              <div class="flex min-w-0 flex-col justify-center py-1">
                <div class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-blue-700 dark:text-blue-300">
                  <component :is="activeSlide.icon" class="h-4 w-4 shrink-0" />
                  <span>{{ activeSlide.category }}</span>
                </div>
                <h3 class="mt-2 text-xl font-bold leading-tight text-slate-900 sm:text-2xl dark:text-white">
                  {{ activeSlide.title }}
                </h3>
                <p class="mt-2 text-sm leading-relaxed text-slate-700 dark:text-slate-300">
                  {{ activeSlide.description }}
                </p>
                <p v-if="showKoreanText" class="mt-1 text-xs text-blue-700 dark:text-blue-300">
                  {{ activeSlide.koreanTitle }}
                </p>
                <div class="mt-3 flex flex-wrap gap-2">
                  <span v-for="tag in activeSlide.tags" :key="tag"
                    class="rounded-full border border-blue-200 bg-white/60 px-3 py-1 text-xs font-semibold text-blue-800 dark:border-blue-400/25 dark:bg-blue-900/50 dark:text-blue-200">
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>
          </Transition>
        </div>
      </section>
      <div class="mt-4 grid gap-3 sm:grid-cols-3" aria-label="Research center principles">
        <div class="flex items-center gap-3 rounded-xl border border-blue-200/70 bg-white/[0.4] p-3 dark:border-blue-400/20 dark:bg-slate-900/[0.55]">
          <div class="grid h-10 w-10 shrink-0 place-items-center rounded-lg bg-blue-100 text-blue-700 dark:bg-blue-900/70 dark:text-blue-200">
            <Microscope :size="21" />
          </div>
          <div>
            <h3 class="text-sm font-bold text-slate-900 dark:text-white">Research excellence</h3>
            <p class="text-xs text-slate-600 dark:text-slate-300">Advancing scientific knowledge</p>
          </div>
        </div>
        <div class="flex items-center gap-3 rounded-xl border border-blue-200/70 bg-white/[0.4] p-3 dark:border-blue-400/20 dark:bg-slate-900/[0.55]">
          <div class="grid h-10 w-10 shrink-0 place-items-center rounded-lg bg-blue-100 text-blue-700 dark:bg-blue-900/70 dark:text-blue-200">
            <Globe2 :size="21" />
          </div>
          <div>
            <h3 class="text-sm font-bold text-slate-900 dark:text-white">Global collaboration</h3>
            <p class="text-xs text-slate-600 dark:text-slate-300">Connecting research communities</p>
          </div>
        </div>
        <div class="flex items-center gap-3 rounded-xl border border-blue-200/70 bg-white/[0.4] p-3 dark:border-blue-400/20 dark:bg-slate-900/[0.55]">
          <div class="grid h-10 w-10 shrink-0 place-items-center rounded-lg bg-blue-100 text-blue-700 dark:bg-blue-900/70 dark:text-blue-200">
            <Lightbulb :size="21" />
          </div>
          <div>
            <h3 class="text-sm font-bold text-slate-900 dark:text-white">Future innovation</h3>
            <p class="text-xs text-slate-600 dark:text-slate-300">Exploring emerging technologies</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.slide-fade-enter-active, .slide-fade-leave-active { transition: opacity .18s ease; }
.slide-fade-enter-from, .slide-fade-leave-to { opacity: 0; }
@media (prefers-reduced-motion: reduce) {
  .slide-fade-enter-active, .slide-fade-leave-active { transition: none; }
}
</style>
