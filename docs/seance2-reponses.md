# Réponses écrites — Séance 2

## Atelier 2 — Étape 1 : Observer le problème

1. **Quelle erreur s'affiche ? Sur quelle ligne ?**  
   `TypeError: Cannot add property 2, object is not extensible` (affichée comme `Erreur : Cannot add property 2, object is not extensible`), à la **ligne 19** (`panier.push(ligne);`).

2. **Pourquoi ce serait un problème dans une vraie application ?**  
   Si la fonction modifie directement le panier d'origine, d'autres parties de l'application qui utilisent ce même panier voient leurs données changer sans prévenir. Ça crée des bugs difficiles à trouver, empêche d'annuler une action (historique) et bloque la détection de changements dans l'interface (par exemple avec React).

---

## Atelier 3 — Étape 3 : Choisir la bonne structure

| Situation | Structure | Pourquoi |
| :--- | :--- | :--- |
| a) Afficher la carte dans l'ordre, triée par prix | **Tableau** | Un tableau garde un ordre précis et permet de trier facilement les éléments avec une méthode de tri. |
| b) Retrouver le prix d'un plat à partir de son id, des centaines de fois par seconde | **Map** | La recherche par clé avec `.get(id)` est quasi instantanée, même avec beaucoup de plats. |
| c) Mémoriser les numéros de commande déjà envoyés pour ne jamais en envoyer une deux fois | **Set** | Un `Set` empêche automatiquement les doublons et vérifie très vite avec `.has()` si un numéro y est déjà. |
| d) Décrire les réglages de l'application (devise, frais de livraison, téléphone) | **Objet** | On a un petit nombre fixe de propriétés connues à l'avance, faciles à lire (`reglages.devise`) et à destructurer. |
| e) Compter le nombre de ventes de chaque plat sur le mois | **Map** | C'est l'outil idéal pour associer dynamiquement chaque plat (clé) à son compteur de ventes (valeur). |
| f) La liste des étapes d'une livraison, dans l'ordre | **Tableau** | Les étapes doivent rester dans leur ordre chronologique et être parcourues du début à la fin. |

---

## Atelier 3 — Étape 4 : Mesurer la différence

7. **Résultats obtenus avec `node seance-2/mesure.js` :**
   - **Tableau + `find`** : `17803.6 ms`
   - **Map + `get`** : `67.1 ms` (construction de la Map comprise)
   - **Comparaison** : La `Map` est environ **266 fois plus rapide**.
