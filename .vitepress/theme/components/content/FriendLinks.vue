<script setup lang="ts">
import { withBase } from 'vitepress'

defineProps<{
  links: {
    name: string
    url: string
    logo: string
    description: string
  }[]
}>()
</script>

<template>
  <div class="friend-links">
    <a
      v-for="link in links"
      :key="link.url"
      :href="withBase(link.url)"
      target="_blank"
      rel="noopener"
    >
      <img :src="withBase(link.logo)" alt="" loading="lazy" />
      <div>
        <strong>{{ link.name }}</strong>
        <span>{{ link.description }}</span>
      </div>
      <span aria-hidden="true">↗</span>
    </a>
  </div>
</template>

<style scoped>
.friend-links {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, max(18rem, 30%)), 1fr));
  gap: 1rem;
  padding: 1rem 0 3rem;
}

.friend-links a {
  display: grid;
  grid-template-columns: 3.5rem minmax(0, 1fr) auto;
  align-items: center;
  gap: 0.875rem;
  padding: 1rem;
  background: var(--pixel-card-bg);
  border: 2px solid var(--pixel-gray-light);
  box-shadow: var(--pixel-card-shadow);
  color: var(--pixel-color-text);
  text-decoration: none;
  overflow-wrap: anywhere;
}

.friend-links a:hover,
.friend-links a:focus-visible {
  border-color: var(--pixel-brand-light);
}

.friend-links img {
  width: 3.5rem;
  height: 3.5rem;
  box-sizing: border-box;
  padding: 0.375rem;
  background: #f4f3f1;
  object-fit: contain;
}

.friend-links strong {
  display: block;
  font: var(--pixel-font-size-title) / 1.3 var(--pixel-font-heading);
  margin-bottom: 0.25rem;
}

.friend-links div span {
  display: block;
  color: var(--pixel-color-text-muted);
  line-height: 1.5;
}

.friend-links [aria-hidden] {
  align-self: start;
  color: var(--pixel-brand-light);
}
</style>
