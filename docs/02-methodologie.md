# 02 — Méthodologie : le traitement d'une question

Ce document décrit le parcours d'un message, depuis son envoi par le citoyen jusqu'à la réponse.

## Étape 1 — Réception et détection de la langue

Le message arrive par WhatsApp. Sa langue (arabe ou français) est détectée automatiquement à partir des caractères utilisés. La réponse sera rédigée dans la même langue.

## Étape 2 — Filtrage des messages simples

Avant de solliciter l'IA, l'assistant identifie les messages qui n'ont pas besoin d'une recherche juridique :

- **salutations** (« Bonjour », « السلام عليكم ») : message d'accueil ;
- **demandes d'aide** : explication du fonctionnement de l'assistant ;
- **messages trop longs** : invitation à reformuler plus brièvement ;
- **messages hors sujet** : rappel poli du périmètre de l'assistant.

Un petit modèle de langage, peu coûteux, classe les messages ambigus. **En cas de doute ou de panne, le message est traité comme une question juridique** : le citoyen reçoit toujours une réponse.

## Étape 3 — Consultation du cache

Les questions sont normalisées (minuscules, ponctuation, espaces) puis comparées aux questions déjà posées récemment. Si la même question a déjà reçu une réponse, celle-ci est renvoyée immédiatement, sans appel à l'IA. C'est plus rapide et moins coûteux.

## Étape 4 — Reformulation de la question

La question du citoyen, souvent écrite en langage courant, est reformulée en une requête plus proche du vocabulaire juridique. Cette étape améliore la qualité de la recherche.

## Étape 5 — Recherche sémantique des articles

La question est transformée en **vecteur** (*embedding*), une représentation numérique de son sens. Ce vecteur est comparé à ceux de tous les articles du corpus. La recherche se fait en cascade :

1. d'abord parmi les articles **dans la langue de la question** ;
2. puis, si rien de pertinent n'est trouvé, parmi **les articles de l'autre langue** ;
3. enfin, en dernier recours, par une recherche classique par mots-clés.

Seuls les articles dont la similarité dépasse un **seuil de pertinence** sont retenus. Si aucun article ne l'atteint, l'assistant répond qu'il ne dispose pas de texte sur ce sujet.

## Étape 6 — Rédaction de la réponse

Les articles retenus sont transmis au modèle de langage avec des consignes strictes :

- répondre **uniquement** à partir des articles fournis ;
- **citer** le numéro d'article et le texte de référence lorsque c'est possible ;
- rester **court et clair**, adapté à une lecture sur téléphone ;
- dire explicitement que l'information n'est pas disponible plutôt que de l'inventer.

Lorsqu'une question est trop large, l'assistant peut proposer plusieurs pistes et inviter le citoyen à préciser sa demande.

## Étape 7 — Maîtrise des coûts

Un **budget quotidien** d'appels à l'IA générative est fixé. S'il est atteint, l'assistant continue de répondre en renvoyant directement les articles de loi trouvés, sans rédaction par l'IA. Le service n'est jamais interrompu.

## Étape 8 — Mesure

Chaque échange produit un événement anonymisé : type de message, langue, source de la réponse (cache, IA, aucune), durée de traitement. Ces événements sont agrégés chaque jour et alimentent le tableau de bord.

## Résumé

```mermaid
flowchart TD
    Q[Question du citoyen] --> L[Détection de la langue]
    L --> F{Message simple ?}
    F -->|oui| RP[Réponse prédéfinie]
    F -->|non| C{Déjà en cache ?}
    C -->|oui| RC[Réponse du cache]
    C -->|non| RF[Reformulation]
    RF --> E[Vectorisation]
    E --> S[Recherche sémantique<br/>même langue → autre langue → mots-clés]
    S --> T{Article pertinent ?}
    T -->|non| NA[« Ce sujet ne figure pas<br/>dans les textes disponibles »]
    T -->|oui| B{Budget IA disponible ?}
    B -->|oui| G[Rédaction par l'IA<br/>fondée sur les articles]
    B -->|non| AR[Renvoi direct des articles]
    G --> CA[Mise en cache]
```
