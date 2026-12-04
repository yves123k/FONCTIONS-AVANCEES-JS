# Réponses écrites — Séance 3

## Atelier 1 — Étape 2 : Prévoir, puis vérifier (`seance-3/ordre.js`)

| N°  | Ma prévision                  | Résultat réel                 | Explication |
| :-: | :---------------------------- | :---------------------------- | :---------- |
|  1  | A, D, C, B                    | A, D, C, B                    | Le code normal (`A`, `D`) passe d'abord, puis la promesse (`C`), puis le `setTimeout` (`B`). |
|  2  | 1, 3, 2                       | 1, 3, 2                       | `1` et `3` s'exécutent tout de suite ; `setTimeout(..., 0)` attend que la pile soit vide pour afficher `2`. |
|  3  | début, fin, then 1, then 2    | début, fin, then 1, then 2    | `début` et `fin` s'affichent d'abord, puis les `.then()` enchaînés s'exécutent dans l'ordre (`then 1` puis `then 2`). |
|  4  | avant, f1, après, f2          | avant, f1, après, f2          | Le code avant `await` (`f1`) s'exécute tout de suite, puis `await` met la fonction en pause, `après` s'affiche, et `f2` reprend ensuite. |
|  5  | X, Y, Z                       | X, Y, Z                       | Sans `await`, une fonction `async` s'exécute directement du début à la fin comme une fonction normale. |
|  6  | go, fini, await, timeout 0, timeout 100 | go, fini, await, timeout 0, timeout 100 | Le code synchrone (`go`, `fini`) passe d'abord, puis la suite de l'`await` (`await`), puis les timers par délai croissant (`timeout 0`, puis `timeout 100`). |

---

## Atelier 1 — Étape 3 : Bloquer la boucle (`seance-3/bloquant.js`)

1. **Au bout de combien de temps le message s'affiche-t-il ? Pourquoi pas 500 ms ?**  
   Il s'affiche au bout de **3000 ms** (3 secondes), juste après la fin du calcul. Même si le timer était prêt à 500 ms, JavaScript ne peut pas l'exécuter tant que la boucle `while` occupe le fil principal.

2. **Que se passerait-il dans une page web pendant ces 3 secondes ?**  
   Toute la page serait **complètement figée** : impossible de cliquer sur un bouton, de faire défiler la page ou d'écrire dans un champ tant que le calcul n'est pas terminé.

---

## Atelier 2 — La cuisine de Chez John Doe (`seance-3/promesses.js`)

- **Étape 1 (question 2 — `"Foutou sauce graine"`) :**  
  La promesse échoue tout de suite : le `catch` affiche `Erreur : Foutou sauce graine : plus d'ingrédients`, puis le `finally` affiche `Ticket fermé`.

- **Étape 2 (question 4 — durée de `servirMenu()`) :**  
  Elle dure environ **1800 ms** (500 + 1000 + 300 ms) car les trois `await` sont placés les uns après les autres : chaque plat attend que le précédent soit terminé avant de commencer.

- **Étape 3 (question 6 — `verifierCommande` avec une commande vide) :**  
  Comme la fonction est `async`, faire `throw new Error("Commande vide")` ne plante pas directement à l'appel : la fonction renvoie une **promesse rompue** (rejetée) contenant cette erreur.

---

## Atelier 3 — Appeler le serveur (`seance-3/api.js`)

### Étape 2 — Erreurs sur les 4 adresses

| Adresse | Type d'erreur | Message affiché |
| :--- | :--- | :--- |
| `/api/plats/ZZZ` | `ErreurHttp` | `HTTP 404 — Plat ZZZ introuvable` |
| `/api/erreur` | `ErreurHttp` | `HTTP 500 — Erreur interne du serveur` |
| `/api/pas-du-json` | `SyntaxError` | `Unexpected token '<', "<html><bod"... is not valid JSON` |
| `http://localhost:3999/api/plats` | `TypeError` | `fetch failed` |

### Étape 4 — Commande invalide (plat `P04`)

- **Statut renvoyé :** `400`
- **Liste des problèmes (`details`) :** `lignes[0] : Foutou sauce graine n'est pas disponible`
