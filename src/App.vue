<script setup lang="ts">
import MainTemplate from '@/components/templates/MainTemplate.vue'
import HeroSection from '@/components/organisms/HeroSection.vue'
import AboutSection from '@/components/organisms/AboutSection.vue'
import ServicesSection from '@/components/organisms/ServicesSection.vue'
import ProjectsSection from '@/components/organisms/ProjectsSection.vue'
import ContactSection from '@/components/organisms/ContactSection.vue'
</script>

<template>
  <MainTemplate>
    <HeroSection />
    <AboutSection />
    <ServicesSection />
    <ProjectsSection />
    <ContactSection />
  </MainTemplate>
</template>

<style>
/* Global styles and CSS reset */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  line-height: 1.6;
  color: #333;
}
</style>
