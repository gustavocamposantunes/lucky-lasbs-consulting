<template>
  <section id="projects" class="featured-project">
    <div class="container">
      <div class="featured-project__content">
        <div class="featured-project__text">
          <div class="featured-project__badge">Projeto Destaque</div>
          <h2 class="featured-project__title">FATEC Conecta</h2>
          <p class="featured-project__description">
            Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. 
            
            Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium.
          </p>
          
          <div class="featured-project__features">
            <div v-for="tech in technologies" :key="tech" class="feature-tag">
              {{ tech }}
            </div>
          </div>
          
          <BaseButton variant="primary" href="#contact">Saiba Mais</BaseButton>
        </div>
        
        <div class="featured-project__image">
          <div class="project-mockup">
            <div class="mockup-screen">
              <div class="mockup-header">
                <div class="mockup-dots">
                  <span></span>
                  <span></span>
                  <span></span>
                </div>
              </div>
              <div class="mockup-content">
                <h3>FATEC Conecta</h3>
                <p>Plataforma de conexão estudantil</p>
                <div class="mockup-buttons">
                  <div class="mockup-btn"></div>
                  <div class="mockup-btn"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import BaseButton from '@/components/atoms/Button.vue'

defineOptions({
  name: 'ProjectsSection'
})

const technologies = ['Vue.js', 'TypeScript', 'Node.js', 'PostgreSQL']
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.featured-project {
  padding: 100px 0;
  background: linear-gradient(135deg, #f8f9fa, #e9ecef);
}

.featured-project__content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.featured-project__badge {
  display: inline-block;
  background: #4CAF50;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

.featured-project__title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  color: #2c5530;
}

.featured-project__description {
  font-size: 1.125rem;
  color: #666;
  margin-bottom: 2rem;
  line-height: 1.7;
}

.featured-project__features {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.feature-tag {
  background: #e8f5e8;
  color: #2E7D32;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 600;
}

.project-mockup {
  perspective: 1000px;
}

.mockup-screen {
  background: white;
  border-radius: 12px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  transform: rotateY(-5deg) rotateX(5deg);
  transition: transform 0.3s ease;
}

.mockup-screen:hover {
  transform: rotateY(0deg) rotateX(0deg);
}

.mockup-header {
  background: #f1f3f4;
  padding: 1rem;
  border-bottom: 1px solid #e9ecef;
}

.mockup-dots {
  display: flex;
  gap: 0.5rem;
}

.mockup-dots span {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #dee2e6;
}

.mockup-dots span:nth-child(1) { background: #ff5f56; }
.mockup-dots span:nth-child(2) { background: #ffbd2e; }
.mockup-dots span:nth-child(3) { background: #27ca3f; }

.mockup-content {
  padding: 2rem;
}

.mockup-content h3 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  color: #2c5530;
}

.mockup-content p {
  color: #666;
  margin-bottom: 1.5rem;
}

.mockup-buttons {
  display: flex;
  gap: 0.5rem;
}

.mockup-btn {
  height: 8px;
  background: #4CAF50;
  border-radius: 4px;
}

.mockup-btn:nth-child(1) { width: 60px; }
.mockup-btn:nth-child(2) { width: 40px; background: #e9ecef; }

@media (max-width: 768px) {
  .featured-project__content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .featured-project__title {
    font-size: 2rem;
  }

  .mockup-screen {
    transform: none;
  }
}

@media (max-width: 480px) {
  .featured-project {
    padding: 60px 0;
  }
}
</style>