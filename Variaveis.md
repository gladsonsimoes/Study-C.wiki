## Variaveis 

### tipos de dados básicos das variáveis:

| Var Type | bytes | Var Value |
|--- |--- |--- |
| char | 8 | -127 a 127 |
| int | 16 | -32.767 a 32.767 |
| float | 32 | Seis dígitos de precisão  |
| double | 64 | Dez dígitos de precisão | 


### Temos algumas variações destes tipos, que são:

| Var Type | bytes | Var Value |
|--- |--- |--- |
| unsigned char | 8 |  0 a 255 |            
| signed char | 8 | -127 a 127 |                                            
| unsigned int |  16 | 0 a 65.535 |                      
| signed int |  16 | O mesmo que int |                                        
| short int |  16 | O mesmo que int |
| unsigned short int |  16 | 0 a 65.535 |
| signed short int | 16 | O mesmo que short int|
| long int | 32 | -2.147.483.647 a 2.147.483.647 |
| signed long int | 32 | o mesmo que long int |
| unsigned long int | 32 | 0 a 4.294.967.295 |
| long double | 80 | Dez dígitos de precisão |

---

## Inicialização das variáveis:

Você pode inicializar de duas formas as variaveis:

atribuindo um valor
~~~c
tipo nome_da_variavel = valor;
~~~
ou
deixando uma variavel sem valor (depois chamando no código)
~~~c
dataType nome_da_variavel;
~~~

---

abaixo estão todos os tipo das variaveis:

~~~c
#include <stdio.h>
#include <stdlib.h>

void main()
{
    //variáveis principais
    char character; 
    int integer; //-32.767 a 32.767
    float floatRealNumber; //Seis dígitos de precisão
    double doubleRealNumber; //Dez dígitos de precisão

    //variações dos tipos das variaveis (para casos especificos)

    //variações char
    unsigned char characterUnsigned; 
    signed char characterSigned;

    //variações int
    unsigned int integerUnsigned;
    signed int integerSigned;
    short int integerShort;
    unsigned short int integerShortUnsigned;
    signed short int integerShortSigned;
    long int integerLong;
    signed long int integerLongSigned;
    unsigned long int integerLongUnsigned;

    //variações double
    long double doubleLong;


    system("pause"); // pausar o console (somente para windows)
}
~~~


## Atribuindo valores na variavel:

~~~c
#include <stdio.h>
#include <stdlib.h>

void main()
{

    //variaveis sem declaracao de valor!
    char character;
    int integer;
    float floatRealNumber;
    double doubleRealNumber;

    //chamando a variavel e adicionando valor
    character = 'c';
    integer = 1;
    floatRealNumber = 12345.6; 
    doubleRealNumber = 11.6;

    system("pause"); // pausar o console (somente para windows)
}
~~~

## Imprimindo valores da variavel:
na linguagem em c para que cada valor da variavel possa ser impressa devemos colocar parametro <b> % </b> e o tipo a ser impresso 

veja o exemplo de como usar:
~~~c
#include <stdio.h>
#include <stdlib.h>

void main()
{
    // variaveis sem declaracao de valor junto!
    char character = 'c';
    int integer = 12;
    float floatRealNumber = 12345.6f;
    double doubleRealNumber = 12.67;

    //%c para char
    printf("\n Caractere : %c" , character);

    //%d para int
    printf("\n Valor Inteiro : %d" , integer);

    //%f para float
    printf("\n Valor Float : %f" , floatRealNumber);

    //%Lf para double
    printf("\n Valor Double : %Lf" , doubleRealNumber);

    printf("\n");
    
    system("pause"); // pausar o console (somente para windows)
}
~~~