Tags: #expansão #atributos 

A sorte é um atributo auxiliar influenciado pelos seus outros atributos, que permite você usar um dado extra ao rolar qualquer perícia.
Seu cálculo é:
- (3 × Média dos atributos - 2 × Desvio padrão dos atributos) arredondado 
- Para não ter que fazer este cálculo satânico, utilize a [[Planilha]]
Para aqueles que preferem não usar um cálculo tão complexo, pode utilizar o cálculo simplificado:
<<<<<<< main
<<<<<<< main
- (2 - (Maior atributo - Menor atributo)) × Patamar
A mecânica de sorte pode ser ignorada também (mas não faça isso, ela é muito mais legal!), ou então ser atribuída de outra forma, seja criativo!
=======
- (2 - (Maior atributo - Menor atributo)) × Patamar <= Atualmente isto está extremamente quebrado, lowkey acho que é impossível simplificar o cálculo acima
=======
- (2 - (Maior atributo - Menor atributo)) × Patamar <= Atualmente isto está extremamente quebrado, lowkey acho que é impossível simplificar o cálculo acima
>>>>>>> origin/main
A mecânica de sorte pode ser ignorada também (mas não faça isso, ela é muito legal!), ou então ser atribuída de outra forma, seja criativo!
>>>>>>> origin/main

## Rolagem dos dados:
Para rolar os dados utilizando a mecânica de sorte, use a tabela a seguir para saber qual dado auxiliar usar:
Sorte 0 = Nenhum dado
Sorte 1 = D2 (pode usar uma moeda)
Sorte 2 = D3
Sorte 3 = D4
Sorte 4 = D5
Sorte 5 = D6

O máximo de sorte é 5 e mínimo -5

Por padrão, você rola 1D20 para os resultados de [[Perícias]], porém, se sua sorte for diferente de 0, você rola um dado auxiliar. O Cálculo para o resultado é:
- Valor do D20 + (Valor do dado auxiliar - 1) 
- Se o valor de sorte for negativo, subtraia ao invés de somar

### Acertos e Falhas Críticos

Se o resultado do D20 for 1, isso é considerado uma falha crítica, independente do resultado do dado auxiliar, e se o resultado for 20, é um acerto crítico. Porém, se o resultado natural não for um acerto ou falha crítica, o dado auxiliar pode forçar isso, se seu resultado for máximo.
Exemplos:
- Sorte positiva; Resultado do D20 = 18, Resultado do Dado Auxiliar (D4) = 3, Resultado total = 21; não crítico
- Sorte positiva; Resultado do D20 = 18, Resultado do Dado Auxiliar (D4) = 4; Resultado total = 22; acerto crítico
- Sorte negativa; Resultado do D20 = 2, Resultado do Dado Auxiliar (D3) = 2; Resultado total = 0; não crítico
- Sorte negativa; Resultado do D20 = 2, Resultado do Dado Auxiliar (D3) = 3; Resultado total = -1; falha crítica
