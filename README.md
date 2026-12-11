# API Vue — Exercices CPNV

Petite application **Vue.js 3** (Option API) qui récupère des articles depuis l'API publique
[JSONPlaceholder](https://jsonplaceholder.typicode.com/) et les affiche avec un effet **Liquid Glass**.

Projet réalisé dans le cadre du module Vue.js au CPNV.

## Prérequis

À installer sur ta machine avant de commencer :

- [Node.js](https://nodejs.org/) (version LTS), qui inclut npm
- [Git](https://git-scm.com/)
- Un éditeur de code, par exemple [Visual Studio Code](https://code.visualstudio.com/)
- **Google Chrome** ou **Microsoft Edge** pour voir l'effet Liquid Glass complet

Pour vérifier que Node.js et npm sont installés :

```shell
node -v
npm -v
```

## Installation

1. Cloner le dépôt :

   ```shell
   git clone https://github.com/Ruben-rtc/API-Vue.git
   cd API-Vue
   ```

2. Se placer sur la branche de l'exercice voulu :

   ```shell
   git switch Exercice1
   ```

3. Installer les dépendances :

   ```shell
   npm install
   ```

   Cette commande installe tout ce qui est listé dans `package.json`, notamment :

   | Package   | Rôle                                    |
   | --------- | --------------------------------------- |
   | `vue`     | Le framework Vue.js 3                   |
   | `vite`    | Le serveur de développement et le build |
   | `liqvued` | Le composant pour l'effet Liquid Glass  |

## Lancer le projet

```shell
npm run dev
```

Puis ouvrir l'adresse indiquée dans le terminal, généralement :

```text
http://localhost:5173/
```

## Branches

| Branche     | Contenu                                           |
| ----------- | ------------------------------------------------- |
| `main`      | Uniquement ce README                              |
| `Exercice1` | Affichage des articles de l'API avec Liquid Glass |

## Notes

- **Liquid Glass** : la réfraction complète ne fonctionne que dans les navigateurs basés sur
  Chromium (Chrome, Edge, Opera). Firefox et Safari affichent un simple flou à la place.
- Les images des articles viennent de [Picsum Photos](https://picsum.photos/). Il faut donc une
  connexion internet pour les voir.
