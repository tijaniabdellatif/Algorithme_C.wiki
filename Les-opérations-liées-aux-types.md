## Avant propos :

Les opérations liées aux types se sont les opérations mathématiques standard qu'on utilise pour faire des calculs sur des valeurs.

### _Opérateurs de calculs_ :
***

* Addition `+`
* Soustraction `-`
* Multiplication `*`
* Division `/`
* Modulo `%`

### _Opérateurs de comparaison_ :
***
| Opérateurs       |Instance           | résultat de retour |
| ------------- |:-------------:| -----:|
| ==      | Opérateur d'égalité (A==B)| return `0` ou `1` |
| !=      | Opérateur de difference (A != B)      |   return `0` ou `1` |
| >,<,>=,<= | (A >=B)      |    return `0` ou `1` |

### _Opérateurs de logique_ :
***

| Opérateurs       |Instance |         
| ------------- |:-------------:| 
| `&&`      | l'opérateur `and`| 
| `OR`     | l'opérateur `or` |    

⚠️ Pour comprendre la logique derrière les portes logique `and` and `or` je vous invite à faire une documentation sur le système binaire et les tables de vérité 

 🏷️ Visitez ce lien : [la table de vérité des portes logiques](https://www.maxicours.com/se/cours/construction-de-la-table-de-verite-1/)

### _Incrémentation et décrémentation_ :
***
| Opérateurs       |Instance |         
| ------------- |:-------------:| 
| `age++`      | age = age + 1| 
| `age--`     | age = age - 1 | 


### _Exemple_ :
***

```CSS
#include<stdio.h>

int main()
{


    int val1 = 0;
    int val2 = 0;


    printf("bienvenue dans la calculatric moderne\n");
    printf("introduire les valeurs 25+45 : ");
      scanf("%d + %d",&val1,&val2);
      int result = val1+val2;
      printf("la somme de %d + %d = %d\n",val1,val2,result);
    return 0;
}
```

```CSS


#include<stdio.h>

int main()
{

 printf("le resultat est : %d \n",9 != 5);
 printf("le resultat est : %d \n",9 == 5);
 printf("le resultat est : %d \n",9 > 5);
 printf("le resultat est : %d \n",9 < 5);

 int age = 10;
 //incrementation
 printf("le resultat est : %d \n ",age++);//age++ = utilise moi avant de faire l'incrementation
 printf("le resultat est : %d \n ",++age);//incremente moi d'abord puis utilise moi

   return 0;
}

```

## Hints ❓ 

* Analysons le code suivant : 

```CSS
#include<stdio.h> //bibliotque standard input output (stdio = standard input output)

int main()
{ 
printf("Hello everybody\n");

return 0; //success compilation

}
```
💯 Sur l'entête de programme on constate l'inclusion d'une bibliothèque nommé : `#include<stdio.h>`

A vrai dire pour permettre au compilateur de reconnaitre la fonction `printf()`, il est obligatoirement nécessaire de déclarer en haut la bibliothèque `stdio.h`, en `C` il existe des milliers de bibliothèque prédéfinies qui nous permettent d'appeler des fonctions 

* `math.h` : Bibliothèque des opérations mathématique comme racine carré, cosinus, sinus  (`sqrt()`)
* `stdlib.h` :  Bibliothèque d'utilisation de plusieurs fonctions comme `sizeof()`

On peut aussi créer nos propres bibliothèque et les injecter dans l'endroit de la compilation qui est toujours le fichier `main.c` qui contient la fonction de démarrage `int main()`
