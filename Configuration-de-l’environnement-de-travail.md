# Configuration de l’environnement de travail

## 1. Git

Git est un système de gestion de versions. Il permet de suivre les modifications du code, de travailler avec d'autres développeurs et de publier son travail sur GitHub.

**Version installée :** 2.56.0.windows.4

**Vérification :**

```bash
git --version
```

**Installation :** [[Site officiel de Git](https://git-scm.com/downloads)](https://git-scm.com/downloads)

**Documentation :** [[Documentation officielle de Git](https://git-scm.com/doc)](https://git-scm.com/doc)

## 2. Visual Studio Code

Visual Studio Code est un éditeur de code permettant de développer des applications. Il propose des extensions pour faciliter la programmation et l'intégration avec Git.

Dans le cadre de ce cours, Visual Studio Code est utilisé à la place de WebStorm, avec l'autorisation de l'enseignant.

**Version installée :** 1.103.2 (64 bits)

**Vérification :**

```bash
code --version
```

**Installation :** [[Site officiel de Visual Studio Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)

**Documentation :** [[Documentation officielle de VS Code](https://code.visualstudio.com/docs)](https://code.visualstudio.com/docs)

## 3. Node.js

Node.js est un environnement d'exécution JavaScript qui permet d'exécuter du code JavaScript en dehors d'un navigateur. Il est notamment utilisé pour développer des applications côté serveur.

**Version installée :** 25.2.1

**Vérification :**

```bash
node --version
```

**Installation :** [[Site officiel de Node.js](https://nodejs.org/)](https://nodejs.org/)

**Documentation :** [[Documentation officielle de Node.js](https://nodejs.org/docs/latest/api/)](https://nodejs.org/docs/latest/api/)

## 4. NPM

NPM est le gestionnaire de paquets de Node.js. Il permet d'installer et de gérer les bibliothèques et dépendances nécessaires aux projets JavaScript.

NPM est installé avec Node.js.

**Version installée :** 11.6.2

**Vérification :**

```powershell
npm.cmd --version
```

La commande `npm.cmd` est utilisée dans PowerShell pour éviter le blocage du script `npm.ps1` par la politique d'exécution.

**Installation et documentation :** [[Documentation officielle de NPM](https://docs.npmjs.com/)](https://docs.npmjs.com/)

## 5. Vérification globale

Les commandes suivantes permettent de vérifier rapidement les versions des logiciels installés :

```powershell
git --version
code --version
node --version
npm.cmd --version
```

Les résultats obtenus confirment que les logiciels nécessaires au développement sont installés et fonctionnels.