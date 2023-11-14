Para declarar um string em c utilizamos a variavel do tipo char especificando a quantidade caractere 

~~~c
#include <stdio.h>
#include <stdlib.h>

void main()
{
    char nomeCompleto[100];

    printf("Digite seu nome completo: ");
    //entrada de dados da string pelo teclado 
    fgets(nomeCompleto, 100 , stdin); //o numero 100 é o limitador de caractere
    
    //imprimindo a string
    printf("Seu Nome: %s\n" , nomeCompleto);

    system("pause");
}




~~~