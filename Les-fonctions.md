### Avant propos : 
Une fonction est un bout de code obsolète qui a un objectif précis à faire, peut être qu'une fonction sera appelé plusieurs fois dans le même programme,
c'est comme une machine qu'on lui fourni les éléments nécessaire pour nous faire sortir un produit selon notre besoin exprimé en premier lieu.
Supposons qu'on a une fonction qui affiche bonjour

```CSS

function greet(char nom[])
{
    printf("bonjour Monsieur %s",nom);
}

```
A la rencontre de chaque personne qu'on connait, on va utiliser la fonction `greet`, il suffit juste de spécifier le nom de la personne.

```CSS
A l'appel de la fonction on obtient : 
greet(mohamed) => bonjour monsieur Mohamed
greet(karim)  => bonjour Monsieur Karim
```
On constate qu'une fonction en programmation est un bout de code permettant de : 
```CSS
[1] supprimer la redondance 
[2] Optimiser le code selon le besoins (si j'en ai Mille personne, j'en créée une fonction qui me traite mille personne)
[3] Appeler la fonction n'importe quand et n'importe ou dans notre programme
[4] Simplification du code
```

__Déclaration d'une fonction__ : 
***
```CSS
<type> nom_fonction(argument)
{
   instruction;

   return <element:type>;
}
```
🏷️ **Exemple** 
```CSS
int somme(int a,int b)
{

    int result = a+b;
    return result;
}

```

