# 🍽️ Mondelys – Plateforme de Restaurant

## 📌 Présentation du projet

**Mondelys** est une application web dédiée à la gestion et à la présentation d'un restaurant spécialisé dans la cuisine tunisienne et orientale.

Le projet propose une interface permettant aux clients de découvrir le menu, consulter les informations du restaurant, effectuer des réservations et partager leurs avis.

Il comprend également un espace d'administration destiné à faciliter la gestion des activités du restaurant.

## 🎯 Objectifs

- Présenter les plats et les spécialités culinaires.
- Offrir une expérience utilisateur simple et intuitive.
- Faciliter les demandes de réservation.
- Permettre aux clients de partager leurs avis.
- Fournir une interface d'administration pour gérer le contenu et les interactions.

## ✨ Fonctionnalités

### 👤 Espace client
- Page d'accueil et présentation du restaurant.
- Consultation du menu.
- Formulaire de réservation.
- Formulaire de contact.
- Soumission d'avis clients.

### 🔐 Espace administrateur
- Authentification administrateur.
- Tableau de bord.
- Gestion des réservations et des avis.
- Gestion des paramètres du site.

## 🛠️ Technologies utilisées

- **HTML5 :** structure des pages web.
- **CSS3 :** mise en forme et animations.
- **JavaScript :** interactions et fonctionnalités dynamiques.
- **Node.js :** environnement backend.
- **SQL :** gestion de la base de données.

## 🏗️ Structure du projet

```text
Mondelys/
│
├── backend/             # Logique serveur
├── images/              # Images et ressources visuelles
├── .vscode/             # Configuration de développement
│
├── index.html           # Page d'accueil
├── menu.html            # Menu du restaurant
├── reservation.html     # Réservations
├── contact.html         # Contact
│
├── adminLogin.html      # Connexion administrateur
├── DashboradAdmin.html  # Tableau de bord
├── contactAdmin.html    # Gestion des avis et contacts
├── resAdmin.html        # Gestion des réservations
├── reviwAdmin.html      # Gestion des avis
├── settingsAdmin.html   # Paramètres administrateur
│
├── style.css            # Styles principaux
├── styleAdmin.css       # Styles administration
├── main.js              # Logique frontend
├── adminApi.js          # Communication avec l'API
├── navAdmin.js          # Navigation administrateur
└── mondelys_db.sql      # Base de données
```

## 🚀 Installation et démarrage

1. Cloner le dépôt :

```bash
git clone https://github.com/tasnimayari/Mondelys.git
```

2. Accéder au dossier du projet :

```bash
cd Mondelys
```

3. Installer les dépendances :

```bash
npm install
```

4. Configurer la base de données à partir du fichier `mondelys_db.sql`.

5. Lancer le projet à l'aide du script de démarrage adapté à votre environnement :

- `start-project.bat` sous Windows.
- `start-project.ps1` sous PowerShell.

---

⭐ *Mondelys – Une expérience culinaire tunisienne et orientale à portée de clic.*
