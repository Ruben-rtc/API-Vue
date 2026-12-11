<template>
  <main class="container">
    <!-- Fond fixe : aurore colorée + points + grain, c'est ce que le verre déforme -->
    <div class="backdrop" aria-hidden="true">
      <div class="backdrop__ribbon"></div>
      <div class="backdrop__dots"></div>
      <div class="backdrop__grain"></div>
      <div class="backdrop__vignette"></div>
    </div>

    <!-- ---------- Grand titre ---------- -->
    <header>
      <span class="eyebrow">Exercice 2 · FakeStoreAPI</span>
      <h1>Le<br />catalogue.</h1>
      <p class="intro">
        Votre catalogue de produits, chargé dynamiquement depuis l'API.
      </p>
    </header>

    <!-- ---------- Barre de filtres en Liquid Glass ---------- -->
    <div class="toolbar">
      <Liqvued
        :radius="28"
        :bezel="28"
        :thickness="64"
        :refraction="2.4"
        :magnification="0.08"
        :blur="0.8"
        :specular-opacity="0.85"
        glass-background="rgba(255, 255, 255, 0.07)"
      >
        <div class="filters">
          <!-- v-model relie le champ à searchQuery -->
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Rechercher un produit..."
          />

          <!-- Catégories générées depuis l'API -->
          <select v-model="selectedCategory">
            <option value="all">Toutes les catégories</option>
            <option
              v-for="category in categories"
              :key="category"
              :value="category"
            >
              {{ category }}
            </option>
          </select>

          <select v-model="sortOrder">
            <option value="default">Tri par défaut</option>
            <option value="asc">Prix croissant</option>
            <option value="desc">Prix décroissant</option>
          </select>
        </div>
      </Liqvued>
    </div>

    <!-- ---------- États + liste des produits ---------- -->
    <p v-if="loading" class="status">Chargement des produits...</p>

    <p v-else-if="error" class="status status--error">{{ error }}</p>

    <div v-else-if="filteredProducts.length === 0" class="status">
      Aucun produit trouvé.
    </div>

    <template v-else>
      <p class="count">{{ filteredProducts.length }} produits</p>

      <div class="product-grid">
        <!-- :product envoie le produit à l'enfant, @show-details écoute son événement -->
        <ProductCard
          v-for="product in filteredProducts"
          :key="product.id"
          :product="product"
          @show-details="showDetails"
        />
      </div>
    </template>

    <!-- ---------- Fenêtre de détails ---------- -->
    <ProductDetails
      v-if="selectedProduct"
      :product="selectedProduct"
      @close="closeDetails"
    />
  </main>
</template>

<script>
import { Liqvued } from "liqvued";
import "liqvued/style.css";
import ProductCard from "./components/ProductCard.vue";
import ProductDetails from "./components/ProductDetails.vue";

export default {
  components: {
    Liqvued,
    ProductCard,
    ProductDetails,
  },

  data() {
    return {
      products: [], // tous les produits de l'API (jamais modifié)
      categories: [], // catégories disponibles
      searchQuery: "", // texte recherché
      selectedCategory: "all", // catégorie choisie
      sortOrder: "default", // ordre de tri
      selectedProduct: null, // produit affiché en détail (null = aucun)
      loading: true, // true dès le départ pour éviter "Aucun produit trouvé" au chargement
      error: "",
    };
  },

  // mounted() : appelé quand le composant est affiché
  async mounted() {
    await this.fetchProducts();
    await this.fetchCategories();
  },

  methods: {
    async fetchProducts() {
      this.loading = true;
      this.error = "";

      try {
        const response = await fetch("https://fakestoreapi.com/products");

        if (!response.ok) {
          throw new Error("Erreur lors du chargement des produits");
        }

        this.products = await response.json();
      } catch (error) {
        this.error = error.message;
      } finally {
        this.loading = false;
      }
    },

    async fetchCategories() {
      try {
        const response = await fetch(
          "https://fakestoreapi.com/products/categories",
        );

        if (!response.ok) {
          throw new Error("Impossible de récupérer les catégories");
        }

        this.categories = await response.json();
      } catch (error) {
        console.error(error);
      }
    },

    showDetails(product) {
      this.selectedProduct = product;
    },

    closeDetails() {
      this.selectedProduct = null;
    },
  },

  computed: {
    // Recalculé automatiquement quand searchQuery, selectedCategory, sortOrder ou products change
    filteredProducts() {
      // Copie du tableau : on ne modifie jamais this.products
      let result = [...this.products];

      // Recherche par nom
      if (this.searchQuery) {
        result = result.filter((product) =>
          product.title.toLowerCase().includes(this.searchQuery.toLowerCase()),
        );
      }

      // Filtrage par catégorie
      if (this.selectedCategory !== "all") {
        result = result.filter(
          (product) => product.category === this.selectedCategory,
        );
      }

      // Tri par prix
      if (this.sortOrder === "asc") {
        result.sort((a, b) => a.price - b.price);
      }

      if (this.sortOrder === "desc") {
        result.sort((a, b) => b.price - a.price);
      }

      return result;
    },
  },
};
</script>

<style scoped>
:global(body) {
  margin: 0;
  background: #050507;
  color: #f5f5f7;
  font-family:
    -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto,
    sans-serif;
  -webkit-font-smoothing: antialiased;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 96px 24px 120px;
}

/* ---------- Grand titre ---------- */
.eyebrow {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #8e8e93;
}

h1 {
  margin: 16px 0 0;
  font-size: clamp(3.5rem, 11vw, 9rem);
  font-weight: 700;
  line-height: 0.9;
  letter-spacing: -0.05em;
  padding-bottom: 0.12em; /* laisse de la place aux lettres qui descendent (g, p...) */
  background: linear-gradient(180deg, #fff 30%, #6e6e73);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.intro {
  max-width: 420px;
  margin: 24px 0 48px;
  font-size: 1.05rem;
  line-height: 1.5;
  color: #8e8e93;
}

/* ---------- Barre de filtres ---------- */
.toolbar {
  position: sticky;
  top: 20px;
  z-index: 10;
  margin-bottom: 32px;
}

.filters {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  padding: 10px;
}

.filters input,
.filters select {
  padding: 12px 16px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.06);
  color: #fff;
  font: inherit;
  font-size: 0.95rem;
  outline: none;
}

.filters input {
  flex: 1;
  min-width: 200px;
}

.filters input::placeholder {
  color: rgba(255, 255, 255, 0.45);
}

.filters input:focus,
.filters select:focus {
  border-color: rgba(255, 255, 255, 0.35);
}

/* Les options s'affichent dans une liste système : on les remet lisibles */
.filters option {
  background: #1c1c1e;
  color: #fff;
}

/* ---------- États ---------- */
.status {
  padding: 48px 0;
  text-align: center;
  font-size: 1.1rem;
  color: #8e8e93;
}

.status--error {
  color: #ff453a;
}

.count {
  margin: 0 0 16px;
  font-size: 0.9rem;
  font-weight: 600;
  color: #8e8e93;
}

/* ---------- Grille ---------- */
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 20px;
}
/* ---------- Fond derrière le verre ---------- */
/* Aurore : plusieurs dégradés radiaux colorés superposés */
.backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  overflow: hidden;
  background:
    radial-gradient(60% 50% at 15% 10%, rgba(124, 58, 237, 0.55), transparent 70%),
    radial-gradient(50% 45% at 90% 30%, rgba(14, 165, 233, 0.45), transparent 70%),
    radial-gradient(55% 50% at 60% 100%, rgba(236, 72, 153, 0.4), transparent 70%),
    radial-gradient(40% 35% at 5% 75%, rgba(20, 184, 166, 0.3), transparent 70%),
    #050507;
}

/* Ruban de lumière en diagonale (dégradé conique très flouté) */
.backdrop__ribbon {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 140vmax;
  height: 140vmax;
  transform: translate(-50%, -50%) rotate(-18deg);
  background: conic-gradient(
    from 200deg,
    transparent 0deg,
    rgba(167, 139, 250, 0.55) 40deg,
    rgba(56, 189, 248, 0.45) 80deg,
    transparent 130deg,
    transparent 220deg,
    rgba(244, 114, 182, 0.4) 270deg,
    transparent 320deg
  );
  filter: blur(70px);
  opacity: 0.55;
}

/* Trame de points : ce sont eux qu'on voit se déformer à travers le verre */
.backdrop__dots {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(255, 255, 255, 0.22) 1px, transparent 1.6px);
  background-size: 22px 22px;
  /* Les points s'estompent vers les bords */
  -webkit-mask-image: radial-gradient(ellipse 80% 70% at 50% 35%, #000 25%, transparent 80%);
  mask-image: radial-gradient(ellipse 80% 70% at 50% 35%, #000 25%, transparent 80%);
}

/* Grain léger, façon pellicule (bruit généré en SVG) */
.backdrop__grain {
  position: absolute;
  inset: -50%;
  opacity: 0.07;
  mix-blend-mode: overlay;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}

/* Bords assombris pour concentrer le regard au centre */
.backdrop__vignette {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 50% 40%, transparent 50%, rgba(0, 0, 0, 0.6));
}
</style>
