<template>
  <main class="not-found">
    <div class="not-found-number">404</div>
    <h1 class="not-found-title">Page not found</h1>
    <p class="not-found-text">The page you're looking for doesn't exist or has been moved.</p>
    <RouterLink to="/" class="not-found-link">← Return home</RouterLink>
  </main>
</template>

<style scoped>
.not-found {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 70vh;
  text-align: center;
  padding: 2rem;
}

.not-found-number {
  font-family: 'Playfair Display', serif;
  font-size: clamp(6rem, 20vw, 12rem);
  font-weight: 700;
  color: var(--border);
  line-height: 1;
  margin-bottom: 1rem;
}

.not-found-title {
  font-family: 'Playfair Display', serif;
  font-size: 2rem;
  color: var(--text);
  margin-bottom: 1rem;
}

.not-found-text {
  color: var(--muted);
  margin-bottom: 2rem;
  max-width: 400px;
}

.not-found-link {
  padding: 0.7rem 2rem;
  border: 1px solid var(--accent);
  border-radius: 2px;
  color: var(--accent);
  font-size: 0.9rem;
  transition: all 0.2s;
}

.not-found-link:hover {
  background: var(--accent);
  color: var(--bg);
}
</style>