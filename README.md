# Gestion des biens immobiliers

Application de gestion de biens immobiliers (localisations, biens, locataires,
contrats, loyers, maintenance). Projet de Programmation avancée, 2ème année GSIL,
ENICarthage.

## Technologies
- C# / .NET (WinForms)
- Entity Framework Core, approche Code First
- SQLite (fichier immobilier.db), migrations dans le dossier Migrations

## Prérequis
- Windows (WinForms)
- SDK .NET 11

## Lancer l'application
    git clone https://github.com/yasminembarek-code/Gestion_des_biens_immobiliers.git
    cd Gestion_des_biens_immobiliers
    dotnet run

La base immobilier.db est incluse avec des données de démonstration.
Si elle est absente, elle est recréée automatiquement par les migrations.

## Contenu
- forms : les écrans (Tableau de bord, Localisations, Biens, Locataires, Contrats, Loyers, Maintenance)
- Model, Data, services : modèle, accès aux données, logique métier
- Migrations : schéma de la base généré par Entity Framework
- Domaine : classes du modèle objet des étapes précédentes du projet

## Binôme
- Amira Chakhari
- Yasmine Mbarek

## Rapport
Voir le fichier PDF du rapport à la racine du dépôt.
