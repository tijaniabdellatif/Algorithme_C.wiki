## fonctions et memoire : 
supposons qu'on a la fonction suivante :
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

En ce qui concerne la memoire ? une question primordial se pose, comment la memoire traite ce genre de situation lorsqu'on a une fonction qui retourne un resultat en memoire.
l'astuce est que une fois le programme est compilé notre systeme cree 3 slot de memoire
le prologue = le traitement = epilogoque 
le prologue : s'occupe de creer une memoire qui sauvegarde la premiere etat a = 5 b = 2
le traitement : est tout simplement le slot de la memoire ou l'operation est mise au controle
               creer une memoire tampo pour stocker a et b de la fonction add()

l'epilogue : le resultat des variables declarée sur la fonction main()

apres la fin de l'excution , les memoires sont automatiquement vidé en attendant une autre execution de la fonction add()


# fonction iterative :
lorsqu'il utilise la structure du controle comme for while or do while

Exemple factorielle :
en sachant que 0!=1
n! = n * (n-1)!
4! = 4*3*2*1
c'est une iteration

# fonction recursive : 
une fonction qui fait reference a elle meme, mais ce qu'il faut avoir
-- le point d'arret : cas d'arret 
-- Cas general 

exemple de la recursivité :
On veux Calculer le factorielle de 5! :
on sait que la formule est : n! = n*(n-1)!
on se focalise sur cette formule pour dupliquer notre travail
l'etat initial est que 0! = 1
l'etat final est n*(n-1)!
5! = 5 * 4! 
4! = 4 * 3!
3! = 3 * 2!
2! = 2 *  1!
1! = 1* 0!  
mathematiquement : 0!=1 donc on peux revenir en arriere pour y aller à la déduction

--Fibonaci 
f(n) = f(n-1) + f(n-2) 
n = 0 => 0
n = 1 => 1
n > 1 => f(n-1)+f(n-2)