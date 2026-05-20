<script setup>
const res = await fetch('https://api.oluwasetemi.dev/posts?status=PUBLISHED&limit=50')

if (!res.ok) {
  throw new Error('Failed to load posts')
}

const json = await res.json()
const posts = json.data
</script>

<template>
  <main class="home">
    <div class="hero">
      <p class="hero-label">Latest Stories</p>
      <h1 class="hero-title">Words worth <em>reading</em></h1>
    </div>

    <div class="divider"></div>

    <div class="post-list">
      <article
        v-for="(post, index) in posts"
        :key="post.id"
        class="post-card"
        :style="{ animationDelay: `${index * 0.05}s` }"
      >
        <div class="post-meta">
          <span class="post-number">{{ String(index + 1).padStart(2, '0') }}</span>
          <span class="post-category">{{ post.category ?? 'General' }}</span>
        </div>
        <div class="post-body">
          <h2 class="post-title">{{ post.title }}</h2>
          <p class="post-excerpt">{{ post.excerpt ?? post.content?.slice(0, 140) + '...' }}</p>
          <RouterLink :to="`/post/${post.id}`" class="post-link">
            Read article →
          </RouterLink>
        </div>
      </article>
    </div>
  </main>
</template>

<style scoped>
.home {
  max-width: 860px;
  margin: 0 auto;
  padding: 4rem 2rem;
}

.hero {
  margin-bottom: 3rem;
}

.hero-label {
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--accent);
  margin-bottom: 1rem;
}

.hero-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.5rem, 6vw, 4rem);
  font-weight: 700;
  line-height: 1.15;
  color: var(--text);
}

.hero-title em {
  font-style: italic;
  color: var(--accent);
}

.divider {
  height: 1px;
  background: var(--border);
  margin-bottom: 3rem;
}

.post-list {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.post-card {
  display: grid;
  grid-template-columns: 80px 1fr;
  gap: 2rem;
  padding: 2rem 0;
  border-bottom: 1px solid var(--border);
  animation: fadeUp 0.4s ease both;
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.post-meta {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  padding-top: 0.3rem;
}

.post-number {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  color: var(--border);
  line-height: 1;
}

.post-category {
  font-size: 0.7rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
}

.post-body {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.post-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--text);
  line-height: 1.3;
  transition: color 0.2s;
}

.post-card:hover .post-title {
  color: var(--accent);
}

.post-excerpt {
  color: var(--muted);
  font-size: 0.95rem;
  line-height: 1.7;
}

.post-link {
  font-size: 0.85rem;
  letter-spacing: 0.05em;
  color: var(--accent);
  align-self: flex-start;
  margin-top: 0.25rem;
}

.post-link:hover {
  color: var(--accent-hover);
}

@media (max-width: 600px) {
  .post-card {
    grid-template-columns: 1fr;
    gap: 0.75rem;
  }

  .post-meta {
    flex-direction: row;
    align-items: center;
    gap: 1rem;
  }
}
</style>