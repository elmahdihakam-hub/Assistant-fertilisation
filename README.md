# Assistant Fertilisation — projet autonome

Version déployable de l'outil, à héberger sur votre propre domaine.

## Comment ça marche

- Le dossier `src/` contient l'application React (formulaire + affichage des résultats).
- Le dossier `api/` contient une petite fonction serveur (`fertilisation.js`) qui appelle l'API Claude. C'est elle qui détient la clé API — jamais le navigateur. C'est indispensable : une clé API mise directement dans le code du site serait visible par n'importe quel visiteur (menu "Inspecter" du navigateur) et pourrait être volée et utilisée à vos frais.
- L'historique des analyses est stocké dans le navigateur de chaque visiteur (`localStorage`), donc propre à chaque appareil. Pour un historique partagé entre plusieurs utilisateurs/appareils, il faudrait ajouter une vraie base de données — dites-le-moi si vous voulez cette évolution.

## 1. Prérequis

- [Node.js](https://nodejs.org) version 18 ou plus (pour installer et tester en local)
- Un compte gratuit sur [vercel.com](https://vercel.com) (hébergement)
- Une clé API Anthropic, obtenue sur [console.anthropic.com](https://console.anthropic.com) (section "API Keys"). C'est un compte séparé de votre abonnement Claude.ai habituel, facturé à l'usage.

## 2. Installation locale

```bash
npm install
cp .env.example .env.local
# puis ouvrez .env.local et collez votre vraie clé API
```

## 3. Tester en local

`npm run dev` seul ne suffit pas ici, car il ne fait tourner que la partie visuelle, pas la fonction `/api`. Utilisez plutôt la CLI Vercel, qui simule l'environnement complet :

```bash
npm install -g vercel
vercel dev
```

Puis ouvrez l'adresse affichée dans le terminal (en général http://localhost:3000).

## 4. Déployer

Le plus simple : passer par GitHub.

1. Créez un dépôt GitHub et poussez ce dossier dedans.
2. Sur [vercel.com](https://vercel.com), cliquez "Add New Project", puis sélectionnez ce dépôt.
3. Dans "Environment Variables", ajoutez `ANTHROPIC_API_KEY` avec votre vraie clé.
4. Cliquez "Deploy". Vercel construit le site et vous donne une adresse en `.vercel.app`.

Alternative en ligne de commande, sans GitHub :

```bash
vercel
# puis, une fois satisfait :
vercel --prod
```

Vercel vous demandera d'ajouter `ANTHROPIC_API_KEY` s'il ne la trouve pas.

## 5. Mettre votre propre nom de domaine

Dans le tableau de bord Vercel du projet : **Settings → Domains → Add**, entrez votre domaine (ex. `fertilisation.mondomaine.com`), puis suivez les instructions pour ajouter l'enregistrement DNS indiqué chez votre registrar. La propagation prend de quelques minutes à quelques heures.

## Coût d'usage de l'API

Facturé à l'usage par Anthropic (pas d'abonnement fixe). Une analyse complète (3 options) représente environ 3 appels courts : cela reste de l'ordre de quelques centimes par analyse avec le modèle utilisé ici. Tarifs exacts et à jour : [la page tarifs de la Claude Platform](https://platform.claude.com).

## Personnaliser

- **Modèle utilisé** : dans `api/fertilisation.js`, la ligne `model: "claude-sonnet-5"`.
- **Longueur des réponses** : `max_tokens` dans le même fichier (actuellement 1024 ; les prompts sont conçus pour rester concis dans cette limite).
- **Couleurs / textes** : tout est dans `src/App.jsx`, y compris le bloc `<style>` en haut du composant.
