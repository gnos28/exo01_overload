## 🏋️ Travaux Pratiques (TP) : Maîtriser l'Overload
### Objectif : Créer une fonction flexible capable de gérer différents types d'entrées.

### Instructions :
Créez un fichier overload.ts.

## Exercice : Le CSS Margin Builder
Vous devez créer une fonction `getMargin` qui imite le fonctionnement du CSS `margin`.

Signature 1 : Si on lui passe 1 chiffre (ex: `10`), elle retourne un string `"10px"` (Marge partout).

Signature 2 : Si on lui passe 2 chiffres (ex: `10`, `20`), elle retourne `"10px 20px"` (Vertical, Horizontal).

Signature 3 : Si on lui passe 4 chiffres, elle retourne `"10px 20px 5px 15px"` (Haut, Droite, Bas, Gauche).

Implémentation : Écrivez la fonction qui gère ces cas. (Astuce : utilisez des paramètres optionnels `?` dans l'implémentation).

Code de départ (à compléter) :

```typescript

// Écrivez les 3 signatures ici :
// function getMargin(...) ...
// function getMargin(...) ...
// function getMargin(...) ...

// Écrivez l'implémentation ici :
function getMargin(all: number, horiz?: number, bot?: number, left?: number): string {
    // Votre logique ici...
    // Si 'horiz' est undefined -> on est dans le cas 1
    // Si 'bot' est undefined -> on est dans le cas 2
    // etc.
    return ""; // Placeholder
}

// Testez :
console.log(getMargin(10));             // Doit afficher "10px"
console.log(getMargin(10, 20));         // Doit afficher "10px 20px"
console.log(getMargin(10, 20, 5, 15));  // Doit afficher "10px 20px 5px 15px"
// console.log(getMargin(10, 20, 5));   // Doit faire une ERREUR (pas de signature à 3 args
```