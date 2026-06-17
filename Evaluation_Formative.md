# Module 231 - Évaluation formative
## Analyse et choix d'une solution de stockage
**Rédaction :** Chavagnat Adrien </br>
**Date :** 17.06.2026
---
## Table des matières

---
## Compétence évaluée
L'élève est capable :

d'analyser une architecture de stockage ;

d'évaluer sa résistance à une panne ;

d'identifier ses avantages et ses limites ;

de recommander une solution adaptée à une situation professionnelle.
---

## Mise en situation
Tu travailles comme apprenti·e informaticien·ne chez Tech4You SA.

L'entreprise possède un serveur de fichiers contenant tous les documents des collaborateurs.

La direction souhaite investir dans une nouvelle solution de stockage afin :

d'éviter les interruptions de service ;

de limiter les pertes de données ;

d'améliorer les performances du serveur.

Trois solutions sont étudiées.

Ton rôle est d'analyser chacune d'elles et de conseiller la direction.
---
## 1. Comprendre les architectures
Travail demandé
Pour chaque architecture :

1. Décris comment les données sont stockées.
Exemple :

Les données sont stockées sur un seul disque.

ou

Les données sont copiées sur deux disques.

2. Combien de disques sont utilisés ?
3. Existe-t-il plusieurs copies des données ?
Complète le tableau.

| Question|	A | B | C |
|------|------|------|------|
| Nombre de disques | 1 |2| 2 |	 	 	 
| Copies des données | 0 | 1 | 0 |	 	 	 
| Description du stockage | les données sont stockées sur un seul disque. 1 seul disque est utilisé et il n'existe pas de copie des données| les données sont stockées sur 2 disques. 1 seul disque est utilisé et il existe 1 copie de chaque donnée sur le second disque. | les données sont stockées sur 2 disques. 2 disques sont utilisés et il n'existe pas de copie des données |	 	 	 

### Architecture A
```text
┌───────────────┐
│    Disque 1   │
├───────────────┤
│   Bloc A      │
│   Bloc B      │
│   Bloc C      │
│   Bloc D      │
└───────────────┘
``` 


### Architecture B
```
┌───────────────┐  ┌───────────────┐
│    Disque 1   │  │    Disque 2   │
├───────────────┤  ├───────────────┤
│   Bloc A      │  │   Bloc A      │
│   Bloc B      │  │   Bloc B      │
│   Bloc C      │  │   Bloc C      │
│   Bloc D      │  │   Bloc D      │
└───────────────┘  └───────────────┘
```

### Architecture C
```
┌───────────────┐  ┌───────────────┐
│    Disque 1   │  │    Disque 2   │
├───────────────┤  ├───────────────┤
│   Bloc A      │  │   Bloc B      │
│   Bloc C      │  │   Bloc D      │
│   Bloc E      │  │   Bloc F      │
└───────────────┘  └───────────────┘
```

## 2. Analyse de panne
Un disque tombe en panne.

Pour chaque architecture :

Indique ce qui se passe ;

- Précise quelles données restent disponibles ;

- Précise quelles données sont perdues ;

- Indique si les collaborateurs peuvent continuer à travailler.

Complète le tableau :

| Questions | A | B | C |
|------|------|------|------|
| Les données sont-elles encore disponibles ? | NON | OUI | EN PARTIE|
| Certaines données sont-elles perdues ? | TOUTES | AUCUNE | EN PARTIE|
| Peut-on continuer à travailler ? | NON | OUI | NON |
| Pourquoi ? | Les données ne sont contenues que sur 1 disque. Il n'y a aucune tolérance aux pannes. | Les données sont contenues dans les 2 disques en miroir. Si un disque tombe, l'autre prend le relais. Il y a une tolérance de panne de 1 disque. | Les données sont contenues dans les 2 disques séparément. Si un disque tombe, la moitié des données sont perdues. Il n'y a aucune tolérance de panne. |

<!-- | Questions | A | B | C |
|------|------|------|------|
| | | | |
| | | | |
| | | | | -->

## 3. Rapidité et capacité de stockage

La direction souhaite également améliorer les performances du serveur.

Pour chaque architecture :

Rapidité
Par rapport à un seul disque :

**Architecture A**
- [ ]  Plus rapide

- [x] Même vitesse

- [ ] Plus lent

**Architecture B**
- [ ]  Plus rapide

- [ ] Même vitesse

- [x] Plus lent

**Architecture C**
- [x]  Plus rapide

- [ ] Même vitesse

- [ ] Plus lent

Capacité utilisable
Réponds avec tes mots :

utilise-t-on tout l'espace disponible ?

perd-on une partie de l'espace pour protéger les données ?

Complète le tableau:
| Questions | A | B | C |
|------|------|------|------|
| Rapidité | = | v | ^ |
| Utilisation de l'espace disque | 100 % | 50% |  100% |
| Explication | La rapidité sur un disque est égale à la rapidité sur un disque. la capacité utile de 1 disque est égale à l'utilisation de 1 disque. | La rapidité est inférieur à un disque car les données doivent être inscrite sur 2 disques. la capacité utile est de 50% du nombre de disque | La rapidité est supérieur à 1 disque car les données sont divisées sur 2 disques en parallèle. la capacité utile de 2 disques est de 100% au nombre de disques. |

## 4. Etude de cas

Tech4You SA possède un serveur contenant :

- les dossiers clients ;

- les documents comptables ;

- les projets en cours.

L'entreprise ne peut pas se permettre d'arrêter son activité lorsqu'un disque tombe en panne.

La vitesse est importante, mais la protection des données est encore plus importante.

Travail demandé
Parmi les trois architectures :

☐ A

☐ B

☐ C

Laquelle recommandes-tu ?

- Explique :

- Pourquoi ?

- Quels avantages apporte-t-elle ?

- Quels inconvénients faut-il accepter ?

Réponse attendue : Environ 10 lignes.

> Dans le cadre des Activées de l'entreprise, je recommande l'architecture B. En effet, l'architecture A et C ne conviennent pas car il n'y a aucune tolérance de pannes. Au moindre incident, l'entreprise se voit obligée d'arrêter ses activités. De tous les critères, la rapidité d'exécution est le seul à pouvoir être sacrifié. La sécurité des données n'est pas remise en cause car elle ne dépend pas de la solution de stockage mais des sauvegardes de l'enteprise.

## 5. 4ème solution

### Architecture D
Observe cette nouvelle architecture.

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Disque 1  │  │   Disque 2  │  │   Disque 3  │
├─────────────┤  ├─────────────┤  ├─────────────┤
│   Bloc A    │  │   Bloc B    │  │  [P1] parité│
│   Bloc C    │  │  [P2] parité│  │   Bloc D    │
│  [P3] parité│  │   Bloc E    │  │   Bloc F    │
└─────────────┘  └─────────────┘  └─────────────┘
```
**Information importante**
Les blocs P1, P2 et P3 ne sont pas des fichiers classiques.

Ils servent à reconstruire les données manquantes si un disque tombe en panne.

### Analyse

Que se passe-t-il si un disque tombe en panne ?

Que se passe-t-il si deux disques tombent en panne ?

Quels sont les avantages ?

Quels sont les inconvénients ?

Cette solution te semble-t-elle réaliste pour une entreprise ? Pourquoi 

> Lorsqu'un disque tombe en panne la parité XOR complète les données manquantes par A + B lors du changement de disque. Les données sont alors à nouveau complètes l'utilisation. Malheureusement, cette architecture ne supporte la perte que d'un seul disque, pas 2.

> Les avantages sont une vitesse de lecture égale à l'architecture B (miroir) avec plus d'espace disque ((n-1)/n). Dans ce cas, il est de 2/3.

> L'inconvénient majeur reste la performance en écriture. En effet, il faut écrire la donnée, son double et calculer la parité.

## 6. Recommandation professionnelle

Le directeur te demande :
```
« Nous avons quatre solutions possibles.

Si tu étais responsable informatique, laquelle choisirais-tu ? »
```
Rédige une note professionnelle. Dans ta réponse :

- Indique ton choix ;

- Explique pourquoi ;

Parle de :

- La rapidité ;

- La protection des données ;

- La continuité de service ;

- Le coût en espace disque.
```
Dans le cas de l'entreprise Tech4You, Je choisirais l'option D. En effet, celle-ci a les avantages de l'architecture B:
    - même vitesse en lecture.
    - redondance des données.
    - Continuité de service.
Le côut en espace disque est plus interéssant. En effet, il nécessite plus de disque à la base mais le ratio permet de stocker plus de données.
Malheureusement, la vitesse d'écriture est encore plus basse que l'achitecture B à cause de la quantité de données à répliquer. 
```