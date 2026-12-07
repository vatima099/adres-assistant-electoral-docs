# Assistant électoral et juridique sur WhatsApp — Mauritanie

**Porté par ADRES** · Documentation et méthodologie ouvertes · Licence [CC BY 4.0](LICENSE)

## Le problème

En Mauritanie, les textes qui encadrent les élections et la vie des collectivités territoriales (code électoral, lois, décrets, arrêtés, circulaires) sont nombreux, dispersés et souvent difficiles d'accès pour les citoyens. Ils sont rédigés dans une langue juridique technique, parfois disponibles dans une seule langue, et rarement consultables depuis un téléphone.

Résultat : beaucoup de citoyens, de candidats et d'acteurs locaux ne trouvent pas de réponse fiable à des questions simples, comme « Qui peut se présenter aux élections municipales ? » ou « Combien de conseillers compte ma commune ? ».

## La solution

Un **assistant conversationnel sur WhatsApp**, l'application de messagerie la plus utilisée dans le pays. Le citoyen pose sa question **en arabe ou en français**, comme il l'écrirait à un ami. L'assistant :

1. comprend la question et sa langue ;
2. recherche les articles de loi pertinents dans un corpus juridique structuré ;
3. rédige une réponse courte et claire, **fondée uniquement sur ces textes** ;
4. répond honnêtement « ce sujet ne figure pas dans les textes dont je dispose » lorsqu'il ne trouve pas de base juridique, plutôt que d'inventer une réponse.

Un **tableau de bord d'administration** permet à l'équipe de suivre l'utilisation, la qualité des réponses, les coûts et l'état du service.

## Résultats en 2026

| Indicateur (mai → début décembre 2026) | Valeur |
|---|---|
| Citoyens ayant utilisé l'assistant | **474** |
| Messages traités | **1 887** |
| Questions juridiques posées | **1 458** |
| Questions en arabe | **92 %** |
| Questions restées sans base juridique | **moins de 1 %** |
| Temps de réponse médian | **moins d'une seconde** |

Le détail se trouve dans [docs/06-resultats.md](docs/06-resultats.md).

## Contenu de cette documentation

| Document | Contenu |
|---|---|
| [01 — Architecture](docs/01-architecture.md) | Les composants du système et leur rôle |
| [02 — Méthodologie](docs/02-methodologie.md) | Le traitement d'une question, étape par étape |
| [03 — Corpus juridique](docs/03-corpus-juridique.md) | Les textes couverts et la façon dont ils ont été structurés |
| [04 — Guide de réplication](docs/04-guide-replication.md) | Construire un outil équivalent dans un autre contexte |
| [05 — Éthique et sécurité](docs/05-ethique-securite.md) | Données personnelles, fiabilité, protection contre les abus |
| [06 — Résultats](docs/06-resultats.md) | Statistiques d'utilisation en 2026 |

## Statut du code

Le code source du service est la propriété d'ADRES et n'est pas publié. Ce choix vise à protéger un service électoral en production et à garantir sa pérennité au-delà du financement initial. Cette documentation décrit la démarche de manière suffisamment complète pour qu'une autre organisation puisse construire un outil comparable.

L'équipe d'évaluation et les partenaires identifiés peuvent demander un accès au code auprès d'ADRES.

## Licence

Cette documentation est publiée sous licence **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Vous pouvez la reproduire, l'adapter et la réutiliser librement, y compris à des fins commerciales, à condition de citer **ADRES** comme source.

Les textes juridiques mentionnés sont des textes officiels de la République Islamique de Mauritanie.

## Remerciements

Ce projet a été soutenu par le programme **Election Civic Tech Fund** d'AfricTivistes.
