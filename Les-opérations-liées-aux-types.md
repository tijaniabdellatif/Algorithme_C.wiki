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
