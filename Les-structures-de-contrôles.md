### Avant propos 

On distingue 3 types des structures de contrôles qui se représente comme une boucle, et une boucle c'est une répétition d'une ou plusieurs instructions dans un bloc. 

* La boucle `for`
* La boucle `while`
* La boucle `do .... while`

Le principe des boucles est de répéter des instructions jusqu'à l'atteinte de la condition d'arrêt qui est défini préalablement ou pendant le programme, 
l'ensemble de boucle dispose généralement de 4 étapes :

```CSS 
[1] Initialisation 
[2] Conditions 
[3] exécution d'instruction (si la condition est vrai)
[4] l'itération
```

__La boucle For__:
***
La structure de contrôle `for` consiste à faire des répétitions d'instructions tant que la condition est vérifié.

**Exemple**: 
On suppose qu'on va dire bonjour à 10 personnes sur un programme en C, c'est pénible de le manifester sur 10 lignes, a l'instar de ceci les boucles vont nous permettre d'écrire bonjour en une seule ligne et qui va être dites à 10 personnes 
```CSS
for(int i=0;i<=10;i++)
  {
      printf("Bonjour\n");
  }

/* les étapes de la boucle for (voir en dessous)*/
  for([1],[2],[4])
  {
      [3];
  }

```
__La boucle while__:
***
c'est exactement comme la boucle `for`, la seule différence c'est qu'il est utilisé lorsqu'on connait pas les cas trivial ou le cas d'arrêt (la condition d'arrêt)

```CSS
int i = 0 [1]
while(i<10) [2]
{
    printf("bonjour"); [3]
    i++; [4]
}

```

__La boucle do...while__:
***
c'est exactement comme `while`, la sule différence est que le bloc d'instruction est exécuté au moins une fois avant la vérification du cas d'arrêt 

```CSS
int i = 0;
do
{
    printf("Bonjour");
    i++;

}while(i>10);

```


