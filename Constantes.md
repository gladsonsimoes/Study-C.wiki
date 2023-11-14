na linguagem C temos duas formas de declarar uma constante que é pelo <b> #define </b> ou pelo <b> const </b>
a diferença entre os dois é a forma que você irá precisar conversar com o processador

- #define : é um tipo de constante para conversar diretamente com pré-processador

Usando a constante como <b> #define </b>:
~~~c
#include <stdio.h>
#include <stdlib.h>
#define constanteDefine 5 


void main()
{
    //imprimindo a constanteDefine
    printf( "Constante Define: %i \n", constanteDefine );

    system("pause");
}
~~~


Usando a constante como <b> const </b>:

~~~c
#include <stdio.h>
#include <stdlib.h>

void main()
{
    const int constante = 10;
    printf("Constante Const: %i \n" , constante);

    system("pause");
}
~~~
