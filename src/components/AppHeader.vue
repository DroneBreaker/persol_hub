<template>
    <header class="sticky top-0 z-50 flex h-12 backdrop-blur border-slate-200 px-8 items-center justify-between px-6 bg-white border-b border-gray-200">
        <!-- Left: Company Logo -->
        <RouterLink to="/" class="inline-flex items-center gap-2.5 no-underline text-gray-900 font-bold text-lg" aria-label="Home">
        <img
            v-if="logoUrl"
            :src="logoUrl"
            :alt="`${companyName} logo`"
            class="w-8 h-8 object-contain"
        />
        
        <span class="brand-name">{{ companyName }}</span>
        </RouterLink>
    
        <!-- Right: Number Pill & Profile Avatar -->
        <nav class="flex items-center gap-3.5" aria-label="User navigation">
            <button
                type="button"
                class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full border 
                    border-blue-100 bg-blue-50 text-blue-700 text-sm font-semibold cursor-pointer 
                    transition-colors duration-150 ease-in-out hover:bg-blue-100"
                aria-label="Notifications"
                @click="emit('pill-click')"
            >
                <span class="pill-dot" aria-hidden="true"></span>
                <span>{{ pillCount }}</span>
            </button>

            <RouterLink
                to="/profile"
                class="avatar-link"
                :aria-label="`${userName} profile`"
            >
                <img
                v-if="avatarUrl"
                :src="avatarUrl"
                :alt="userName"
                class="avatar-img"
                />
                <span v-else class="avatar-fallback">{{ initials }}</span>
            </RouterLink>
        </nav>
    </header>
</template>

<script setup>
/**
 * IMPORTS
 */
  import { computed } from 'vue'

/**
 * CONSTANTS
*/
  const navLinks = [
    { label: 'Home', to: '/',  },
    { label: 'About', to: '/about' },
    { label: 'Contact', to: '/contact' },
  ]

  const props = defineProps({
  companyName: {
    type: String,
    default: 'Persol',
  },
  logoUrl: {
    type: String,
    default: '',
  },
  pillCount: {
    type: Number,
    default: 4,
  },
  userName: {
    type: String,
    default: 'Alex Morgan',
  },
  avatarUrl: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['pill-click'])

const initials = computed(() => {
  return props.userName
    .split(' ')
    .filter(Boolean)
    .map((part) => part[0])
    .join('')
    .toUpperCase()
    .slice(0, 2)
})
</script>