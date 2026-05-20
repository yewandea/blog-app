<script setup>
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const res = await fetch(`https://api.oluwasetemi.dev/posts/${route.params.id}`)

if (!res.ok) {
  router.replace('/not-found')
  throw new Error('Post not found')
}

const post = await res.json()
</script>

<template>
  <main class="detail">
    <div class="detail-header">
      <button @click="$router.back()" class="back-btn">← Back</button>
    </div>

    <article class="article">
      <div class="article-meta">
        <span class="article-category">{{ post.category ?? 'General' }}</span>
        <span class="article-date">{{ post.publishedAt ?? post.createdAt }}</span>
      </div>

      <h1 class="article-title">{{ post.title }}</h1>

      <div class="article-divider"></div>

      <img
        v-if="post.featuredImage"
        :src="post.featuredImage"
        :alt="post.title"
        class="article-image"
      />

      <div class="article-content">
        {{ post.content }}
      </div>

      <div class="article-footer">
        <RouterLink to="/" class="footer-link">← Back to all posts</RouterLink>
      </div>
    </article>
  </main>
</template>

<style scoped>
.detail {
  max-width: 720px;
  margin: 0 auto;
  padding: 3rem 2rem;
}

.detail-header {
  margin-bottom: 3rem;
}

.back-btn {
  background: none;
  border: 1px solid var(--border);
  color: var(--muted);
  padding: 0.5rem 1.2rem;
  border-radius: 2px;
  cursor: pointer;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.85rem;
  transition: all 0.2s;
}

.back-btn:hover {
  border-color: var(--accent);
  color: var(--accent);
}

.article-meta {
  display: flex;
  gap: 1rem;
  align-items: center;
  margin-bottom: 1.5rem;
}

.article-category {
  font-size: 0.7rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--accent);
  background: rgba(201, 169, 110, 0.1);
  padding: 0.3rem 0.75rem;
  border-radius: 2px;
}

.article-date {
  font-size: 0.85rem;
  color: var(--muted);
}

.article-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 700;
  line-height: 1.2;
  color: var(--text);
  margin-bottom: 2rem;
}

.article-divider {
  height: 1px;
  background: linear-gradient(to right, var(--accent), transparent);
  margin-bottom: 2rem;
}

.article-image {
  width: 100%;
  border-radius: 4px;
  margin-bottom: 2.5rem;
  border: 1px solid var(--border);
}

.article-content {
  font-size: 1.05rem;
  line-height: 1.9;
  color: #c8c4bc;
  white-space: pre-wrap;
}

.article-footer {
  margin-top: 4rem;
  padding-top: 2rem;
  border-top: 1px solid var(--border);
}

.footer-link {
  font-size: 0.9rem;
  color: var(--accent);
}

.footer-link:hover {
  color: var(--accent-hover);
}
</style>