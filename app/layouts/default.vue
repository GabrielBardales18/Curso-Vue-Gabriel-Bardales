<template>
  <div class="app-layout">
    <Head>
      <Title>Curso Vue - Gabriel Bardales</Title>
      <Meta name="description" content="Curso completo de Vue.js con 15 lecciones prácticas - Universidad Mariano Gálvez" />
      <Link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
    </Head>
    
    <AppNavbar />
    <main class="main-content">
      <slot />
    </main>
  </div>
</template>

<style>
@import '~/assets/css/theme.css';
</style>

<style scoped>
.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, var(--light-blue) 0%, var(--light-emerald) 100%);
}

.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: calc(100vh - 80px);
  padding: 2rem 1rem;
  text-align: center;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  margin: 1rem;
  border-radius: 20px;
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.37);
  border: 1px solid rgba(255, 255, 255, 0.18);
}

@media (max-width: 768px) {
  .main-content {
    margin: 0.5rem;
    padding: 1rem;
    border-radius: 15px;
  }
}
</style>
