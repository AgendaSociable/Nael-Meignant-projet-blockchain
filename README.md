# TD3 - Smart Contract Voting

réalisé par : Téo Artmeier, All Ott, Marthe Brau et Naël Meignant.
Système de vote décentralisé développé avec Solidity, Hardhat et React. Ce projet permet de créer un vote on-chain avec des candidats, un système de cooldown entre les votes, et un suivi en temps réel des résultats.


lien etherscan : https://sepolia.etherscan.io/address/0xd5306935e615741b7C84D95968E4130c907009B2
lien vercel : https://projet-blockchain-drab.vercel.app/

## 📋 Table des matières

1. [Prérequis](#prérequis)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Déploiement local](#déploiement-local)
5. [Déploiement sur Sepolia](#déploiement-sur-sepolia)
6. [Lancement du frontend](#lancement-du-frontend)
7. [Partager avec d'autres](#partager-avec-dautres)
8. [Structure du projet](#structure-du-projet)
9. [Dépannage](#dépannage)

## 🔧 Prérequis

### Logiciels nécessaires

- **Node.js** (v18 ou supérieur) : [https://nodejs.org](https://nodejs.org)
- **Git** : [https://git-scm.com](https://git-scm.com)
- **MetaMask** (extension navigateur) : [https://metamask.io](https://metamask.io)
- **Ganache** (pour le développement local) : [https://trufflesuite.com/ganache](https://trufflesuite.com/ganache)

### Comptes nécessaires

- **Compte Alchemy** (gratuit) : [https://alchemy.com](https://alchemy.com)
  - Créer une application Ethereum sur le réseau Sepolia
  - Récupérer l'URL HTTPS

## 💿 Installation

### 1. Cloner et installer les dépendances

```bash
# Se placer dans le dossier du projet
cd projet-blockchain

# Installer les dépendances Hardhat
npm install

# Installer les dépendances du frontend
cd frontend
npm install
cd ..
```

### 2. Configuration initiale

Créer un fichier `.env` à la racine du projet :

```bash
# Linux/Mac
touch .env

# Windows PowerShell
New-Item .env
```

Contenu du fichier `.env` :

```env
ALCHEMY_URL=https://eth-sepolia.g.alchemy.com/v2/VOTRE_CLE_API
PRIVATE_KEY=0xVOTRE_CLE_PRIVEE_METAMASK
```

**⚠️ Important :** 
- Utiliser un wallet dédié au cours (jamais votre wallet principal avec des vrais ETH)
- Ne jamais committer ce fichier (déjà dans `.gitignore`)

#### Obtenir les clés :

**Alchemy :**
1. Créer un compte sur [alchemy.com](https://alchemy.com)
2. Créer une nouvelle app → Ethereum → Sepolia
3. Copier l'URL HTTPS

**Clé privée MetaMask :**
1. Dans MetaMask, cliquer sur les 3 points du compte
2. "Détails du compte" → "Exporter la clé privée"
3. Entrer le mot de passe et copier la clé (elle commence par `0x`)

## 🖥️ Déploiement local

### 1. Lancer Ganache

Ouvrir l'application Ganache et vérifier :
- Port : `8545`
- Chain ID : `1337`

### 2. Compiler le contrat

```bash
cd projet-blockchain
npx hardhat compile
```

### 3. Déployer

```bash
npx hardhat run scripts/deploy.js --network ganache
```

**Note :** Le script ajoute automatiquement 3 candidats (Alice, Bob, Charlie).

### 4. Récupérer l'adresse

L'adresse du contrat s'affiche dans le terminal. La copier et la mettre dans `frontend/src/config.js` :

```javascript
export const CONTRACT_ADDRESS_GANACHE = "0xVOTRE_ADRESSE";
export const IS_PRODUCTION = false;
```

## 🌐 Déploiement sur Sepolia

### 1. Obtenir des ETH de test

Récupérer des ETH Sepolia gratuits :
- [Google Cloud Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia)
- Entrer l'adresse publique du wallet (pas la clé privée)

### 2. Déployer

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

Attendre ~30 secondes pour la confirmation.

### 3. Vérifier sur Etherscan

L'URL s'affiche dans le terminal :
```
https://sepolia.etherscan.io/address/0xVOTRE_ADRESSE
```

### 4. Mettre à jour la configuration

Dans `frontend/src/config.js` :

```javascript
export const CONTRACT_ADDRESS_SEPOLIA = "0xVOTRE_ADRESSE_SEPOLIA";
export const IS_PRODUCTION = true;
```

## 🎨 Lancement du frontend

### Mode développement

```bash
cd frontend
npm run dev
```

Ouvrir [http://localhost:5173](http://localhost:5173)

### Mode production (build)

```bash
cd frontend
npm run build
```

Le dossier `dist/` contient les fichiers statiques prêts à être hébergés.

## 🚀 Partager avec d'autres

### Option 1 : Hébergement Vercel (Recommandé)

1. Créer un compte sur [vercel.com](https://vercel.com)
2. Importer le projet GitHub (ou glisser-déposer le dossier `frontend/dist`)
3. Déployer
4. Partager l'URL générée

```bash
# Pour mettre à jour après modification
cd frontend
npm run build
# Puis redéployer sur Vercel
```

### Option 2 : Partager l'adresse du contrat

Donner simplement l'adresse Sepolia à vos amis. Ils peuvent :
- Voir les résultats sur Etherscan
- Interagir via MetaMask (onctions "Write Contract")

### Ce dont ont besoin les autres utilisateurs

1. **MetaMask** installé
2. **ETH Sepolia** gratuits (faucet)
3. Être sur le réseau **Sepolia** dans MetaMask
4. L'URL de votre frontend (ou l'adresse du contrat)

## 📁 Structure du projet

```
projet-blockchain/
├── contracts/
│   └── Vote.sol              # Contrat Solidity
├── scripts/
│   ├── deploy.js             # Script de déploiement
│   └── test-console.js       # Tests
├── frontend/
│   ├── src/
│   │   ├── App.jsx           # Application React
│   │   ├── config.js         # Configuration réseau/adresse
│   │   ├── App.css           # Styles
│   │   └── abi.json          # Interface du contrat
│   └── dist/                 # Build production (généré)
├── hardhat.config.js         # Configuration Hardhat
├── .env                      # Variables d'environnement (non versionné)
└── README.md                 # Ce fichier
```

## 🐛 Dépannage

### Erreur "insufficient funds"
- **Cause** : Pas assez d'ETH Sepolia
- **Solution** : Récupérer des ETH gratuits sur le faucet Google Cloud

### Erreur "network does not support ENS"
- **Cause** : Mauvais réseau sélectionné dans MetaMask
- **Solution** : Basculez sur Sepolia (ou Ganache selon la config)

### Erreur "nonce too low"
- **Cause** : Cache MetaMask désynchronisé
- **Solution** : MetaMask → Paramètres → Avancé → "Réinitialiser le compte"

### Erreur "cannot estimate gas"
- **Cause** : Un `require()` du contrat bloque la transaction
- **Solution** : Vérifier le cooldown (1 min entre votes) et l'ID candidat

### Le frontend ne trouve pas le contrat
- Vérifier que `CONTRACT_ADDRESS` dans `config.js` correspond bien au réseau utilisé
- Vérifier `IS_PRODUCTION` (false pour Ganache, true pour Sepolia)

### Les images des candidats ne chargent pas
- Vérifier la connexion internet (avatars chargés depuis DiceBear)
- Les emojis s'affichent en fallback automatiquement

## 📝 Fonctionnalités du contrat

| Fonction | Type | Description |
|----------|------|-------------|
| `getCandidate(uint256)` | View | Infos d'un candidat (nom + votes) |
| `getTotalVotes()` | View | Nombre total de votes |
| `getTimeUntilNextVote(address)` | View | Temps restant avant prochain vote |
| `getWinner()` | View | Candidat avec le plus de votes |
| `vote(uint256)` | Écriture | Voter pour un candidat |
| `addCandidate(string)` | Écriture | Ajouter un candidat (admin uniquement) |

**Events :**
- `VoteCast` : Émis à chaque vote
- `CandidateAdded` : Émis quand un candidat est ajouté

**Sécurité :**
- Cooldown de 1 minute entre deux votes
- Vérification des IDs candidats
- Protection admin sur `addCandidate`

## 📄 Licence

© 2026 - Projet étudiant 3WEB3 Bloc 4
