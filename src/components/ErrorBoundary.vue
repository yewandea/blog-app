<script>
export default {
  name: 'ErrorBoundary',
  data() {
    return {
      hasError: false,
      errorMessage: ''
    }
  },
  errorCaptured(err) {
    this.hasError = true
    this.errorMessage = err.message
    return false
  }
}
</script>

<template>
  <div v-if="hasError" class="error-state">
    <div class="error-icon">✦</div>
    <h2>Something went wrong</h2>
    <p>{{ errorMessage }}</p>
    <RouterLink to="/" class="error-link">← Go back home</RouterLink>
  </div>
  <slot v-else />
</template>

<style scoped>
.error-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 60vh;
  text-align: center;
  padding: 2rem;
  gap: 1rem;
}

.error-icon {
  font-size: 2rem;
  color: var(--accent);
}

h2 {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  color: var(--text);
}

p {
  color: var(--muted);
}

.error-link {
  margin-top: 1rem;
  padding: 0.6rem 1.5rem;
  border: 1px solid var(--accent);
  border-radius: 2px;
  color: var(--accent);
  font-size: 0.9rem;
  transition: all 0.2s;
}

.error-link:hover {
  background: var(--accent);
  color: var(--bg);
}
</style>