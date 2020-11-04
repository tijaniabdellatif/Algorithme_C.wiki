## Avant propos :
***
```diff
+ Avant de commencer notre cours sur les types de donnée 
+ je vous invite à comprendre le système binaire et les unités de mesure de la mémoire, je vous donne un petit guide
```
| Unit  | Equivalent |
| ------------- | ------------- |
| ``` 1 octet```  | ``` 8 bits``` |
| ``` 1 bit ``` | ``` 01010110```  |

[Visitez ce lien || Système de numération ](https://sti.discip.ac-caen.fr/IMG/pdf/la_numeration.pdf)

## les types de donnée primitifs:

le langage C est fortement typé, car il travaille directement avec la mémoire, donc il faut annoncer à la mémoire le type avec lequel on veut travailler enfin de bien réserver une place par rapport au type, l'emplacement est réservé avec une adresse unique

### _Il existe 3 types élémentaires_ :
***
* *entier*  : `int = 4 octet` `long = 8 octet`
* *réels* : `float = 4 octet`  `double = 8 octet`
* *caractère* : `char = 4 octet`
* *Chaine de caractères* : `ASCI CODE = c'est un tableau des caracteres speciaux de 256 caractere de 0 à 255`

### _Déclaration d'un type_:
***
* `int a = 7`
* `float poids = 6.32`
* `char sex = "M"`
* `long tel = 0671415075`
* `double pi = 3.14533433334333`

## Manipulation des variables :

Il faut toujours faire attention à la déclaration des variables et son affection , au contraire des langages des programmations comme le Javascript et le php , le C exige d'avoir un nom de variable (referencé par une adresse) et une valeur d'affectation.

### _exemple :_
***

`char sexe = "M";`

### _Déclaration d'une constante_:
***
`const float PI = 3.14;`  ||  `#define PI 3.14;`

En mathématique une constante est défini comme : 
`f(x) = 2 => x € IN`

## Distinction : 

Alors pour résumer une variable en C est un conteneur en mémoire permettant de stocker une valeur typée 

```diff
-<type> nom_variable = value;
```
* [les variables en mémoire ](https://miro.com/welcomeonboard/aHGMs4WU33WbEj01k9RPunBOVh5OpdyWcG4Gy8slgsEjg2DtjpG0OaaQwc6ErgjM)







 ## _Hints_ :question: 

`#define` : est un pré-processeur pour déclarer une constante 
 
Votre premier programme en C 👍 
```
#include <stdio.h>
#include <stdlib.h>

int main()
{
    printf("Hello world!\n");
    return 0;
}


```