# Lab Threads & AsyncTask - Android

## Description

Ce projet Android démontre l’utilisation de la programmation asynchrone avec :

- Thread
- Handler
- AsyncTask

L’objectif est d’exécuter des traitements longs sans bloquer l’interface utilisateur (UI Thread).

---

## Objectifs du TP

- Comprendre la différence entre UI Thread et Worker Thread
- Utiliser un Thread avec Runnable
- Mettre à jour l’interface avec Handler.post(...)
- Utiliser AsyncTask pour exécuter un calcul lourd
- Garder une interface fluide pendant les traitements

---

## Fonctionnalités

L’application contient :

- Un TextView pour afficher le statut
- Une ProgressBar horizontale
- Un ImageView
- Trois boutons :
  - Charger image (Thread)
  - Calcul lourd (AsyncTask)
  - Afficher Toast

---

## Technologies utilisées

- Java
- Android Studio
- XML
- Thread
- Handler
- AsyncTask

---

## Structure du projet

```bash
app/
 ├── java/
 │    └── MainActivity.java
 │
 ├── res/
 │    └── layout/
 │         └── activity_main.xml
```

---

## Fonctionnement

### 1. Chargement d’image avec Thread

Un Thread est utilisé pour charger une image en arrière-plan sans bloquer l’interface.

Le retour vers le UI Thread est effectué avec :

```java
mainHandler.post(...)
```

---

### 2. Calcul lourd avec AsyncTask

AsyncTask exécute un calcul long dans :

```java
doInBackground()
```

La progression est mise à jour avec :

```java
publishProgress()
```

et affichée dans :

```java
onProgressUpdate()
```

---

## Résultat attendu

- L’interface reste fluide
- Le Toast s’affiche immédiatement
- La ProgressBar atteint 100%
- L’image se charge correctement

---


https://github.com/user-attachments/assets/c4eda963-4fa5-4a4f-9936-9d8c4c5606bc


