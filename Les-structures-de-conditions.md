### Avant propos : 

Une structure de contrôle est une technique de la programmation en général permettant de tester une variable ou plusieurs variables selon une condition ou plus.

🏷️ Syntaxe : 
```CSS

if .... else

si <condition> alors [instructions]
si<conditions> alors {instruction} sinon {instructions}

if(age > 18) 

 affiche("majeur") 

else 

affiche("mineur")

```
🏷️ Reproduction en C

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

| A      | B | A and B        
| ------------- |:-------------:|:-------------:
| 0   | 0| | 0|
| 0   | 1| | 0|
| 1   | 0| | 0|
| 1  | 1| | 1|


