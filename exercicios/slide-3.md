# Slide-3 LP1

## Questão 1

- O que é um tipo de dados?
- Para que servem os tipos?

 ### Resposta
```
 1) a) Tipo de dado é o que define a natureza do dado que está sendo lido.

    b)Os tipos de dados servem para definir quais operações os dados podem fazer,
      além de otimizar o processamento deles porque não precisa de gasto de processamento para descobrir o tipo.
```

## Questão 2

Considere o programa a seguir:

```
#include <stdio.h>
void main (void) {
    printf("Soma = %d\n", 100-"10");
}
```

- O que você espera que aconteça ao compilar o programa? Por quê?
- Quais são os tipos dos operandos na operação de subtração?
- Transcreva a mensagem de erro de compilação e a explique.

### Resposta

```
2) a)É esperado que de erro na compilação porque 100 é um inteiro, e "10" está como um char,
     fazedno assim que essa operação (100 - "10") seja impossivel de ocorrer, dando erro.

   b) 100 é um inteiro e "10" é um char
   
   c)error: invalid operands to binary - (have ‘int’ and ‘char *’)
     é impossivel de fazer uma subtração de um int com um char

```

## Questão 3

- Crie um vetor para guardar 50 temperaturas:
    - `int temps[50];`
- As temperaturas variam entre -100 e 100.
- Leia as 50 temperaturas para o vetor
- Calcule a média das temperaturas no vetor
- Exiba a quantidade de leituras acima da média calculada
- Em vez de `int`, use o tamanho mais econômico
- (Mas lembre-se que o `"%d"` do scanf só funciona com o tipo `int`.)

### Resposta

```c
#include <stdio.h>

void main (void){
	short temp[50];
	short soma;
	float media;
	for ( int i = 0 ; i < 50 ; i++){
		printf("digite a temperatura: ");
		scanf("%hd" , &temp[i]);
		soma = soma + temp[i];
		media = media + 1;
	}
	media = soma/media;
	printf("Média: %.1f .Notas acima da média: " , media);
	for (int i = 0 ; i < 50 ; i++){
		if (temp[i] > media){
			printf("%d " , temp[i]);
		}
	}
	printf("\n");
}
```

## Questão 4

- Qual é a diferença entre tipagem estática e dinâmica?
- Dê exemplos de linguagens que usem tipagem estática e exemplos de linguagens
  que usem tipagem dinâmica.
- Por quê uma linguagem com tipagem estática é tipicamente mais rápida do que
  uma com tipagem dinâmica? Justifique usando um exemplo.

### Resposta

```
4) a) a tipagem estática você define o tipo de variavel antes da compilação, enquanto a dinamica ela definine o tipo de variavel durante a compilação do código e pode ser mudada durante ela
   b) exemplo de tipagem estática: C , C++ , Java , Rust, ...
      exemplo de tipagem dinamica: Python , Javascript , PHP , ...
   c) Uma linguagem com tipagem estática normalmente é mais rapida porque ela não precisa gastar capacidade de procesamento para definir o tipo de variavel,
      já que ela ja foi definida antes , enquanto a dinamica faz isso durante todo o processo , fazendo com que fique mais lenta.
      Por exenmplo no C quando você define uma variavel x como int ela não gasta capacidade de procesamento para ver se depois ela vira um char ou um float,
      enquanto o Python fica fazendo essa verificação e gastando capacidade de procesamento.

```
 
