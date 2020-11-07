# fonctions et mémoire : 

Supposons qu'on a la fonction suivante :
```CSS
int add(int tempa,int tempb)
{
   int tempresult = tempa + tempb;
   return tempresult
}

int main()
{  
    int a = 2;
    int b = 5;
    int result = a+b;
    printf("le resultat est %d",result);
    return 0;
}
```

🏷️  En ce qui concerne la memoire, une question primordial se pose, comment la mémoire traite ce genre de situation lorsqu'on a une fonction qui retourne un résultat en mémoire. L'astuce est que une fois le programme est compilé notre système crée 3 slot de mémoire.
```diff
+  L'épilogue  = le traitement,  le résultat des variables déclarée sur la fonction main()
+ le prologue : s'occupe de créer une mémoire qui sauvegarde la première état a = 5 b = 2
+ le traitement : est tout simplement le slot de la mémoire ou l'opération est mise au contrôle, création d'une mémoire tampon pour stocker a et b de la fonction add()
```
Apres la fin de l'exécution , les mémoires sont automatiquement vidé en attendant une autre exécution de la fonction `add()`


# fonction itérative :
lorsqu'il utilise la structure du contrôle comme for `while` or `do...while`

__Exemple factorielle__:
***

```CSS
en sachant que 0!=1
n! = n * (n-1)!
4! = 4*3*2*1
```
```CSS

#include <stdio.h>
 

int fact(int n)
{
     int temp = 1;
    for(int i=1;i<=n;i++)
    {
           temp*=i;
    }
    return temp;
}

int main()
{
  int nbr
 
  printf("Entrez un nombre pour calculer sa factorielle\n");
  scanf("%d", &nbr);
 
printf("\n");
int n = fact(nbr);
printf("le factorielle du nombre %d est : %d",nbr,n);
 
  return 0;
}

```
# fonction récursive : 
une fonction récursive est une fonction  qui fait référence a elle même, mais ce qu'il faut avoir c'est la cas d'arrêt ou la condition d'élimination 

__Exemple de la récursivité__ :
```CSS
On veut Calculer le factorielle de 5!
on sait que la formule est : n! = n*(n-1)!
on se focalise sur cette formule pour dupliquer notre travail
l'état initial est que 0! = 1
l'état final est n*(n-1)!
5! = 5 * 4! 
4! = 4 * 3!
3! = 3 * 2!
2! = 2 *  1!
1! = 1* 0!  
mathématiquement : 0!=1 donc on peux revenir en arrière pour y aller à la déduction

--Fibonaci 
f(n) = f(n-1) + f(n-2) 
n = 0 => 0
n = 1 => 1
n > 1 => f(n-1)+f(n-2)
```

```CSS
#include<stdio.h>
int fibo(int n)
{
    if(n==0)
    {
        return 0;
    }
    else if(n == 1)
    {
        return 1;
    }
    else {

        return fibo(n-1)+fibo(n-2);
    }
}

int main()

{

   int n;
   printf("Entrez la valeur de n \n");
   scanf("%d",&n);  
   printf("la suite de fibonnaci du nombre %d est : %d",n,fibo(n));

  return 0;
}

```

