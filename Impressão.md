Na Linguagem C eu utilizei <b> printf </b> e o <b> puts </b>

veja o exemplo de como usar as duas funções para imprimir no console:
~~~c
#include <stdio.h>
#include <stdlib.h>

void main() 
{
    //imprimindo Hello World 
    printf("\n Hello World! \n");

    //outro também semelhante é o puts
    puts("\n Ola Mundo! \n");

    //pausar o console (somente para windows)
    system("pause");
}
~~~