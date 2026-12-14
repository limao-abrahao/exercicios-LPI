# Slide-5 LPI

## Questão 1

- Leia dois inteiros a e b.
- Exiba os valores de a e b.
- Crie um ponteiro p para a variável com o maior valor.
- Através de p subtraia 50 da variável com o maior valor.
- Exiba os valores de a e b novamente.

### Resposta

```c
#include <stdio.h>

void main(int a , int b , int* p){
    printf("Digite o valor de A e B: ");
    scanf("%d %d" , &a , &b);
    printf("A = %d , B = %d \n" , a , b);
    if (a > b){
        p = &a;
    } else {
        p = &b;
    }
    *p = *p - 50;
    printf("A = %d , B = %d \n" , a , b);
}
```

## Questão 2

Uma conta é representada por um inteiro que guarda o saldo total:

```
int minha_conta;
```

Uma compra na internet é efetuada por uma chamada `compra(conta,valor)`.
A função recebe um ponteiro para uma conta e um valor a ser debitado:

```
void compra (int* conta, int valor) {
    <...>
}
```

Um casal tem duas contas e quer usar a conta com maior saldo para fazer uma
compra de 500 reais.
Faça um programa que leia o saldo das duas contas e efetue a compra
corretamente.
Ao final, o programa deve exibir os saldos das duas contas.

### Resposta

```c
#include <stdio.h>

void compra(int* conta , int valor){
    *conta = *conta - valor;
}


void main(int conta_1 , int conta_2 , int* p){
    printf("digite o valor da conta 1 : ");
    scanf("%d" , &conta_1);
    printf("digite o valor da conta 2 : ");
    scanf("%d" , &conta_2);
    if (conta_1 > conta_2){
        p = &conta_1;
    } else {
        p = &conta_2;
    }
    compra(p , 500);
    printf("conta 1: %d , conta 2: %d \n" , conta_1 , conta_2);
}
```

## Questão 3

Agora, o casal tem uma lista de compras a efetuar:

```
int compras[] = { 100, 50, 80, 30, 20 };
```

Faça um programa que leia o saldo das duas contas e efetue as compras
corretamente, sempre usando a conta com o maior saldo.
A cada compra, o programa deve exibir os saldos das duas contas.

### Resposta

```c
#include <stdio.h>

void compra(int* conta , int valor){
    *conta = *conta - valor;
}


void main(int conta_1 , int conta_2 , int* p){
    int compras[] = {100 , 50 , 80 , 30 , 20};
    printf("digite o valor da conta 1 : ");
    scanf("%d" , &conta_1);
    printf("digite o valor da conta 2 : ");
    scanf("%d" , &conta_2);
    printf("conta 1: %d , conta 2: %d \n" , conta_1 , conta_2);
    for (int i = 0 ; i < sizeof(compras)/sizeof(compras[0]) ; i++){
        if (conta_1 > conta_2){
            p = &conta_1;
        } else {
            p = &conta_2;
        }     
        compra(p , compras[i]);
        printf("conta 1: %d , conta 2: %d \n" , conta_1 , conta_2);
    }
}
```

## Questão 4

Crie uma função troca que receba dois ponteiros para inteiros p1 e p2 e troque
os conteúdos por eles apontados:

```
int x=10, y=20;
troca(&x, &y);              // definir essa funcao
printf("%d %d\n", x, y);    // 20 10
```

### Resposta

```c
#include <stdio.h>


void troca(int* p1 , int* p2){
    int a;
    a = *p1;
    *p1 = *p2;
    *p2 = a;
}



void main(int x , int y){
    printf("Digite um valor de x: ");
    scanf("%d" , &x);
    printf("Digite um valor de y: ");
    scanf("%d" , &y);
    troca(&x , &y);
    printf("x = %d , y = %d \n" , x , y);
}
```
