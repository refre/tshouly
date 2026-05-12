# Tshouly Concept — Site Web

Site vitrine statique pour **Tshouly Concept**, une compagnie belge spécialisée dans la valorisation de talents et le coaching pour particuliers et entreprises. Slogan : *"Luxury to Design your own life"*.

## Pages

| Fichier | Description |
|---|---|
| `index.html` | Page d'accueil avec slider photo (Camera.js) et présentation générale |
| `services.html` | Détail des trois pôles de services |
| `folio.html` | Portfolio / réalisations |
| `media.html` | Médiathèque (photos, vidéos) |
| `partenaire.html` | Page des partenaires |
| `contact.html` | Formulaire de contact |
| `search.php` | Résultats de recherche interne |
| `404.html` | Page d'erreur personnalisée |

## Services proposés

1. **Valorisation des talents (Talent Spreading)**  
   Accompagnement d'artistes et de sportifs dans leur promotion et leur image pour atteindre un statut professionnel — suivi journalier et bilan hebdomadaire.

2. **Service aux entreprises (Business Support)**  
   Formations et solutions sur mesure : révision CV / lettre de motivation, amélioration de la gestion des tâches, team building, promotion d'entreprise.

3. **Développement personnel durable (Life Coaching)**  
   Confiance en soi, condition physique (entraîneur personnel), élaboration d'un projet de vie.

## Stack technique

- HTML5 / CSS3 statique (pas de framework back-end côté pages principales)
- **Bootstrap 2** (grille responsive)
- **jQuery** + plugins : Camera.js (slider), Superfish (menu), EqualHeights, UItoTop, Tweet, MobileMenu
- **PHP** pour le formulaire de contact (`bat/MailHandler.php`) et la recherche (`search.php`)
- Intégration **Facebook SDK** (bouton Like)
- Sous-section **`talent/`** : installation WordPress séparée

## Structure des dossiers

```
/
├── index.html          # Accueil
├── services.html       # Services
├── folio.html          # Portfolio
├── media.html          # Médias
├── partenaire.html     # Partenaires
├── contact.html        # Contact
├── css/                # Feuilles de style (Bootstrap, Camera, style perso)
├── js/                 # Scripts JavaScript
├── img/                # Images et icônes
├── bat/                # Scripts PHP (envoi de mails)
├── search/             # Moteur de recherche (PHP + CSS + JS)
├── talent/             # Site WordPress intégré
└── old/                # Anciennes versions archivées
```

## Réseaux sociaux

- Twitter : [@tshouly](https://twitter.com/tshouly)
- Facebook : [Tshouly Life Concept](https://www.facebook.com/Tshoulylifeconcept)
