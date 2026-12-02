# Slide-4 LP1

## Questão 1

Crie uma função `eh_primo` que recebe um inteiro `n` e retorna se ele é primo
ou não.

Exemplos:
- `eh_primo(4) -> 0`
- `eh_primo(7) -> 1`

Dicas:
- A operação % calcula o resto entre dois valores.
    - `11 % 4 = 3`
- Em C, tipicamente usamos 1 e 0 para representar verdadeiro e falso,
  respectivamente.

### Resposta

```c
#include <stdio.h>
#include <math.h>

int eh_primo(int x){
    if (x == 2){
    return 1;
    }
    float y = sqrt(x);
    for (int i = 2 ; i < (y + 1) ; i++){
        if (x % i == 0){
            return 0;
            }
        }
    return 1;
}

void main(int num , int resp){
    printf("Digite um número para saber se ele é primo: ");    
    scanf("%d" , &num);
    resp = eh_primo(num);
    if (resp == 0){
        printf("%d não é primo \n" , num);
    } else if (resp == 1){
        printf("%d é primo \n" , num);
    }
}


  ```

## Questão 2

Crie uma função `todos_os_primos` que recebe um inteiro `max` e exibe todos os
primos entre `1` e `max`.

Use a função `eh_primo` do exercício anterior sem alterá-la.

### Resposta

```c
#include <stdio.h>
#include <math.h>


int eh_primo(int x){
    if (x == 2){
    return 1;
    }
    if (x == 1){
    return 1;
    }
    float y = sqrt(x);
    for (int i = 2 ; i < (y + 1) ; i++){
        if (x % i == 0){
            return 0;
            }
        }
    return 1;
}

void main(double num , int resp , int i){
    printf("Digite um número para saber se ele é primo: ");    
    scanf("%lf" , &num);
    
    for (i = 1 ; i < (num + 1) ; i++){
            resp = eh_primo(i);
            if (resp == 0){
                printf("%d não é primo \n" , i);
        } else if (resp == 1){
            printf("%d é primo \n" , i);
        }
    }

}

```

