# 04 — Guide de réplication

Ce guide s'adresse aux organisations de la société civile qui souhaitent construire un assistant juridique ou électoral comparable dans leur propre pays.

## Prérequis

### Compétences
- un·e développeur·se à l'aise avec une technologie serveur (Node.js, Python…) ;
- une personne ayant une **compétence juridique** pour sélectionner et vérifier les textes ;
- une personne capable de tester l'assistant **dans chaque langue cible**.

### Comptes et services

| Besoin | Exemple de service | Coût indicatif |
|---|---|---|
| Canal de messagerie | API WhatsApp Business (Meta) | Gratuit pour les conversations initiées par l'utilisateur, dans certaines limites |
| Hébergement du serveur | Render, Railway, ou un petit VPS | Offre gratuite, ou quelques dollars par mois |
| Base de données | MongoDB Atlas | Offre gratuite (512 Mo) suffisante |
| Base vectorielle | Qdrant Cloud | Offre gratuite suffisante pour quelques milliers d'articles |
| IA (vecteurs et rédaction) | Google Gemini, ou un autre fournisseur | Offre gratuite, ou quelques dollars par mois selon le trafic |
| Tableau de bord | Vercel, ou le même hébergeur | Offre gratuite |

Notre service a fonctionné en 2026 avec des **coûts d'infrastructure très faibles**, en s'appuyant principalement sur des offres gratuites.

## Étapes

### Étape 1 — Délimiter le périmètre (1 à 2 semaines)
Choisissez précisément les textes à couvrir et les publics visés. Un périmètre étroit et bien maîtrisé (par exemple le code électoral et les textes sur les collectivités) vaut mieux qu'un périmètre large et approximatif.

### Étape 2 — Constituer le corpus (2 à 4 semaines)
Suivez la méthode décrite dans [03 — Corpus juridique](03-corpus-juridique.md) : collecte, nettoyage, découpage article par article, identifiant commun entre les langues. **C'est l'étape la plus longue et la plus importante.** La qualité des réponses dépend d'abord de la qualité du corpus.

### Étape 3 — Indexer (quelques jours)
Calculez un vecteur pour chaque article et chargez-le dans la base vectorielle, avec sa langue et son identifiant.

### Étape 4 — Construire le moteur de réponse (2 à 3 semaines)
Mettez en place la chaîne décrite dans [02 — Méthodologie](02-methodologie.md). Les points d'attention sont les suivants :
- rédigez les consignes données à l'IA pour qu'elle **réponde uniquement à partir des articles fournis** ;
- calibrez le **seuil de pertinence** sur un jeu de questions réelles. S'il est trop bas, l'assistant répond hors sujet ; s'il est trop haut, il refuse de répondre à des questions légitimes ;
- prévoyez une réponse honnête lorsqu'aucun texte ne correspond.

### Étape 5 — Brancher WhatsApp (quelques jours)
Créez une application Meta, configurez le numéro WhatsApp Business et le *webhook* qui transmet les messages à votre serveur.

### Étape 6 — Protéger et maîtriser les coûts (1 semaine)
Ajoutez un filtrage des messages simples, un cache, des limites d'utilisation par utilisateur et un budget quotidien d'appels à l'IA. Voir [05 — Éthique et sécurité](05-ethique-securite.md).

### Étape 7 — Tester avec de vrais utilisateurs (2 semaines)
Constituez une liste d'une centaine de questions réelles, dans chaque langue, avec la réponse juridique attendue. Mesurez le taux de bonnes réponses et ajustez le seuil, les consignes et le corpus.

### Étape 8 — Suivre (en continu)
Un tableau de bord, même simple, est indispensable pour voir les questions posées, celles restées sans réponse (ce qui révèle les lacunes du corpus), les coûts et les erreurs.

## Erreurs à éviter

- **Laisser l'IA répondre sans s'appuyer sur des textes.** C'est la principale source d'erreurs juridiques.
- **Négliger la langue majoritaire.** Dans notre cas, 92 % des questions étaient en arabe.
- **Mettre en cache les réponses « je ne sais pas ».** Une lacune ponctuelle devient alors permanente.
- **Oublier de mettre à jour le corpus après une réforme.**
- **Tout envoyer à l'IA.** Filtrer les salutations et les messages hors sujet réduit fortement les coûts.
