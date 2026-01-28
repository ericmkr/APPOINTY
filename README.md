# 📅 APPOINTY

**APPOINTY** est une application web de gestion des rendez-vous développée avec **Laravel**.  
Elle permet aux professionnels de gérer facilement leurs disponibilités et aux clients de réserver des rendez-vous en ligne, sans friction.

---

## 🚀 Objectif du projet

Automatiser la prise et la gestion des rendez-vous pour les PME, indépendants et services locaux, tout en offrant une solution simple, rapide et scalable adaptée au contexte africain.

---

## 🎯 Fonctionnalités principales

### 👤 Côté client
- Réservation de rendez-vous en ligne
- Choix du service et de l’horaire
- Confirmation automatique
- Annulation ou report de rendez-vous

### 🧑‍💼 Côté administrateur
- Tableau de bord des rendez-vous
- Gestion des services (durée, prix)
- Gestion des disponibilités
- Gestion des clients
- Statut des rendez-vous (confirmé, annulé, terminé)

---

## 🛠️ Stack technique

- **Backend** : Laravel 10+
- **Frontend** : Blade + Bootstrap
- **Base de données** : MySQL / MariaDB
- **Authentification** : Laravel Breeze
- **Architecture** : MVC (Model – View – Controller)

---

## 📂 Structure du projet (simplifiée)

```bash
app/
 ├── Models/
 ├── Http/
 │   ├── Controllers/
 │   └── Middleware/
resources/
 ├── views/
 │   ├── auth/
 │   ├── admin/
 │   └── client/
routes/
 ├── web.php
database/
 ├── migrations/
 ```

## ⚙️ Installation & configuration

### 1️⃣ Cloner le projet
``` bash
git clone https://github.com/ericmkr/APPOINTY.git```
cd appointy
```

### 2️⃣ Installer les dépendances
``` bash
composer install
npm install
npm run dev
```

### 3️⃣ Configuration de l’environnement
``` bash
cp .env.example .env
php artisan key:generate
```

## Configurer la base de données dans le fichier .env :

``` env
DB_DATABASE=appointy
DB_USERNAME=root
DB_PASSWORD=
```
### 4️⃣ Migration de la base de données
``` bash
php artisan migrate
```

### 5️⃣ Lancer le serveur
``` bash
php artisan serve
```

Accéder à l’application :
👉 http://127.0.0.1:8000

## 🧪 Comptes de test (optionnel)
Rôle    |	       Email         |  Mot de passe
Admin   |	admin@appointy.test  |	password
Client  |	client@appointy.test |	password

## 📈 Évolutions prévues
- Notifications email / WhatsApp

- Paiement Mobile Money

- Statistiques et rapports

- Gestion multi-utilisateurs

- API REST pour application mobile

- Mode SaaS (abonnements)

## 🤝 Contribution
Les contributions sont bienvenues :

- Fork le projet

- Crée une branche (feature/ma-feature)

- Commit tes changements

- Ouvre une Pull Request

## 📄 Licence
Ce projet est sous licence MIT.

## ✨ Auteur
Victor Eric Moukouri (mkr)
Vision : créer des solutions numériques simples, utiles et adaptées aux réalités locales.