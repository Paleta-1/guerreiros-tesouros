---
Tags:
  - base
  - status
---
# Status
Os status (ou subatributos) são os números que definem o personagem em combate. Cada um vem de um [[Atributos|atributo]], do nível, da raça, da classe e dos itens. Você calcula uma vez, anota na ficha e só muda quando algum deles mudar.

Nas fórmulas, "DES", "VIG", "AST" e "VON" são o **valor** do atributo (em PA), não o dado. As divisões são arredondadas para baixo: use a tabela de [[Atributos]].

## Subatributos do personagem
| Subatributo | Fórmula | Para que serve |
| ----------- | ------- | -------------- |
| **PV** (pontos de vida) | PV da raça + PV da classe × nível + VIG × 2 | Quanto dano você aguenta (veja [[Pontos de Vida]]). |
| **PE** (pontos de energia) | 5 + PE da classe × nível + VON × 2 | O único recurso do sistema, gasto por poderes e magias. |
| **MOV** (movimento) | MOV da raça + DES ÷ 4 | Quantos quadrados você anda com uma ação de movimento. |
| **ESQ** (esquiva) | 8 + DES ÷ 2 + itens | O número que um ataque físico precisa alcançar para acertar você. |
| **RES** (resistência) | 8 + VON ÷ 2 + itens | O número que uma magia precisa alcançar para acertar você. |
| **DEF** (defesa) | só itens: armadura, capacete e, nos ataques bloqueados, escudo | Reduz o dano físico que você sofre. Não reduz magias. |

- **PV e MOV da raça:** veja a tabela em [[Raça]].
- **PV e PE da classe:** 2 a 4 PV e 1 a 3 PE por nível. Veja a tabela em [[Classe]].

## Perfil de ataque
Estes valores dependem da arma ou da magia usada, então cada arma tem os seus.

| Subatributo | Fórmula | Para que serve |
| ----------- | ------- | -------------- |
| **PRE** (precisão) | AST ÷ 3 + bônus da arma | Soma no teste de ataque ou de magia. |
| **DAN** (dano) | dado + atributo-chave + outros bônus | O dano do golpe, antes da DEF do alvo. |
| **CRI** (taxa de crítico) | só da arma e dos itens: 12, 11 ou, no máximo, 10 | O valor do d12 natural que faz um crítico. |

- **Teste de ataque:** 1d12 + dado do atributo-chave da arma + PRE, contra a ESQ do alvo.
- **Teste de magia:** 1d12 + dado de VON + PRE, contra a RES do alvo.

O **atributo-chave** é o que soma no DAN:
- **Ataques físicos:** é o da arma (veja [[Armas]]), e vale para o teste de ataque **e** para o DAN. As armas Leves aceitam DES ou VIG: escolha um dos dois para as duas coisas.
- **Magias:** usam dois atributos. A VON acerta, e a AST é o atributo-chave do DAN.
- **Vários ataques por turno:** quem ataca muitas vezes no mesmo turno soma só metade do atributo-chave (arredondada para baixo) em cada ataque. É o caso dos golpes do [[Lutador]] e das criaturas do [[Invocador]]. A página de cada um explica como.

O **dado** é o da arma ou da magia. O material da arma define quantos ela rola (veja *Materiais* em [[Armas]]). Na ficha, anote em cada arma o DAN já pronto, como 1d8 + 6. O **dano** é o que sobra depois de rolar o DAN e descontar a DEF do alvo.

## Exemplo: uma personagem de nível 1
Dalva é uma orc [[Guerreiro|guerreira]] com o poder inicial *Esgrimista*.

**Atributos.** Orcs têm VIG forte e AST fraca. O resto começa com 0.

| DES | VIG | AST | VON |
| --- | --- | --- | --- |
| 0 (1d6) | 3 (1d8) | −2 (1d4) | 0 (1d6) |

**Equipamento.** Com as 300 moedas iniciais, ela compra um machado de guerra, uma cota de malha e um elmo, todos de ferro.

**Status.**

| | Conta | Total |
| - | ----- | ----- |
| **PV** | 18 da raça + 4 × 1 da classe + 3 × 2 do VIG | **28** |
| **PE** | 5 + 2 × 1 da classe + 0 × 2 da VON | **7** |
| **MOV** | 4 da raça + 0 da DES − 1 da armadura pesada | **3** |
| **ESQ** | 8 + 0 da DES − 1 da armadura pesada | **7** |
| **RES** | 8 + 0 da VON | **8** |
| **DEF** | 3 da cota de malha + 1 do elmo | **4** |

**Machado de guerra** (1d12, PRE −1, CRI 12).

| | Conta | Total |
| - | ----- | ----- |
| **PRE** | −1 da AST − 1 do machado + 1 do *Esgrimista* | **−1** |
| **DAN** | 1d12 do machado + 3 do VIG | **1d12 + 3** |
| **CRI** | 12 do machado − 1 do *Esgrimista* | **11** |

Quando ela ataca, rola 1d12 + 1d8 − 1. Contra um goblin com ESQ 9 e DEF 1, ela acerta com 9 ou mais e causa 1d12 + 3 − 1 de dano. Se o d12 mostrar 11 ou 12, é um crítico, e ela rola 2d12.

## Limite para bônus de itens
Como +1 em um teste equivale a cerca de 2 PA, itens e acessórios devem dar no máximo **+1 ou +2** em ESQ, RES e PRE. PV e PE podem receber bônus maiores (+5, +10).

## Descanso
8 horas de descanso em um lugar adequado recuperam todos os PV e PE. Uma refeição leva 1 hora e recupera uma parte deles (veja *Comidas* em [[Consumíveis]]).

A ideia do sistema é que os personagens entrem em cada combate com os PV e os PE cheios, seja descansando, seja comendo.

## Outros status
- [[Condições]]
- [[Limite de Carga]]
