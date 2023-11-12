Para pegarmos um valor do teclado em c utilizamos o <b> scanf </b>

no <b> scanf </b> pegamos o tipo de dados da variavel que é por exemplo é int utlizamos <b> %d </b> para o valor int , no segundo parametro colocamos o nome da variavel com &:

para ficar mais claro veja o exemplo com o int:

~~~c
#include <stdio.h>
#include <stdlib.h>

int main()
{
   int A;

   printf("\nDigite o valor 01: ");
   scanf("%d" , &A );

   system("pause");


return 0;
}
~~~