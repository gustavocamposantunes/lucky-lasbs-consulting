<template>
  <nav class="nav" :class="{ 'nav--open': isOpen }">
    <ul class="nav__list">
      <li v-for="item in items" :key="item.href" class="nav__item">
        <a :href="item.href" class="nav__link">{{ item.label }}</a>
      </li>
    </ul>
  </nav>
</template>

<script setup lang="ts">
defineOptions({
  name: 'AppNavigation'
})

interface NavItem {
  href: string
  label: string
}

interface Props {
  items: NavItem[]
  isOpen?: boolean
}

withDefaults(defineProps<Props>(), {
  isOpen: false
})
</script>

<style scoped>
.nav__list {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav__link {
  text-decoration: none;
  color: #333;
  font-weight: 500;
  padding: 0.5rem 0;
  transition: color 0.3s ease;
}

.nav__link:hover {
  color: #4CAF50;
}

@media (max-width: 768px) {
  .nav {
    display: none;
  }

  .nav--open {
    display: block;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: white;
    box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
  }

  .nav--open .nav__list {
    flex-direction: column;
    padding: 2rem;
    gap: 1rem;
  }
}
</style>