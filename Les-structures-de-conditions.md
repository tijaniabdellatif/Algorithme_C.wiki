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

Enfin les structures de contrôle peuvent être interprété comme une arbre de décision 

🏷️  [Arbre de décision simple](https://miro.com/welcomeonboard/6Gz47NncAh8vFKG0mjfDuNnfjwKOG3uPv2uF74GkrrTjNruDeiYk3orINAoTSo9x) 

  

