---
Tags:
  - base
  - status
---
Os status (ou subatributos) são os números que definem o personagem em combate. Cada um vem de um [[Atributos|atributo]], do nível, da raça, da classe e dos itens.

Nas fórmulas, "DES", "VIG", "AST" e "VON" são o **valor** do atributo (em PA), não o dado. Divisões são arredondadas para baixo; use a tabela de referência em [[Atributos]].

## Subatributos do personagem
| Subatributo | Fórmula |
| ----------- | ------- |
| **PV** (pontos de vida) | PV da raça + PV da classe × nível + VIG × 2 |
| **PE** (pontos de energia) | 5 + PE da classe × nível + VON × 2 |
| **MOV** (movimento) | MOV da raça (normalmente 4) + DES ÷ 4 |
| **ESQ** (esquiva) | 8 + DES ÷ 2 + itens |
| **RES** (resistência) | 8 + VON ÷ 2 + itens |
| **DEF** (defesa) | apenas itens: armadura, capacete e, nos ataques bloqueados, escudo |

- **PV:** veja [[Pontos de Vida]].
- **PE:** é o único recurso do sistema, gasto por habilidades e magias.
- **PV e PE da classe:** 2 a 4 PV e 1 a 3 PE por nível. Veja a tabela em [[Classe]].
- **MOV:** número de quadrados que o personagem pode andar com uma ação de movimento.
- **ESQ:** o número que um ataque físico precisa alcançar para acertar.
- **RES:** o número que uma magia precisa alcançar para acertar.
- **DEF:** reduz o dano físico recebido (dano mínimo 1). Magias não são reduzidas por DEF.

## Perfil de ataque
Estes valores dependem da arma ou magia usada, então cada arma tem o seu. Três termos definem o dano:

| Termo | De onde vem | Exemplo: espada longa, VIG 6 |
| ----- | ----------- | ---------------------------- |
| **Dado** | da arma ou da magia | 1d8 |
| **Atributo-chave** | do tipo de ataque | VIG |
| **DAN** | dado + atributo-chave + outros bônus | 1d8 + 6 |

Na ficha, anote em cada arma o DAN já pronto (1d8 + 6). O **dano** é o que sobra depois de rolar o DAN e descontar a DEF do alvo.

- **Ataques físicos:** o atributo-chave é o da arma (veja [[Armas]]). Ele vale para o teste de ataque **e** para o DAN. As armas Leves aceitam DES ou VIG: escolha um dos dois para as duas coisas. O material da arma define quantos dados ela rola (veja *Materiais* em [[Armas]]).
- **Magias:** usam dois atributos: VON no teste de magia e AST como atributo-chave do DAN.
- **Vários ataques por turno:** quem ataca muitas vezes no mesmo turno soma só metade do atributo-chave (arredondada para baixo) em cada ataque. É o caso dos golpes do [[Lutador]] e das criaturas do [[Invocador]]. A página de cada um explica como.

| Subatributo | Fórmula |
| ----------- | ------- |
| **PRE** (precisão) | AST ÷ 3 + bônus da arma |
| **DAN** (dano) | dado + atributo-chave + outros bônus |
| **CRI** (taxa de crítico) | definida apenas pela arma e por itens (12, 11 ou no máximo 10) |

- **Teste de ataque físico:** 1d12 + dado do atributo-chave + PRE, contra a ESQ do alvo.
- **Teste de magia:** 1d12 + dado de VON + PRE, contra a RES do alvo.

## Limite para bônus de itens
Como +1 em um teste equivale a cerca de 2 PA, itens e acessórios devem dar no máximo **+1 ou +2** em ESQ, RES e PRE. PV e PE podem receber bônus maiores (+5, +10).

## Descanso
8 horas de descanso em um lugar adequado recuperam todos os PV e PE. Entre os combates, uma refeição recupera uma parte deles (veja *Comidas* em [[Consumíveis]]). Em um dia cheio, um grupo pode enfrentar até cerca de 3 combates entre descansos; os PE das classes foram calibrados para isso.

## Outros status
- [[Condições]]
- [[Limite de Carga]]
