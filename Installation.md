<h1 align=center>
Installation
</h1>

## Prérequis
- **Node.js** 16+
- **npm** ou **yarn** ou **bun**

- Une **clé API** Gemini _(gratuite)_

## Installation pas à pas
### **Cloner/Extraire** le projet
`git clone https://github.com/votre-repo/wave-code-corrector.git`
`cd wave-code-corrector`

### Installer les **dépendances**
`npm install`

### Obtenir une **clé API** Gemini
- Allez sur [Google AI Studio](https://aistudio.google.com)
- Connectez-vous avec votre compte _Google_
- Créez une nouvelle **clé API**
- **Copiez** la clé générée

- **Lancer** l'application
`npm start`

### Créer un exécutable
Pour créer un exécutable de l'application :
- Pour _Windows_
`npm run build-win`

- Pour _macOS_
`npm run build-mac`

- Pour _Linux_
`npm run build-linux`
Les fichiers exécutables seront générés dans le dossier `dist/`.