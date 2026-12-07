# 03 — Corpus juridique

Le texte intégral du corpus n'est pas reproduit ici. Les textes juridiques mentionnés sont des textes officiels publics de la République Islamique de Mauritanie, consultables auprès des sources officielles.

## Périmètre

Le corpus couvre le droit électoral et le cadre juridique des **collectivités territoriales** (communes et régions), c'est-à-dire les textes qui déterminent qui élit qui, comment, et avec quelles compétences.

| Indicateur | Valeur |
|---|---|
| Textes de référence recensés | **47** |
| Articles structurés et indexés | **971** |
| Articles en français | 673 |
| Articles en arabe | 298 |

## Principaux textes couverts

- **Code électoral (2022)**, version arabe intégrale (مدونة انتخابية), soit près de 300 articles ;
- **Loi n° 2007-055** du 18 septembre 2007 ;
- **Arrêté n° R484/MIDEC/DGCT** du 12 juin 2018, qui fixe le nombre de conseillers par commune ;
- **Décret n° 2018-115**, qui fixe le nombre de conseillers régionaux ;
- **Décret n° 2018-142** sur le transfert des ressources de la Communauté urbaine de Nouakchott à la Région ;
- **Circulaire n° 001/MIDEC** du 8 janvier 2019 sur le démarrage des administrations régionales ;
- extraits du **Code de l'état civil** (loi n° 2011-003) et du **Code de procédure pénale** (ordonnance n° 2007-036) ;
- ainsi que des lois, décrets, arrêtés et circulaires relatifs à la décentralisation, aux finances locales et à l'administration territoriale.

## Méthode de constitution

### 1. Collecte
Les textes ont été rassemblés à partir de publications officielles et de recueils de textes sur la décentralisation et les élections.

### 2. Nettoyage
Les documents sources (souvent des PDF numérisés) ont été convertis en texte, puis corrigés : problèmes d'encodage des caractères arabes et accentués, en-têtes et numéros de page parasites, coupures de lignes.

### 3. Structuration
Chaque texte est découpé **article par article**. Pour chaque article, on conserve :

- le texte de rattachement (type, numéro, date, titre) ;
- le numéro et, le cas échéant, le titre de l'article ;
- la section (chapitre, titre) à laquelle il appartient ;
- son contenu, **dans chaque langue disponible**.

Un même article en arabe et en français partage un **identifiant commun**. Cela permet de relier les deux versions et de passer d'une langue à l'autre.

### 4. Indexation
Chaque article est transformé en vecteur sémantique et stocké dans une base vectorielle avec son identifiant et sa langue. L'assistant peut ainsi retrouver un article par le **sens** de la question, même quand les mots employés diffèrent.

### 5. Mise à jour
De nouveaux textes peuvent être importés par lots depuis le tableau de bord. Chaque import est tracé, et seuls les articles nouveaux ou modifiés sont réindexés.

## Limites connues

- La couverture bilingue est **incomplète** : certains textes n'existent que dans une langue. L'assistant compense par une recherche croisée entre les langues.
- Le corpus reflète l'état des textes au moment de leur import. **Il doit être mis à jour après chaque réforme.**
- L'assistant fournit une **information juridique**, pas un conseil juridique. Pour une situation particulière, il faut consulter les autorités compétentes.
