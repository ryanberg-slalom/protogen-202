<script setup lang="ts">
import { ref } from 'vue'

const isDark = ref(true)
</script>

<template>
  <div class="page" :class="{ dark: isDark }">
    <button
      class="toggle"
      @click="isDark = !isDark"
      :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
    >
      <span>{{ isDark ? '☀️' : '🌙' }}</span>
    </button>

    <div class="card">
      <div class="avatar"></div>
      <h1 class="name">Ryan Berg</h1>
      <p class="tagline">Designer · Developer · Creator</p>

      <nav class="links">
        <a href="https://ryanberg.net" target="_blank" rel="noopener noreferrer" class="link-btn">Portfolio</a>
        <a href="https://linkedin.com/in/ryanaberg" target="_blank" rel="noopener noreferrer" class="link-btn">LinkedIn</a>
        <a href="mailto:ryan.berg@slalom.com" class="link-btn">Email</a>
      </nav>
    </div>
  </div>
</template>

<style scoped>
.page {
  --bg: #f5f5f5;
  --card-bg: #ffffff;
  --text: #111111;
  --subtext: #666666;
  --btn-bg: #eeeeee;
  --btn-text: #111111;
  --btn-hover-bg: #111111;
  --btn-hover-text: #ffffff;
  --toggle-bg: #dddddd;
  --toggle-text: #111111;
  --shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
}

.page.dark {
  --bg: #0f0f0f;
  --card-bg: #1a1a1a;
  --text: #f0f0f0;
  --subtext: #888888;
  --btn-bg: #2a2a2a;
  --btn-text: #f0f0f0;
  --btn-hover-bg: #f0f0f0;
  --btn-hover-text: #111111;
  --toggle-bg: #2a2a2a;
  --toggle-text: #f0f0f0;
  --shadow: 0 4px 24px rgba(0, 0, 0, 0.4);
}

.page {
  min-height: 100vh;
  background-color: var(--bg);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem;
  font-family: 'Inter', sans-serif;
  transition: background-color 0.3s ease;
  position: relative;
}

.toggle {
  position: fixed;
  top: 1.25rem;
  right: 1.25rem;
  background: var(--toggle-bg);
  color: var(--toggle-text);
  border: none;
  border-radius: 50%;
  width: 2.5rem;
  height: 2.5rem;
  font-size: 1.1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.3s ease, transform 0.2s ease;
  z-index: 10;
}

.toggle:hover {
  transform: scale(1.1);
}

.card {
  background: var(--card-bg);
  border-radius: 1.5rem;
  padding: 2.5rem 2rem;
  width: 100%;
  max-width: 480px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  box-shadow: var(--shadow);
  transition: background-color 0.3s ease, box-shadow 0.3s ease;
}

.avatar {
  width: 96px;
  height: 96px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  margin-bottom: 0.75rem;
  flex-shrink: 0;
}

.name {
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text);
  margin: 0;
  transition: color 0.3s ease;
}

.tagline {
  font-size: 0.95rem;
  color: var(--subtext);
  margin: 0 0 1rem;
  transition: color 0.3s ease;
}

.links {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  width: 100%;
}

.link-btn {
  display: block;
  width: 100%;
  padding: 0.85rem 1.5rem;
  background: var(--btn-bg);
  color: var(--btn-text);
  text-decoration: none;
  border-radius: 0.75rem;
  font-size: 0.95rem;
  font-weight: 500;
  text-align: center;
  transition: background-color 0.2s ease, color 0.2s ease, transform 0.2s ease;
}

.link-btn:hover {
  background: var(--btn-hover-bg);
  color: var(--btn-hover-text);
  transform: translateY(-2px);
}
</style>
