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
