<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { Sun, Moon, ChevronDown, Sparkles } from 'lucide-vue-next'
import { useI18n } from 'vue-i18n'
import { useRouter } from 'vue-router'

const router = useRouter()
const { t } = useI18n()
const props = defineProps({
  darkMode: Boolean,
  currentLanguage: String,
})
const emit = defineEmits(['toggleDarkMode', 'toggleLanguage', 'scrollTo'])

const isScrolled = ref(false)
const mobileMenuOpen = ref(false)
const activeSection = ref('home')
const isAiCenter = computed(() => router.currentRoute.value.path.replace(/\/$/, '') === '/aicr_center')

const switchArea = async (area) => {
  mobileMenuOpen.value = false
  openDropdown.value = null

  if (area === 'ai') {
    if (!isAiCenter.value) await router.push('/aicr_center')
    return
  }

  if (isAiCenter.value) await router.push('/')
  scrollToSection('home')
}
const navLinks = [
  { id: 'home', label: 'home' },
  { id: 'about', label: 'about' },
  { id: 'research', label: 'research' },
  { id: 'team', label: 'team' },
  { id: 'publications', label: 'publications' },
  { id: 'projects', label: 'projects' },
  { id: 'news', label: 'news' },
  { id: 'contact', label: 'contact' },
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 30
}
const openDropdown = ref(null)

const toggleDropdown = (id) => {
  openDropdown.value = openDropdown.value === id ? null : id
}

const scrollToSection = (id) => {
  activeSection.value = id
  emit('scrollTo', id)
  mobileMenuOpen.value = false
  openDropdown.value = null
}

const handleNavigation = (link) => {
  if (link.route) {
    router.push(link.route)
    activeSection.value = link.id
    mobileMenuOpen.value = false
    openDropdown.value = null
    return
  }

  scrollToSection(link.id)
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)

  const currentRoute = router.currentRoute.value

  if (currentRoute.name === 'publications') {
    activeSection.value = 'publications'
  } else if (currentRoute.name === 'aicr_center') {
    activeSection.value = 'aicr-center'
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <header
    :class="[
      'fixed top-5 left-1/2 -translate-x-1/2 z-50 transition-all duration-500',
      'w-[95%] max-w-7xl rounded-2xl',
      isScrolled
        ? 'bg-white/70 dark:bg-gray-900/70 backdrop-blur-xl shadow-2xl'
        : 'bg-white/90 dark:bg-gray-900/90 shadow-lg',
    ]"
  >
    <div class="flex items-center justify-between px-6 py-3">
      <!-- LOGO -->
      <div
        class="flex items-center gap-3 cursor-pointer group"
        @click="scrollToSection('home')"
      >
        <img
          src="@/assets/image/logo/mcn.svg"
          class="h-10 transition-transform duration-300 group-hover:scale-110"
        />
      </div>

      <!-- DESKTOP NAV -->
      <nav class="hidden lg:flex items-center gap-8">
        <div v-for="link in navLinks" :key="link.id" class="relative group">
          <!-- Menu with submenu -->
          <button
            v-if="link.children"
            @click="toggleDropdown(link.id)"
            class="flex items-center gap-1 text-sm font-medium"
          >
            <span
              :class="
                activeSection === link.id
                  ? 'text-blue-600 dark:text-blue-400'
                  : 'text-gray-700 dark:text-gray-300 group-hover:text-blue-500'
              "
            >
              {{ link.label === 'publications' ? $t(link.label) : link.label }}
            </span>

            <ChevronDown
              class="w-3.5 h-3.5 transition-transform"
              :class="openDropdown === link.id ? 'rotate-180' : ''"
            />
          </button>

          <button
            v-else
            @click="handleNavigation(link)"
            class="text-sm font-medium transition-colors duration-300"
            :class="
              activeSection === link.id
                ? 'text-blue-600 dark:text-blue-400'
                : 'text-gray-700 dark:text-gray-300 hover:text-blue-500'
            "
          >
            {{ $t(link.label) }}
          </button>

          <!-- Dropdown -->
          <div
            v-if="link.children && openDropdown === link.id"
            class="absolute top-full left-0 mt-3 w-52 rounded-xl bg-white dark:bg-gray-900 shadow-xl border border-gray-200 dark:border-gray-700 py-2 z-50"
          >
            <button
              v-for="child in link.children"
              :key="child.id"
              @click="scrollToSection(child.id)"
              class="w-full text-left px-4 py-2 text-sm text-gray-700 dark:text-gray-300 hover:bg-blue-50 dark:hover:bg-gray-800 hover:text-blue-600"
            >
              {{ child.label }}
            </button>
          </div>

          <!-- Underline -->
          <span
            class="absolute left-0 -bottom-1 h-[2px] bg-gradient-to-r from-blue-500 to-indigo-500 transition-all duration-300"
            :class="
              activeSection === link.id ? 'w-full' : 'w-0 group-hover:w-full'
            "
          />
        </div>
      </nav>

      <!-- RIGHT CONTROLS -->
      <div class="hidden lg:flex items-center gap-3">
        <!-- Area switch -->
        <div class="flex items-center rounded-full bg-gray-100 dark:bg-gray-800 p-1" role="group" aria-label="Site area">
          <button type="button" @click="switchArea('mcn')" :aria-pressed="!isAiCenter"
            class="rounded-full px-3 py-1.5 text-sm font-medium transition"
            :class="!isAiCenter ? 'bg-blue-600 text-white shadow' : 'text-gray-600 dark:text-gray-300'">
            MCN
          </button>
          <button type="button" @click="switchArea('ai')" :aria-pressed="isAiCenter"
            class="flex items-center gap-1.5 rounded-full px-3 py-1.5 text-sm font-medium transition"
            :class="isAiCenter ? 'bg-blue-600 text-white shadow' : 'text-gray-600 dark:text-gray-300'">
            AI Center
          </button>
        </div>
        <!-- Language -->
        <Locale />

        <!-- Dark Mode -->
        <button
          @click="$emit('toggleDarkMode')"
          class="p-2 rounded-lg border border-gray-200 dark:border-gray-700 hover:border-blue-500 transition"
        >
          <Sun v-if="darkMode" class="w-5 h-5 text-yellow-500" />
          <Moon v-else class="w-5 h-5 text-gray-600 dark:text-gray-400" />
        </button>
      </div>

      <!-- MOBILE BUTTON -->
      <button
        class="lg:hidden flex flex-col gap-1.5"
        @click="mobileMenuOpen = !mobileMenuOpen"
      >
        <span class="w-6 h-[2px] bg-gray-700 dark:bg-gray-300 transition" />

        <span class="w-6 h-[2px] bg-gray-700 dark:bg-gray-300 transition" />

        <span class="w-6 h-[2px] bg-gray-700 dark:bg-gray-300 transition" />
      </button>
    </div>

    <!-- MOBILE MENU -->

    <!-- MOBILE MENU -->
    <transition name="menu">
      <div
        v-if="mobileMenuOpen"
        class="lg:hidden border-t border-gray-200 dark:border-gray-700"
      >
        <div class="flex flex-col px-6 py-4 space-y-2">
          <!-- Area switch -->
          <div class="flex items-center rounded-full bg-gray-100 dark:bg-gray-800 p-1" role="group" aria-label="Site area">
            <button type="button" @click="switchArea('mcn')" :aria-pressed="!isAiCenter"
              class="flex-1 rounded-full px-3 py-2 text-sm font-medium transition"
              :class="!isAiCenter ? 'bg-blue-600 text-white shadow' : 'text-gray-600 dark:text-gray-300'">
              MCN
            </button>
            <button type="button" @click="switchArea('ai')" :aria-pressed="isAiCenter"
              class="flex flex-1 items-center justify-center gap-1.5 rounded-full px-3 py-2 text-sm font-medium transition"
              :class="isAiCenter ? 'bg-blue-600 text-white shadow' : 'text-gray-600 dark:text-gray-300'">
              <Sparkles class="h-4 w-4" /> AI Center
            </button>
          </div>
          <!-- Navigation Links -->
          <button
            v-for="link in navLinks"
            :key="link.id"
            @click="handleNavigation(link)"
            class="relative group w-full text-left py-2 text-sm font-medium"
          >
            <span
              :class="[
                'transition-colors duration-300',
                activeSection === link.id
                  ? 'text-blue-600 dark:text-blue-400'
                  : 'text-gray-700 dark:text-gray-300 group-hover:text-blue-500',
              ]"
            >
              {{ $t(link.label) }}
            </span>

            <!-- Active / Hover Underline -->
            <span
              :class="
                activeSection === link.id ? 'w-full' : 'w-0 group-hover:w-full'
              "
              class="absolute left-0 bottom-0 h-[2px] bg-gradient-to-r from-blue-500 to-indigo-500 transition-all duration-300"
            ></span>
          </button>

          <!-- Language and Dark Mode Controls -->
          <div
            class="flex items-center justify-between pt-3 mt-2 border-t border-gray-200 dark:border-gray-700"
          >
            <!-- Language Selector -->
            <Locale />

            <!-- Dark Mode -->
            <button
              @click="$emit('toggleDarkMode')"
              class="p-2 rounded-lg border border-gray-200 dark:border-gray-700 hover:border-blue-500 transition"
              aria-label="Toggle dark mode"
            >
              <Sun v-if="darkMode" class="w-5 h-5 text-yellow-500" />
              <Moon v-else class="w-5 h-5 text-gray-600 dark:text-gray-400" />
            </button>
          </div>
        </div>
      </div>
    </transition>
  </header>
</template>

<style scoped>
.menu-enter-active,
.menu-leave-active {
  transition: all 0.3s ease;
}

.menu-enter-from,
.menu-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>

