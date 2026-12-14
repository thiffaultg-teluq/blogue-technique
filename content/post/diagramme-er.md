+++
date = '2026-12-11T20:45:00-05:00'
draft = false
title = 'Les diagrammes ER : mon coup de cœur'
tags = [
    "diagramme-er",
    "mermaid",
    "github",
    "base-de-donnees",
    "documentation",
    "jalon-2"
]
summary = "Dans cette publication, je présente ma découverte des diagrammes ER avec Mermaid."
thumbnail = "images/diagramme-er.png"
+++

## Comment ai-je découvert les diagrammes ER?

Je voulais faire un document pour un projet sur Github. Je voulais expliquer comment les tables sont connectées entre elles, et le faire directement sur Github. Je pourrais faire une image avec Visio et l'exporter. Mais cette image ne serait plus bonne quand je ferais la prochaine migration. Je pourrais faire une liste de clés étrangères dans le README. Mais ce n'est pas facile à lire.

Alors j'ai demandé à Claude, l'assistant IA d'Anthropic. Il m'a proposé d'utiliser un **diagramme ER fait avec Mermaid**. Avec Mermaid, pas besoin de dessiner les tables et les connexions. Ont peut écrire simplement quelques lignes de texte dans un fichier Markdown. Et Github affichera le diagramme lui-même.

Pas besoin de mettre des boîtes manuellement, pas besoin d'exporter d'image : le diagramme est dans le projet, directemment à côté du code. Il est enregistré avec Git. Si une table change, on change juste une ligne de texte.

De mon côté, mes tables étaient déjà créées, mais j'ai essayé et j'ai beaucoup aimé l'expérience!

_Source : [GitHub Docs](https://docs.github.com/fr/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)_

---

## C'est quoi, un diagramme ER?

Un diagramme entité-relation (ER) permet de décrire graphiquement sous la forme de diagramme et ce au niveau macro des modèles de données. Le concept a été présenté par **Peter Chen** dans les annnées 1970. Ils sont utiles principalement dans les phases avant la création des systèmes informatiques : expliquer les besoins sur le plan des bases de données ou expliquer le modèles de données.
_Source : [Modèle entité-association](https://fr.wikipedia.org/wiki/Mod%C3%A8le_entit%C3%A9-association)_

### Les bénéfices

- Une visualisation de la structure de la base de données;
- l'utilisation d'un language commun entre les différents acteurs facilite la communication et la collaboration;
- aide à structuer les bases de données en identifiant : les entités, les attributs et les relations;
- offre une documentation du schéma de la base de données.
  _Source : [Documenting Databases Using ER Diagrams](https://www.datensen.com/blog/data-modeling/documenting-databases-using-er-diagrams/)_

Le principal bénéfice convoité initialement avec ce projet était la documentation, pour expliquer les relations entre chaque table.

---

## À quoi ça ressemble?

Voici le diagramme ER de mon projet de ventes de garage, généré avec Mermaid.
Ce diagramme ER du projet de ventes de garage démontre les relations des régions avec les autres tables :

#### Code :

Lecture d'un lien : A ||--o{ B signifie qu'un A est lié à zéro ou plusieurs B, et que chaque B est lié à exactement un A. Symboles : || exactement un, |o zéro ou un, o{ zéro ou plusieurs, |{ un ou plusieurs. Un trait plein (--) indique une relation identifiante (la clé étrangère fait partie de la clé primaire); un pointillé (..), une relation non identifiante.

L'étiquette de chaque lien décrit la relation. Les clés étrangères, qui suivent toutes la convention Id (ex. ItemId, BuyerUserId, AssignedByUserId), figurent dans la colonne « Référence » des tableaux.

```mermaid
erDiagram
    Region ||--o{ RegionPostalCodePrefix : "couvre"
    Region ||..o{ GarageSale : "accueille"
    GarageSaleStatus ||..o{ GarageSale : "qualifie"
    User ||..o{ Participation : "s'inscrit"
    GarageSale ||..o{ Participation : "reçoit"
    ParticipationStatus ||..o{ Participation : "qualifie"
```

#### Résultat :

![](images/diagramme-er.png)

---

## Pour conclure

Les diagrammes ER, ne sont pas nouveaux, mais pour moi, ils sont une vraie découverte.

Ces diagrammes ont et vont définitivement changer mes façons de travailler pour documenter mes projets!
