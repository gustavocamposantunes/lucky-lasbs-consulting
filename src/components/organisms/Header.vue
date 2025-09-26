<template>
  <header class="header">
    <div class="container">
      <div class="header__content">
        <AppLogo />
        
        <AppNavigation :items="navItems" :is-open="isMenuOpen" />

        <button class="header__menu-toggle" @click="toggleMenu">
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import AppLogo from '@/components/atoms/Logo.vue'
import AppNavigation from '@/components/molecules/Navigation.vue'

defineOptions({
  name: 'AppHeader'
})

const isMenuOpen = ref(false)

const navItems = [
  { href: '#home', label: 'Início' },
  { href: '#about', label: 'Sobre' },
  { href: '#services', label: 'Serviços' },
  { href: '#projects', label: 'Projetos' },
  { href: '#contact', label: 'Contato' }
]

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}
</script>

<style scoped>
.header {
  background: #fff;
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.header__content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 80px;
}

.header__menu-toggle {
  display: none;
  flex-direction: column;
  background: none;
  border: none;
  cursor: pointer;
  gap: 4px;
}

.header__menu-toggle span {
  width: 25px;
  height: 3px;
  background: #333;
  transition: all 0.3s ease;
}

@media (max-width: 768px) {
  .header__menu-toggle {
    display: flex;
  }
}
</style>