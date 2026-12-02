# Atelier : le juste prix

👤 En solo, entraide autorisée

## Objectif

Programme le jeu du juste prix : l'ordinateur choisit un prix secret entre 1 et 100, et le joueur fait des propositions jusqu'à le trouver. À chaque essai, le jeu répond « C'est plus ! » ou « C'est moins ! ». À la fin, il affiche :

`Bravo Billy, tu as trouvé 42 !`

Tu vas y arriver en 8 étapes, qui reprennent les variables, les conditions, les opérateurs de comparaison et la boucle `while`.

Exécute ton code **après chaque étape** et vérifie que tu obtiens le résultat attendu ✅ avant de passer à la suivante.

⚠️ Cet atelier utilise `prompt` et `alert`, qui n'existent que dans le navigateur. Il ne s'exécute donc pas avec Node : tu obtiendrais l'erreur `prompt is not defined`.

---

## Découvrir prompt et alert

Jusqu'ici, tes programmes affichaient leurs résultats dans la console, pour le développeur. Pour jouer, il faut **dialoguer avec le joueur** : lui poser des questions et lui répondre. Le navigateur fournit deux fonctions pour ça.

### alert : afficher un message au joueur

`alert` ouvre une petite fenêtre (une boîte de dialogue) qui affiche un message, avec un bouton **OK**.

```javascript
alert("Bienvenue dans le jeu !");
```

Tant que le joueur n'a pas cliqué sur **OK**, le programme est en pause : la ligne suivante n'est pas exécutée.

### prompt : poser une question au joueur

`prompt` ouvre une boîte de dialogue avec :

- le texte de ta question ;
- un champ dans lequel le joueur peut taper sa réponse ;
- un bouton **OK** et un bouton **Annuler**.

Comme `alert`, `prompt` met le programme en pause jusqu'à ce que le joueur réponde.

La grande différence : `prompt` **renvoie** la réponse du joueur. Exactement comme une fonction avec `return`, l'appel `prompt(...)` est remplacé par ce que le joueur a tapé. Pour réutiliser cette réponse, il faut donc la stocker dans une variable :

```javascript
const firstName = prompt("Comment t'appelles-tu ?");
// le joueur tape Billy puis clique sur OK
// → tout se passe comme si on avait écrit : const firstName = "Billy";

alert(`Bonjour ${firstName} !`);
// affiche « Bonjour Billy ! »
```

Ce que `prompt` renvoie selon ce que fait le joueur :

| Le joueur… | `prompt` renvoie |
| --- | --- |
| tape `Billy` puis clique sur OK | `"Billy"` |
| tape `42` puis clique sur OK | `"42"` (du texte, pas un nombre !) |
| ne tape rien et clique sur OK | `""` (une chaîne vide) |
| clique sur Annuler | `null` |

### Convertir la réponse en nombre

`prompt` renvoie **toujours du texte**, même quand le joueur tape des chiffres. Pour faire des calculs ou des comparaisons avec des nombres, convertis la réponse avec `Number()` :

```javascript
const answer = prompt("Quel âge as-tu ?");   // le joueur tape 25
console.log(typeof answer);                  // "string"  → c'est du texte

const age = Number(answer);
console.log(typeof age);                     // "number"  → c'est un nombre
console.log(age + 1);                        // 26
```

Sans `Number()`, `answer + 1` donnerait `"251"` : rappelle-toi, `+` assemble les textes au lieu de les additionner.

On peut aussi tout écrire sur une seule ligne :

```javascript
const age = Number(prompt("Quel âge as-tu ?"));
```

### Essaie dans la console

Avant de commencer, ouvre la console de ton navigateur (`F12`) et tape ces lignes une par une, en appuyant sur `Entrée` après chacune :

```javascript
alert("Coucou !")
prompt("Ta couleur préférée ?")
typeof prompt("Tape un nombre")
```

Observe ce que la console affiche après chaque `prompt`. Recommence en cliquant sur **Annuler** : que renvoie `prompt` ?

---

## Partie A : préparer le projet

### Étape 1 : crée les fichiers

1. Crée un dossier `atelier-juste-prix` et ouvre-le dans VSCode.
2. Crée un fichier `script.js` qui contient :

   ```javascript
   console.log("Juste prix prêt !");
   ```

3. Crée un fichier `index.html` avec la structure HTML de base et un titre `<h1>Le juste prix</h1>`. Juste avant `</body>`, ajoute :

   ```html
   <script src="script.js"></script>
   ```

4. Ouvre `index.html` dans ton navigateur, puis la console avec `F12`.

✅ La page affiche le titre « Le juste prix », et la console affiche `Juste prix prêt !`.

Pour relancer ton code après chaque modification, recharge la page avec `F5`.

---

## Partie B : préparer la partie

### Les variables du jeu

Avant de coder, voici les 3 variables dont ton jeu aura besoin. Chacune a un nom en anglais, comme le reste du code :

| Variable | Traduction | Ce qu'elle contient | Exemple |
| --- | --- | --- | --- |
| `playerName` | nom du joueur | le prénom tapé par le joueur au début | `"Billy"` |
| `rightPrice` | bon prix | le prix secret, choisi au hasard par l'ordinateur | `42` |
| `proposedPrice` | prix proposé | le dernier prix tapé par le joueur ; il change à chaque essai | `30`, puis `50`, puis `42` |

Le jeu consiste à comparer `proposedPrice` à `rightPrice`, encore et encore, jusqu'à ce qu'ils soient égaux.


### Étape 2 : accueille le joueur

1. Demande son prénom au joueur avec `prompt("Ton prénom ?")`. Stocke la réponse renvoyée par `prompt` dans une constante `playerName` : `const playerName = prompt("Ton prénom ?");`.
2. Affiche avec `alert` : `"Bienvenue Billy ! Trouve le prix entre 1 et 100."` (avec le prénom tapé par le joueur).

✅ Une boîte de dialogue demande ton prénom, puis une autre affiche le message de bienvenue avec ton prénom.

### Étape 3 : choisis le prix secret

1. Copie cette ligne, qui choisit un nombre entier au hasard entre 1 et 100 :

   ```javascript
   const rightPrice = Math.ceil(Math.random() * 100);
   ```

2. Affiche `rightPrice` dans la console avec `console.log`. Cette ligne te servira à tester ton jeu : tu connaîtras le prix à l'avance.
3. Recharge la page plusieurs fois.

✅ Un nombre différent entre 1 et 100 s'affiche dans la console à chaque rechargement.

### Étape 4 : une première proposition

1. Demande un prix au joueur avec `prompt("Ton prix ? (entre 1 et 100)")`.
2. Convertis la réponse en nombre avec `Number()` et stocke le résultat dans une variable `proposedPrice`, déclarée avec `let`.
3. Affiche dans la console la valeur de `proposedPrice`, puis son type avec `typeof`.

✅ La console affiche le nombre que tu as tapé, puis `number`.

Essaie de retirer `Number()` : quel type s'affiche ? Remets-le ensuite.

---

## Partie C : comparer

### Étape 5 : donne un indice

Avec `if`, `else if` et `else`, compare `proposedPrice` à `rightPrice` :

- si `proposedPrice` est plus petit que `rightPrice`, affiche `"C'est plus !"` avec `alert` ;
- si `proposedPrice` est plus grand que `rightPrice`, affiche `"C'est moins !"` avec `alert` ;
- sinon, affiche `"Trouvé !"` avec `alert`.

Teste les trois cas en regardant le prix secret dans la console : un nombre trop petit, un nombre trop grand, puis le bon prix.

✅ Chaque cas affiche le bon message.

---

## Partie D : jouer jusqu'à trouver

### Étape 6 : répète avec une boucle

Pour l'instant, le joueur n'a droit qu'à un seul essai. Transforme ton code pour qu'il continue tant que le prix n'est pas trouvé :

1. Initialise `proposedPrice` à `0` au moment de sa déclaration : `let proposedPrice = 0;`.
2. Écris une boucle `while` qui tourne tant que `proposedPrice` n'est pas égal à `rightPrice`.
3. Déplace **dans** la boucle la demande du prix (le `prompt` et la conversion) et la condition de l'étape 5.
4. Retire le cas `else` (« Trouvé ! ») de ta condition : on affichera le message de victoire après la boucle.

✅ Le jeu redemande un prix après chaque indice, et s'arrête quand tu tapes le bon prix.

⚠️ Si le jeu ne s'arrête jamais, vérifie que tu as bien converti la réponse avec `Number()` : `"42"` (texte) n'est pas strictement égal à `42` (nombre).

### Étape 7 : le message de victoire

Après la boucle, affiche avec `alert` un message qui utilise `playerName` et `rightPrice` :

`"Bravo Billy, tu as trouvé 42 !"`

✅ À la fin de la partie, le message de victoire affiche ton prénom et le prix.

### Étape 8 : prépare la version finale

1. Supprime le `console.log` de `rightPrice` : le joueur ne doit pas pouvoir tricher en ouvrant la console !
2. Supprime aussi les `console.log` de test de l'étape 4.
3. Joue une partie complète sans regarder le prix.

✅ La partie fonctionne du début à la fin, sans aucun message dans la console.

---

## Pour aller plus loin : compte les essais

Affiche aussi le nombre d'essais dans le message de victoire :

`"Bravo Billy, tu as trouvé 42 en 6 essais !"`

Pour ça, ajoute une quatrième variable :

| Variable | Traduction | Ce qu'elle contient | Exemple |
| --- | --- | --- | --- |
| `tryCount` | nombre d'essais | le nombre de propositions faites par le joueur ; il augmente de 1 à chaque essai | `1`, puis `2`, puis `3` |

1. Avant la boucle, déclare une variable `tryCount` qui vaut `0`.
2. Dans la boucle, juste après la demande du prix, augmente `tryCount` de 1 avec `tryCount++`.
3. Modifie le message de victoire pour qu'il utilise aussi `tryCount`.

✅ À la fin de la partie, le message affiche ton prénom, le prix et ton nombre d'essais. Vérifie en comptant toi-même tes propositions pendant une partie.

## Critères de validation

- [ ] Le code s'exécute dans le navigateur sans erreur.
- [ ] La partie continue tant que le prix n'est pas trouvé.
- [ ] Les indices « plus » et « moins » sont corrects.
- [ ] Le message final affiche le prénom et le prix.
- [ ] Le prix secret n'est plus affiché dans la console dans la version finale.
