# 01 — Architecture

## Vue d'ensemble

```mermaid
flowchart LR
    C[Citoyen<br/>WhatsApp] -->|question| W[API WhatsApp<br/>Business - Meta]
    W -->|webhook| S[Serveur de l'assistant]
    S --> R{Routage<br/>du message}
    R -->|salutation, aide,<br/>hors sujet| A[Réponses<br/>prédéfinies]
    R -->|question juridique| P[Moteur de<br/>questions-réponses]
    P <--> V[(Base vectorielle<br/>articles de loi)]
    P <--> M[(Base de données<br/>corpus, cache, statistiques)]
    P <--> IA[Modèle de langage<br/>IA générative]
    S -->|réponse| W --> C
    D[Tableau de bord<br/>administration] <-->|API sécurisée| S
```

## Les composants

| Composant | Rôle | Technologie utilisée |
|---|---|---|
| **Canal citoyen** | Recevoir les questions et envoyer les réponses | API WhatsApp Business (Meta) |
| **Serveur de l'assistant** | Recevoir les messages, les router et orchestrer les traitements | Node.js / TypeScript |
| **Routage des messages** | Distinguer une vraie question juridique d'une salutation, d'une demande d'aide ou d'un message hors sujet | Petit modèle de langage de classification |
| **Moteur de questions-réponses** | Retrouver les articles pertinents et rédiger la réponse | Approche RAG (*Retrieval-Augmented Generation*) |
| **Base vectorielle** | Stocker les articles de loi sous forme de vecteurs, pour la recherche par le sens | Qdrant |
| **Base de données** | Conserver le corpus structuré, le cache des réponses et les statistiques | MongoDB |
| **Modèle de langage** | Calculer les vecteurs (*embeddings*) et rédiger les réponses | Google Gemini |
| **Tableau de bord** | Suivre le trafic, les questions, les coûts et l'état du service | Next.js |

## Principes de conception

- **Un canal que les citoyens utilisent déjà.** Il n'y a aucune application à installer et aucun compte à créer.
- **Bilingue dès la conception.** Chaque article de loi existe en version arabe et/ou française, et la recherche peut passer d'une langue à l'autre.
- **Sobriété des coûts.** Seules les vraies questions juridiques sollicitent l'IA générative. Les messages simples reçoivent une réponse prédéfinie, et les questions fréquentes sont servies depuis un cache.
- **Services hébergés à faible coût.** Le service fonctionne sur des offres d'hébergement gratuites ou à bas coût (serveur applicatif, base de données et base vectorielle dans le cloud).
- **Observabilité.** Chaque message produit un événement anonymisé, agrégé chaque jour pour le tableau de bord.
