# Stock Manager : application de gestion de stock

Application web de gestion de stock développée pendant mon **stage de perfectionnement à l'École Nationale d'Administration (ENA)**, à la Direction des Systèmes d'Information (janvier à février 2026).

## Fonctionnalités

- **Tableau de bord** : articles actifs, stock OK, alertes, ruptures, entrées et sorties du mois, dernières opérations
- **Entrées de stock** : réception de marchandise avec fournisseur, prix unitaire, bon de livraison et facture
- **Sorties de stock** : sorties vers les employés et les directions, avec génération d'une **fiche de décharge en PDF**
- **État du stock** : filtres par catégorie et par magasin, statuts OK, alerte et rupture selon un seuil
- **Gestion des référentiels** : articles, catégories, magasins, fournisseurs, directions et employés
- **Rôles** : un espace administrateur complet et un espace utilisateur limité aux opérations de stock

## Technologies

- **Back-end** : Laravel 12 (PHP 8.2)
- **Base de données** : MySQL
- **Front-end** : Blade, Bootstrap 5, Bootstrap Icons
- **PDF** : DomPDF
- **Conception** : UML

## Installation

```bash
git clone https://github.com/hibamokbali/gestion-stock-laravel.git
cd gestion-stock-laravel
composer install
cp .env.example .env
php artisan key:generate
# Configurer la base MySQL dans le fichier .env, puis :
php artisan migrate --seed
php artisan serve
```

## Auteure

**Hiba MEGUEBLI**, étudiante en développement full-stack à l'ISET Charguia
[LinkedIn](https://www.linkedin.com/in/hiba-meguebli-dev)
