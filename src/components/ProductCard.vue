<template>
  <!-- Toute la carte est en verre ; elle réagit au survol -->
  <Liqvued
    class="product-card"
    :radius="28"
    :bezel="hovered ? 34 : 26"
    :thickness="hovered ? 72 : 46"
    :refraction="2"
    :magnification="hovered ? 0.12 : 0"
    :blur="0.6"
    :specular-opacity="hovered ? 0.9 : 0.6"
    glass-background="rgba(255, 255, 255, 0.06)"
    @mouseenter="hovered = true"
    @mouseleave="hovered = false"
  >
    <div class="card__inner">
      <div class="image-wrapper">
        <img :src="product.image" :alt="product.title" class="product-image" />
        <span class="price">{{ product.price.toFixed(2) }} $</span>
      </div>

      <div class="product-info">
        <span class="category">{{ product.category }}</span>
        <h2>{{ product.title }}</h2>
        <p class="rating">
          ⭐ {{ product.rating.rate }} ({{ product.rating.count }} avis)
        </p>

        <!-- $emit envoie un événement au parent (App.vue) avec le produit -->
        <button @click="$emit('show-details', product)">Voir les détails</button>
      </div>
    </div>
  </Liqvued>
</template>

<script>
import { Liqvued } from "liqvued";
import "liqvued/style.css";

export default {
  components: { Liqvued },

  // props : données reçues du parent (App.vue → ProductCard)
  props: {
    product: {
      type: Object,
      required: true,
    },
  },

  // emits : événements envoyés au parent (ProductCard → App.vue)
  emits: ["show-details"],

  data() {
    return {
      hovered: false, // true quand la souris est sur la carte
    };
  },
};
</script>

<style scoped>
.product-card {
  transition: transform 0.45s cubic-bezier(0.2, 0.8, 0.2, 1.4);
}

.product-card:hover {
  transform: translateY(-8px) scale(1.02);
}

.card__inner {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 12px;
  box-sizing: border-box;
}

.image-wrapper {
  position: relative;
  height: 200px;
  padding: 24px;
  border-radius: 20px;
  background: #fff;
}

.product-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.price {
  position: absolute;
  left: 10px;
  bottom: 10px;
  padding: 6px 12px;
  border-radius: 999px;
  background: #0a0a0b;
  color: #fff;
  font-size: 0.9rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}

.product-info {
  display: flex;
  flex: 1;
  flex-direction: column;
  padding: 16px 8px 6px;
}

.category {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.6);
}

h2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 2.5em;
  margin: 6px 0 8px;
  font-size: 1rem;
  font-weight: 600;
  line-height: 1.25;
  color: #fff;
  text-shadow: 0 1px 8px rgba(0, 0, 0, 0.4);
}

.rating {
  margin: 0 0 16px;
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.65);
}

button {
  margin-top: auto;
  padding: 12px;
  border: none;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.92);
  color: #0a0a0b;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, transform 0.2s;
}

button:hover {
  background: #fff;
  transform: scale(1.03);
}
</style>
