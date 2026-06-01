# 👋 Lab 1 – HelloToast : Manipuler les composants et les événements

## 📋 Présentation du Projet
Ce premier laboratoire a pour objectif de vous familiariser avec la création d'une application Android simple, la gestion des composants graphiques (UI) et l'interaction avec les événements utilisateurs (clics sur des boutons).

L'application **HelloToast** permet d'afficher un message bref ("Toast") et d'incrémenter un compteur affiché à l'écran.

---

## 🎯 Objectifs Pédagogiques
- Comprendre la structure de base d'un projet Android Studio.
- Manipuler des composants d'interface en XML (`LinearLayout`, `TextView`, `Button`).
- Relier l'interface graphique (XML) à la logique métier (Java).
- Gérer les événements de clics (`setOnClickListener`).
- Afficher des messages temporaires via la classe `Toast`.

---

## 🛠️ Implémentation

### 1. L'Interface (activity_main.xml)
L'interface utilise un `LinearLayout` vertical qui empile les composants au centre de l'écran :
- Un **`TextView`** (`@id/text_count`) affichant initialement `0` (le compteur).
- Un **`Button`** (`@id/button_toast`) pour déclencher l'affichage du message.
- Un **`Button`** (`@id/button_count`) pour incrémenter le compteur.

### 2. La Logique Métier (MainActivity.java)
- La méthode **`onCreate()`** initialise l'activité et lie le layout XML avec `setContentView()`.
- Les composants visuels sont récupérés grâce à la méthode **`findViewById()`**.
- Deux **`OnClickListener`** (écouteurs d'événements) sont attachés aux boutons :
  - Le clic sur le bouton "Toast" exécute `Toast.makeText(...).show()`.
  - Le clic sur le bouton "Incrémenter" met à jour la variable `count` et l'affiche dans le `TextView` à l'aide de `setText()`.

---

## 🚀 Résultat et Utilisation
1. Compilez et exécutez l'application sur un émulateur ou un appareil physique.
2. Cliquez sur le bouton **"Incrémenter le compteur"** : le chiffre au-dessus change.
3. Cliquez sur le bouton **"Afficher un message"** : un petit message "Bonjour !" s'affiche en bas de l'écran pendant quelques secondes.