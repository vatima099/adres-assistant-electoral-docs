# 05 — Éthique et sécurité

## Données personnelles

- **Aucune inscription.** Le citoyen écrit simplement sur WhatsApp. Il n'a ni compte à créer ni formulaire à remplir.
- **Minimisation.** Le service ne conserve que ce qui est nécessaire à son fonctionnement et à ses statistiques.
- **Masquage des numéros.** Les numéros de téléphone sont masqués dans les journaux techniques et dans le tableau de bord.
- **Durée de conservation limitée.** Les événements détaillés sont supprimés automatiquement après une durée fixée. Seules des statistiques quotidiennes agrégées et anonymes sont conservées au-delà.
- **Accès restreint.** Le tableau de bord n'est accessible qu'à l'équipe d'ADRES, par authentification.

## Fiabilité de l'information

- **Réponses fondées sur les textes.** L'IA ne rédige qu'à partir des articles de loi retrouvés, et cite l'article de référence lorsque c'est possible.
- **Honnêteté.** Si aucun texte pertinent n'est trouvé, l'assistant le dit au lieu d'improviser.
- **Neutralité.** L'assistant se limite à expliquer ce que disent les textes. Il n'exprime pas d'opinion politique.
- **Information, pas conseil.** L'assistant ne remplace ni un juriste ni les autorités électorales.

## Protection contre les abus

Un service public d'information électorale peut être visé, en particulier pendant une période électorale : tentatives de saturation, de détournement ou de manipulation des réponses. Le service intègre plusieurs protections :

- **limites d'utilisation** par utilisateur sur différentes durées ;
- **filtrage** des messages hors sujet ou anormalement longs ;
- **plafond quotidien** de consommation de l'IA, avec une réponse de repli sans interruption du service ;
- **séparation stricte** entre l'interface citoyenne et l'interface d'administration ;
- **gestion des secrets** hors du code, et accès d'administration protégé par jetons à durée limitée.

Le détail de ces mécanismes (valeurs, règles de filtrage, consignes données à l'IA) n'est volontairement **pas publié**, afin de ne pas faciliter leur contournement.

## Infrastructure et réversibilité

Les services d'hébergement (serveur, base de données, base vectorielle, tableau de bord) restent actifs tant que le projet fonctionne, et seront arrêtés en cas d'arrêt définitif du service.
