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
> type : le type de retour qui peut etre : void (retourne rien) , int , float , double etc...

> argument : les paramètres qu'on peux passer à une fonction pour permettre l'utilisation de la fonction.

> element:type : Si la fonction est de type int alors le résultat de retour est de type int, et c'est une règle général pour tout type de fonction


__Les types de fonctions__ : 
***

On a 4 types de fonctions en C, chaque fonction à ses particularités et le résultat de retour qui lui correspond, il faut faire attention avec `input` et ce que la fonction va retourner comme résultat 

⚠️ Nota bene : 

Pour ne pas confondre le type avec l'élément de retour, l'élément de retour peut être un tableau des entiers, un entier ou un double comme il peut etre un tableau des chaines de caractères, ce qui veut dire que l'élément et le type c'est tout à fait diffèrent  

[Visitez ce lien pour plus d'informations sur les types de fonctions](https://miro.com/welcomeonboard/8HheW5IypJHmaOZEtmIctso3G9cG24IZokGXcqImyhJQRF7GmLGaiUQcpEpq050A)

**__Exemples__** : 
***

🏷️ Premier Type :
```CSS
input -> f(x) -> output
int somme(int a,int b)
{
    return a+b;
}
```
🏷️ Deuxième Type :

```CSS
input -> f(x) -> void
void getAge(int age)
{
    printf("Votre age est %d\n",age);
}
```

🏷️ Troisième Type :

```CSS
noinput -> f(x) -> return output
int setAge()
{
    int age = 0;
    printf("Tapez votre age");
    scanf("%d",&age);
    return age;
}
```
🏷️ Quatrième Type :

```CSS
noinput -> f(x) -> no output (return void)
void getSexe()
{
    char sex;
    printf("entrez votre sex");
    scanf("%c",&age);
    if(sex == "M")
    {
       printf("Vous êtes du sexe Masculin\n");
    }

    else if(sex == "F")
    {
         printf("Vous êtes du sexe Féminin\n");
    }

    else
    {
         printf("C'sest hors de moi 😮  \n");
    }
}
```


