<template>
  <footer class="footer">
    <div class="container">
      <div class="footer__content">
        <AppLogo variant="footer" text="Lucky Labs Consulting" />
        <p class="footer__text">
          © {{ currentYear }} Lucky Labs Consulting. Todos os direitos reservados.
        </p>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import AppLogo from '@/components/atoms/Logo.vue'

defineOptions({
  name: 'AppFooter'
})

const currentYear = new Date().getFullYear()
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.footer {
  background: #1a3a1f;
  color: white;
  padding: 2rem 0;
}

.footer__content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer__text {
  color: rgba(255, 255, 255, 0.7);
}

@media (max-width: 768px) {
  .footer__content {
    flex-direction: column;
    text-align: center;
  }
}
</style>