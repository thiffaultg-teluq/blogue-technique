+++
date = '2026-11-25T20:03:00-05:00'
draft = false
title = 'Jalon 2 | Architecture et données'
tags = [
    "jalon-2",
    "Module 3",
    "monolithe",
    "REST",
    "FASTAPI",
    "REACT"    
]
summary = "Dans cette publication, je présenterai les utilisateurs de l'application et quels problèmes elle corrigera"
thumbnail = "images/vision.svg"
+++

## Partie 1

Cette première partie répondra aux questions suivantes :

- quelle décision architecturale importante avez-vous prise
- quel était son contexte
- quelles alternatives avez-vous rejetées et pourquoi ?

### Monolithe

La lecture de ce volet m'a permis de choisir adéquatement la manière dont mon système sera déployé au cours de cette session : un monolithe. De ce fait, l'ensemble du code sera dans un seul et unique répertoire GitHub.

Malgré les avantages du découpage. Chaque classe, module ou répertoire à une seule responsabilité (cohésion forte) et qu'ils ne connaissant pas les détails internes des autres (couplage faible).

> - **Couplage** : mesure le degré de dépendance entre les modules.
> - **Cohésion** : mesure le degré auquel les éléments d'un même module sont reliés entre eux.

Pour la raison, qu'avec les microservices, d'autres inconvénients sont créés, soit qu'il faut avoir plusieurs infrastructures de déploiement et je ne veux pas avoir à déboguer plusieurs services.

De plus, je serai le seul à travailler sur l'application (pour le moment), donc je ne vois pas l'utilité de travailler en divisant les services sur plusieurs dépôts (YAGNI).

---

### REST

J'ai choisi REST, principalement pour sa simplicité.

De plus, avec ce projet, je peux me permette d'avoir de l'**over-fetching** et de l'**under-fetching**. Effectivement, je ne crois pas que si un appel reçoit trop de données ou qu'un autre appel soit nécessaire aient un impact considérable. Puisque comparativement à Facebook le nombre et les sources de données seront vivement moindres.

C'est pourquoi je n'irai pas avec la solution **GraphQl**.

En outre, je sais que l'optimisation et la performance sont toujours de mise en 2026 ; surtout avec des utilisateurs de moins en moins patient. Avec l'option offerte par **gRPC**, elle permet d'utiliser des fichiers Protobuf, pour compacter les résultatsm en les retournant en format binaire.

J'ai été tenté d'utilisé cette méthode, mais en utilisant un monolithe, la solution **gRPC** est privilliegée pour communiquer entre les services et où la performmance est exigée.

Bref, le choix d'utiliser **REST** a été fait en utilisant le principe **YAGNI** (You Ain't Gonna Need It), qui agît comme balancier et permet d'assurer la simplicité le pragmatisme. Il m'a permi de focuser sur les besoins réels du projet et sans le complexifier.

#### FastApi

Donc, j'irai avec l'option **FastApi**. Ici, ont peut voir des tests rapides que j'ai fait avec l'exemple donné aux pages 262 et 263.

Je l'ai adapté pour le projet en simulant avec une table GarageSale :

```python

# main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class GarageSale(BaseModel):
    name: str
    address: str
    region: str

# Base de données en mémoire (un simple dictionnaire)
garage_sales = {
    1: GarageSale(name="Sylvie Toussigny", address="123 rue des Érables, App. 4, Salaberry-de-Valleyfield, QC J6S 0A0", region="A"),
    2: GarageSale(name="Stéphanie Poitras", address="450 boulevard des Écluses, Beauharnois, QC J6N 0B0", region="A"),
}
next_id = 3

@app.get("/garage_sales")
def list_garage_sales():
    return {sale_id: garage_sale for sale_id, garage_sale in garage_sales.items()}

@app.get("/garage_sales/{garage_sale_id}")
def get_garage_sale(garage_sale_id: int):
    if garage_sale_id not in garage_sales:
        raise HTTPException(status_code=404, detail="Vente de garage introuvable")
    return garage_sales[garage_sale_id]

@app.post("/garage_sales", status_code=201)
def create_garage_sale(garage_sale: GarageSale):
    global next_id
    garage_sales[next_id] = garage_sale
    next_id += 1
    return {"id": next_id - 1, **garage_sale.model_dump()}

@app.delete("/garage_sales/{garage_sale_id}", status_code=204)
def delete_garage_sale(garage_sale_id: int):
    if garage_sale_id not in garage_sales:
        raise HTTPException(status_code=404, detail="Vente de garage introuvable")
    del garage_sales[garage_sale_id]

```

![Capture d’écran d’un GET](images/fast-api-get.png)

---

### REACT

Commen mentionné dans le premier jalon, je désirai utiliser **React** pour le projet, sans vraiment savoir pourquoi. Mais suite à la lecture du module 3, je peux confirmer mon choix :

#### 1. Approche déclarative

C'est **REACT** qui s'occupe des transitions entre chaque états. C'est a dire que nous nous occuppons de décrire la situation et que le navigateur s'occuppe du résultat.

#### 2. DOM virtuel

Au lieu de modifier le DOM morceau par morceau, avec l'approche déclarative et une fonction, quand un état est modifié, une description est retournée sur ce à quoi l'application devrait ressembler. React compare le résultat avec l'ancien et le nouvel état et apporte exclusivement les modifications au DOM, soit le DOM virtuel.

Je trouve ce concept intéressant pour la mise à jour des états et du contenu.

#### 3. Le composant

Les composants sont des éléments commun en programmation, oui.

Mais avec **REACT** plutôt que les composants soient des "objets avec de l'héritage et des méthodes, soit de la programmation orienté objet" : ils sont des fonctions pures. Donc, il est possible d'y passer des paramètres et les fonctions retournent une "description de l'état". Avec les composants de React, nous sommes davantage avec de la programmation fonctionnelle ; qui permet aux développeurs plus de facilité pour écrire, tester et pour cogiter.

Ayant dans mon passé, travaillé avec Wordpress en programation fonctionnelle. J'étais appelé à faire des composants réutilisables. Malgré, les avantages de l'OOP, avec un brin de nostalgie, j'ai le désire de rechausser mes vieux souliers et d'essayer cette méthode!

Bref, toutes ces raisons confirment mon choix initial

---

## Partie 2

Cette deuxième partie répondra aux questions suivantes :

- quelle obstacle concret avez-vous rencontré et comment l'avez-vous résolu?

### Stripe

Comme je m'étais engagé à utiliser **Stripe**, comme api pour les transactions. J'ai fait plusieurs recherches sur internet, sur comment utiliser la solution dans un projet, mais sans véritable résultat concret.

Je me suis donc tourner vers Claude. Ma première question était à propos du panier et des commandes, à savoir si les champs contenus étaient suffisant et adéquat pour le projet. J'ai posé la question, puisque je n'ai pas beaucoup d'expérience avec ce type de projet et je voulais m'assurer d'avoir tous les champs suceptibles d'être importants.

C'est avec cette question, que Claude a enchainé avec la question de Stripe et les principes à respecter :

1. Aucune donnée de carte dans votre base. Le paiement se fait sur la page hébergée par Stripe (Stripe Checkout). Vous ne gardez que les identifiants Stripe (cs*..., pi*..., re\_...). Ça vous évite les obligations PCI.
2. Montants en cents (INTEGER). Stripe compte en cents, et ça va avec votre Item.Price. Remplacez donc les DECIMAL par des entiers.
3. Le webhook décide. La page de retour après le paiement (success_url) ne prouve pas que le paiement a réussi. Le statut ne change que lorsque l'événement checkout.session.completed arrive par le webhook.
   4.Chaque événement n'est traité qu'une fois. Stripe peut envoyer le même webhook plusieurs fois. On garde la trace de chaque événement reçu pour ne pas le traiter deux fois.
4. Montants figés. Les taxes et le total sont calculés et enregistrés au moment du paiement. S'ils changent plus tard, les paiements déjà faits restent exacts

À ce jour, je comprends le rôle en général de chacune des tables ajoutées, mais je dois me pencher pour assimiler le concept de webhook en arrière et ses actions. Je dois également me renseigner sur les "check" comme contrainte que Claude m'a conseillé.

### Diagramme ER

À la deuxième question du jalon 2 où nous devions présentés le schéma de données : décrire les tables, leurs champs et leurs **relations**, dans le **dépôt**.

J'ai l'habitude de créer des shémas de données pour différents projets dans mon travail. Une étape cruciale est la modélisation du schéma. Habituellement, j'utilise soit Microsoft Visio ou LucidChart. Mais dans ce projet, je ne pouvais utiliser ni l'un ni l'autre. C'est en consultant Claude, à propos de ce problème, que j'ai pu connaître l'existance du **diagramme ER**.

Honnêtement, je suis tombé en amour avec ce diagramme. Plus besoin de se battre avec les connecteurs, les boîtes (taille, charactères, couleur) etc. Il ne répond peut-être pas exctement au même besoin, j'en conviens, mais je suis convaincu qu'il facilite la communication entre les différents partis et qu'il convient à au moins 80% des besoins. Si les développeurs ont davantage de questions (liaison des clés), ils peuvent se référer aux tables.

Bref, Claude a été présent pour résoudre les pépins que j'ai eu pendant ce jalon!

## Partie 3

Cette troisième et dernière partie répondra à la question suivante :

- qu'est-ce que votre schéma de données révèle de votre compréhension du domaine?

Je crois avoir englobé l'essentiel, sans avoir été dans l'excès. Effectivement, le schéma de données contient les utilisateurs, les marchands, les ventes de garage, les rôles/permissions, le panier et Stripe.

J'ai été tenté d'ajouter différents "ajouts". Par exemple, l'option d'ajouter des items/vendeurs en favoris, des notifications, clavardages. Mais je m'en suis tenu à la base.
