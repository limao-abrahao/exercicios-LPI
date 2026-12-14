# Slide-6 Vetores LPI

## Questão 1

- Crie um vetor de tamanho máximo fixo na função main, ex:

```
int vec[100];
```

- Crie uma função preenche que receba um vetor `xs` de inteiros, uma quantidade
 `n` e preencha o vetor `xs` com `n` números lidos do teclado:

```
void preenche (int* xs, int n);
```

- Crie uma função `media` que receba um vetor `xs`, a quantidade de elementos
  `n` no vetor `xs` e retorne a média entre todos os valores do vetor.

Dentro das funções, use a notação de ponteiros em vez da de índices (`*` vs
`[]`)

- Crie um programa que leia um número e preencha o vetor `vec` com essa
  quantidade de elementos e em seguida calcule a média dos valores do vetor.

### Resposta

```c
#include <stdio.h> 

void preenche(int* vet , int n){
    int x;
    for (int i = 0 ; i < n ; i++){
        printf("Digite o número para a casa %d: ", i);
        scanf("%d" , &x);
        vet[i] = x;
    }
}

void media(int* vet , int n){
    float med;
    int soma = 0;
    for (int i = 0 ; i < n ; i++){
        soma = soma + *(vet + i);
    }

    med = (float) soma / n;
    printf("%.2f \n" , med);
}

void main(int num){
    printf("Digite o número de termos do vetor: ");
    scanf("%d" , &num);
    int vec[num];
    preenche(vec , num);
    for (int i = 0 ; i < num ; i++){
        printf("%d " , vec[i]);
    }
    printf("\n");
    media(vec , num);
}
```

## Questão 2

- Crie um vetor `vet` de 5 posições.
- Leia 5 números e guarde-os em `vet`.
- Exiba todos os números de `vet`.
- Leia um outro número `I`.
- Remova o valor de `vet` no índice `I`.
    - Mantenha o vetor sem buracos!
    - As posições vazias devem ser preenchidas com `0`.

Exemplo:

```
| 90 | 55 | 15 | 70 | 10 |
```

Após remover `I=2`:

```
| 90 | 55 | 70 | 10 |  0 |
```

### Resposta

```c
#include <stdio.h>

void main(int n , int i){
	int vet[5];
	for ( i = 0 ; i < (sizeof(vet)/sizeof(vet[0])) ; i++){
		printf("Digite um valor para a posição %d do vetor: " , i);
		scanf("%d" , &n );
		vet[i] = n;
	}
	for ( i = 0 ; i < (sizeof(vet)/sizeof(vet[0])) ; i++){
	printf("%d " , vet[i]);	
	}
	printf("\n");
	printf("Digite uma das posições que deseja ser removida: ");
	scanf("%d" , &n);
	vet[n] = 0;
	for ( i = n ; i < (sizeof(vet)/sizeof(vet[0])) ; i++){
		if (i == (sizeof(vet)/sizeof(vet[0]) - 1)){
			vet[i] = 0;
		} else {
			vet[i] = vet[i + 1];
		}
	}
	for ( i = 0 ; i < (sizeof(vet)/sizeof(vet[0])) ; i++){
	printf("%d " , vet[i]);	
	}
	printf("\n");
}
```

## Questão 3

- Crie uma função `medias` que recebe um vetor com notas mensais e o modifica
  com as médias bimestrais:

```
void medias (int vs[12]);
```

Considerando o vetor...

```
{ 70,40,50,70,80,30,60,60,90,50,70,60 }
```

...a resposta deve ser...

```
{ 55,60,55,60,70,65 }
```

### Resposta

```c

#include <stdio.h>

void medias(int* vet){
	for (int i = 0 ; i < 12 ; i++){
		if (i % 2 == 0){
			vet[i] = (vet[i] + vet[i + 1]) / 2;
		} else {
			vet[i] = 0;
		}
	}
}

void main(){
	int notas[12] = { 70,40,50,70,80,30,60,60,90,50,70,60 };
	medias(notas);
	for (int i = 0 ; i < (sizeof(notas)/sizeof(notas[0])) ; i++){
		if (notas[i] != 0){
			printf("%d " , notas[i]);
		}
	}
	printf("\n");
}
```

