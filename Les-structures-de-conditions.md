### Avant propos : 

Une structure de contrôle est une technique de la programmation en général permettant de tester une variable ou plusieurs variables selon une condition ou plus.

🏷️ __Syntaxe__ : 
```CSS

if .... else

si <condition> alors [instructions]
si<conditions> alors {instruction} sinon {instructions}

if(age > 18) 

 affiche("majeur") 

else 

affiche("mineur")

```
🏷️ __Reproduction en C__

```CSS
#include<stdio.h>

int main()
{
   int age;
  printf("Entrez votre age : \n");
  scanf("%d",&age);

/*structure de condition*/
/*
   variables du est age 
   condition = si age > 18 sinon age < 18

*/
if(age > 18)
{
   printf("vous êtes majeurs");
}

else 
{
 printf("Vous êtes mineurs");
}
   return 0;
}
```

On peut faire plusieurs combinaisons d'instruction en utilisant les portes logiques `AND` et `OR` : 
```CSS
/*

le signe && = le `AND` logique
le signe || = le `OR` logique

*/
if(<conditon> && <condition> || <condition>)
{
    instructions;
}

```

⚠️ Nota bene : 

Un petit rappel sur les portes logiques et les opérations de comparaison : 

| A        | B      | A and B |
| ------------- |:-------------:| -----:|                
|0     | 0| 0|
| 0    | 1   |   0 |
| 1| 0   |    0 |
| 1 | 1     |    1 |


| A        | B      | A or B |
| ------------- |:-------------:| -----:|
|0     | 0| 0|
| 0     | 1   |   1|
| 1| 0    |    1|
| 1 | 1     |    1 |



| A        | Not A (!A)     
| ------------- |:-------------:|
|0     | 1| 
| 1    | 0   | 
  
> le système binaire et sa compréhension est un élément clé pour comprendre la logique combinatoire des structures de contrôle.

| Symbole        | Signification     
| ------------- |:-------------:|
| ==  | est égal à | 
| >     | strictement supérieur   |  
| < | strictement inférieur    |    
| >= | supérieur ou égal     | 
| <= | inférieur ou égal     | 
| != | est différent de     |      

Enfin les structures de contrôle peuvent être interprétés comme une arbre de décision 

🏷️  [Arbre de décision simple](https://miro.com/welcomeonboard/6Gz47NncAh8vFKG0mjfDuNnfjwKOG3uPv2uF74GkrrTjNruDeiYk3orINAoTSo9x) 


### Switch Case :
***
Le switch case est un traitement par cas, il nous permet de lister toutes les combinaisons possible dans programme, reprenons l'exemple ci-dessus on qualifie l'âge pour savoir si la personne il est majeur ou mineur, en utilisant switch case on peut même ajouter une dernière conditions ou la personne vraiment à des problème d'âge ( C'est une possibilité parmi d'autres).

🏷️ Syntaxe de base : 

```CSS
switch(condition)
{
    case 1 : instructions; break;
    case 2 : instructions;break;
    ....
    case n : instructions; break;
    default:instructions;
}

```


### Les ternaires:
***

Les ternaires c'est une écriture simplifiée des constructions de conditions `if..else`, de telle façon qu'on se pose une question qui nous permet de valider la condition initiale 

🏷️ Exemple : 

```CSS
int result = val1 > val2 ? val1:val2;
/*  

Si on veut faire une superposition et traduire ce petit programme on obtient

int result = val1 > val2;

if(result)
{
  return val1;
}

else 
{
   return val2;
}


*/
```


  

