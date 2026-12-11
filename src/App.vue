<template>
  <div class="page">
    <!-- Grand titre -->
    <header class="hero">
      <span class="eyebrow">Exercice API · Vue.js</span>
      <h1>Mes<br />articles.</h1>
      <p class="lead">
        {{ articles.length }} articles récupérés depuis JSONPlaceholder,
        affichés sous du verre liquide.
      </p>
    </header>

    <p v-if="loading" class="status">Chargement des articles...</p>

    <p v-else-if="error" class="status status--error">
      {{ error }}
    </p>

    <div v-else class="grid">
      <!-- Chaque article a une photo en fond -->
      <article
        v-for="article in articles"
        :key="article.id"
        class="card"
        :style="{
          backgroundImage: `url(https://picsum.photos/seed/${article.id}/600/600)`,
        }"
      >
        <!-- Le contenu est posé dans un panneau en Liquid Glass -->
        <Liqvued
          :radius="20"
          :bezel="24"
          :thickness="40"
          :refraction="1.5"
          :blur="0.6"
        >
          <div class="card__content">
            <h2>{{ article.title }}</h2>
            <p>{{ article.body }}</p>
          </div>
        </Liqvued>
      </article>
    </div>
  </div>
</template>

<script>
// On importe le composant Liqvued et son CSS
import { Liqvued } from "liqvued";
import "liqvued/style.css";

export default {
  // On déclare le composant pour pouvoir l'utiliser dans le template
  components: { Liqvued },

  data() {
    return {
      articles: [],
      loading: true,
      error: "",
    };
  },

  // async permet d'utiliser await dans une fonction
  async mounted() {
    // try : contient le code que l'on souhaite exécuter
    try {
      // await attend le résultat d'une opération asynchrone
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/posts",
      );

      // response.ok vérifie si la réponse HTTP indique un succès (statut 200-299)
      if (!response.ok) {
        throw new Error("Erreur lors de la récupération des données");
      }

      this.articles = await response.json();
    } catch (error) {
      // catch : récupère une éventuelle erreur
      this.error = error.message;
    } finally {
      // finally : s'exécute à la fin, qu'il y ait une erreur ou non
      this.loading = false;
    }
  },
};
</script>

<style scoped>
/* Fond noir sur toute la page */
:global(body) {
  margin: 0;
  background: #0a0a0b;
  color: #f5f5f7;
  font-family:
    -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto,
    sans-serif;
  -webkit-font-smoothing: antialiased;
}

.page {
  max-width: 1100px;
  margin: 0 auto;
  padding: 96px 24px 120px;
}

/* ---------- Grand titre ---------- */
.hero {
  margin-bottom: 64px;
}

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
  line-height: 0.88;
  letter-spacing: -0.05em;
  /* Texte en dégradé : blanc en haut, gris en bas */
  background: linear-gradient(180deg, #fff 30%, #6e6e73);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.lead {
  max-width: 420px;
  margin: 24px 0 0;
  font-size: 1.05rem;
  line-height: 1.5;
  color: #8e8e93;
}

/* ---------- États ---------- */
.status {
  font-size: 1.1rem;
  color: #8e8e93;
}

.status--error {
  color: #ff453a;
}

/* ---------- Grille de cartes ---------- */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

/* La carte = la photo, le verre est posé en bas */
.card {
  display: flex;
  align-items: flex-end;
  aspect-ratio: 1;
  padding: 12px;
  border-radius: 28px;
  background-color: #1c1c1e; /* visible pendant le chargement de l'image */
  background-size: cover;
  background-position: center;
}

.card__content {
  padding: 16px 18px;
  color: white;
  text-shadow: 0 1px 6px rgba(0, 0, 0, 0.4);
}

h2 {
  margin: 0 0 6px;
  font-size: 1.1rem;
  font-weight: 650;
  line-height: 1.25;
}

h2::first-letter {
  text-transform: uppercase;
}

.card__content p {
  margin: 0;
  font-size: 0.9rem;
  line-height: 1.45;
  opacity: 0.9;
}
</style>
