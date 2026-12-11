<template>
  <!-- @click.self : ferme seulement si on clique sur le fond, pas sur la fenêtre -->
  <div class="overlay" @click.self="$emit('close')">
    <Liqvued
      class="details"
      :radius="36"
      :bezel="40"
      :thickness="80"
      :refraction="2.2"
      :magnification="0.1"
      :blur="3"
      :specular-opacity="0.9"
      glass-background="rgba(28, 28, 30, 0.55)"
    >
      <div class="details__inner">
        <button class="close" @click="$emit('close')">✕</button>

        <div class="details__image">
          <img :src="product.image" :alt="product.title" />
        </div>

        <div class="content">
          <span class="category">{{ product.category }}</span>
          <h2>{{ product.title }}</h2>
          <p class="description">{{ product.description }}</p>
          <h3>{{ product.price.toFixed(2) }} $</h3>
          <p class="rating">
            Note : ⭐ {{ product.rating.rate }} / 5 ·
            {{ product.rating.count }} évaluations
          </p>
        </div>
      </div>
    </Liqvued>
  </div>
</template>

<script>
import { Liqvued } from "liqvued";
import "liqvued/style.css";

export default {
  components: { Liqvued },

  props: {
    product: {
      type: Object,
      required: true,
    },
  },

  emits: ["close"],
};
</script>

<style scoped>
/* position: fixed → la fenêtre s'affiche au-dessus de toute la page */
.overlay {
  position: fixed;
  inset: 0;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgba(0, 0, 0, 0.35);
}

.details {
  width: 100%;
  max-width: 720px;
}

.details__inner {
  position: relative;
  display: flex;
  align-items: center;
  gap: 28px;
  padding: 28px;
  color: #f5f5f7;
}

.details__image {
  flex-shrink: 0;
  width: 40%;
  padding: 24px;
  border-radius: 24px;
  background: #fff;
}

.details__image img {
  display: block;
  width: 100%;
  max-height: 240px;
  object-fit: contain;
}

.content {
  flex: 1;
}

.category {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #a1a1a6;
}

h2 {
  margin: 6px 0 12px;
  font-size: 1.4rem;
  line-height: 1.2;
}

.description {
  margin: 0 0 16px;
  font-size: 0.9rem;
  line-height: 1.5;
  color: #d1d1d6;
}

h3 {
  margin: 0 0 6px;
  font-size: 1.8rem;
  letter-spacing: -0.02em;
}

.rating {
  margin: 0;
  font-size: 0.85rem;
  color: #a1a1a6;
}

.close {
  position: absolute;
  top: 14px;
  right: 14px;
  width: 36px;
  height: 36px;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
  font-size: 1rem;
  cursor: pointer;
}

.close:hover {
  background: rgba(255, 255, 255, 0.22);
}

@media (max-width: 600px) {
  .details__inner {
    flex-direction: column;
  }

  .details__image {
    width: 70%;
  }
}
</style>
