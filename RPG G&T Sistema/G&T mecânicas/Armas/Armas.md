Tags: #armas #combate 

# Armas
As armas de G&T são divididas em **categorias** (arquétipos). Cada categoria tem um perfil padrão (Arcos e Pólvora têm dois): o atributo-chave, o dado, a precisão, a taxa de crítico, as mãos e as propriedades. Cada arma específica pertence a uma categoria e usa o perfil dela, com no máximo uma variação (veja *Variações*).

As classes são proficientes em categorias, não em armas específicas.

## Como uma arma funciona
- **Atributo-chave:** o atributo da arma (coluna *Atributo* da tabela). Ele vale para o teste de ataque **e** para o DAN. Armas de disparo usam DES. Armas corpo a corpo usam VIG, mas as **Leves** também aceitam DES: escolha um dos dois para as duas coisas.
- **Teste de ataque:** 1d12 + dado do atributo-chave + PRE (veja [[Status]]). O PRE soma AST ÷ 3 e o bônus da arma.
- **DAN:** dado da arma + metade do atributo-chave + bônus do material (veja *Materiais*) + outros bônus. O dano é o DAN rolado menos a DEF do alvo.
- **Taxa de crítico (CRI):** valor mínimo no d12 natural para o ataque ser um crítico (nunca abaixo de 10). No crítico, a quantidade de dados da arma é dobrada, mas o bônus do material não. Veja [[Combate]].
- **Alcance:** em quadrados. Armas corpo a corpo têm alcance 1, a menos que a propriedade diga outra coisa.
- **Sem proficiência:** qualquer personagem pode usar uma arma de categoria em que não é proficiente, com −2 no teste de ataque. Em armas com Recarga, ele também só pode recarregar com a ação padrão.

## Categorias
| Categoria | Exemplos | Atributo | Dado | PRE | CRI | Mãos | Propriedades |
| --------- | -------- | -------- | ---- | --- | --- | ---- | ------------ |
| **Simples** | Faca, porrete, tocha, ferramentas, desarmado | VIG | 1d4 | 0 | 12 | 1 | Qualquer personagem é proficiente |
| **Leves** | Adaga, espada curta, florete, sabre leve, katana | DES ou VIG | 1d6 | +1 | 11 | 1 | — |
| **Balanceadas** | Espada, cimitarra, maça, machado de guerra | VIG | 1d8 (1d10 com duas mãos) | 0 | 12 | 1 ou 2 | — |
| **Pesadas** | Montante, machado grande, martelo de guerra | VIG | 1d12 | −1 | 12 | 2 | — |
| **Longas** | Lança, alabarda, glaive | VIG | 1d6 | 0 | 12 | 2 | Alcance 2 |
| **Arcos** | Arco curto, arco longo, funda | DES | 1d6 | 0 | 12 | 2 | Alcance 6 |
| **Arcos** (bestas) | Besta leve, besta pesada | DES | 1d10 | 0 | 12 | 2 | Alcance 8 · Recarga |
| **Pólvora** | Mosquete, bacamarte, pistola | DES | 2d6 | 0 | 12 | 2 | Alcance 2 a 10 · Linha reta · Recarga |
| **Pólvora** (morteiros) | Morteiro, trabuco, lança-granadas | DES | 1d4 | 0 | 12 | 2 | Alcance 4 a 10 · Área (diamante 1) · Indireto · Recarga |
| **Focos** | Cajado, varinha, orbe, tomo | VIG (corpo a corpo) | 1d4 (1d6 com duas mãos) | 0 | 12 | 1 ou 2 | Foco |

**Arcos** e **Pólvora** têm dois perfis, mas cada uma é uma categoria só: quem é proficiente nela sabe usar os dois.

**As armas de disparo formam uma escala:** quanto menos flexível, mais dano. O **arco** atira em qualquer direção, inclusive em alvos adjacentes, e não precisa recarregar. A **besta** também, mas precisa recarregar. A **arma de fogo** precisa recarregar, só atira em linha reta e não atira em alvos adjacentes (sem treino específico, o disparo explode perto demais), mas causa o maior dano. O **morteiro** troca o alvo único por uma área: atira por cima de obstáculos e da linha de frente, mas não acerta nada perto do atirador e pode atingir aliados.

## Propriedades
- **Alcance N:** a arma ataca alvos a até N quadrados.
- **Alcance mínimo** (escrito "Alcance M a N"): a arma não pode atacar alvos a menos de M quadrados. Com alcance mínimo 2, ela não ataca alvos adjacentes.
- **Linha reta:** só ataca alvos na mesma linha ou coluna do atacante (sem diagonais). A linha de visão segue as regras normais.
- **Recarga:** depois de disparar, a arma fica descarregada. Recarregar custa uma ação de movimento, que também pode ser feita com a ação padrão (sem proficiência, só com a ação padrão). Toda arma começa o combate carregada.
- **Área (diamante 1):** o ataque atinge todas as criaturas num diamante de tamanho 1 centrado num quadrado dentro do alcance, inclusive aliados. Faça um único teste de ataque e compare com a ESQ de cada criatura.
- **Indireto:** o ataque não precisa de linha de visão até o centro da área: o disparo passa por cima de obstáculos e criaturas.
- **Arremessável:** a arma pode ser arremessada contra um alvo a até 3 quadrados. Depois, precisa ser recuperada.
- **Perfura-armadura:** o ataque ignora 2 de DEF do alvo.
- **Não letal:** um inimigo derrotado com a arma fica com 1 PV e *Desmaiado*, em vez de *Morrendo* (veja *0 PV* em [[Pontos de Vida]]). Têm esta propriedade os ataques desarmados, os porretes e os bastões.
- **Foco:** permite conjurar magias com a arma na mão. O bônus de PRE da arma também vale para os testes de magia. Veja *Focos* abaixo.

## Variações
Para criar uma arma nova dentro de uma categoria, use o perfil padrão e faça **no máximo uma troca** de valor equivalente:
- **−1 degrau de dado** (d8 → d6) em troca de **+1 de PRE**, **−1 de CRI** ou **uma propriedade** (Arremessável, Alcance 2, Perfura-armadura).
- **+1 degrau de dado** em troca de **−1 de PRE**.
- **Usar duas mãos** vale **+1 degrau de dado** (já está embutido nas Balanceadas e nos Focos).

Os degraus de dado são: d4 → d6 → d8 → d10 → d12.

## Desarmado
Todo personagem pode atacar desarmado, como uma arma **Simples** (1d4) com a propriedade *Não letal*, ou usar as *Ações de luta* (veja [[Combate]]).

O [[Lutador]] tem regras próprias: ele troca a ação padrão por vários golpes, desarmado ou com armas *Não letais*, e escolhe entre DES e VIG em todos eles. Soqueiras e manoplas não são armas, e sim acessórios de mão (veja [[Itens]]).

## Focos
Focos são as armas dos conjuradores. Além de permitirem conjurar com a arma na mão, focos especiais podem ter uma **magia gravada**: qualquer conjurador proficiente em Focos pode conjurá-la pagando o custo normal em PE, mesmo sem conhecê-la e mesmo que ela seja de outra escola. Só é possível conjurar a magia gravada em um patamar que o personagem já tenha liberado (veja [[Magias]]).

Um foco pode ser usado com uma ou duas mãos. Com duas mãos, ele pode trocar o degrau extra de dado por uma variação, como o cajado de CRI 11 dos exemplos (veja *Variações*). A taxa de crítico do foco vale para a *rolagem de apoio* do [[Arauto]]. Nas magias, só o PRE do foco conta, no teste de magia.

> [!warning] Pendente
> As regras de magias gravadas serão definidas na revisão do sistema de itens.

## Munição
A munição das armas de disparo não é contada em combate. Considere que os atiradores repõem a munição entre as aventuras.

## Materiais
Toda arma é feita de um **material**, que soma um bônus ao DAN. O bônus é igual para todas as armas, e o dado da arma não muda.

| Material | Bônus de DAN | Forjada | Níveis |
| -------- | ------------ | ------- | ------ |
| **Ferro** | — | +1 | 1 a 5 |
| **Aço** | +1d4 | +1d4 + 1 | 6 a 13 |
| **Prata** | +1d8 | +1d8 + 1 | 14 a 20 |

Exemplo: uma espada longa de aço forjada, com VIG 8, tem DAN 1d8 + 1d4 + 5 (4 da metade do VIG e 1 da forja).

- **Níveis:** indicam quando cada material costuma aparecer. Não são um requisito para usar a arma: o mestre decide, como com qualquer tesouro.
- **Só no DAN:** o material nunca entra no teste de ataque.
- **Crítico:** só dobram os dados da arma, incluindo os que os poderes somam. O bônus do material entra uma vez só. Um crítico com a arma do exemplo causa 2d8 + 1d4 + 5.
- **"+1 dado de dano":** quando um poder ou uma habilidade usa essa expressão, é mais um dado da arma, nunca do material.
- **Vários ataques no mesmo turno:** cada ataque soma o bônus do material. A exceção são os golpes do [[Lutador]]: o bônus entra em um golpe por turno.
- **Armas de disparo** usam o material da arma, não o da munição. Arcos, bastões e cajados usam os mesmos nomes: o metal está nos reforços.
- **Desarmado** não tem material.

### Forjar e reforjar
Um ferreiro, ou um personagem com a capacidade *Forja de armas finas* (veja [[Capacidades]]), pode melhorar uma arma de duas formas:
- **Forjar:** a arma recebe o +1 de DAN da coluna *Forjada*. Cada arma só pode ser forjada uma vez em cada material.
- **Reforjar:** a arma é refeita em um material melhor. O metal pode ser comprado ou vir de qualquer arma desse material, que é derretida no processo. A arma mantém a categoria, o dado e a variação, mas perde o +1 da forja anterior e pode ser forjada de novo.

> [!warning] Pendente
> Preço, tempo e CD da forja serão definidos na revisão do sistema de itens, assim como o efeito do material nas magias conjuradas com focos e as armas especiais (como a besta de repetição). Os números dos materiais ainda serão testados em mesa.

## Proficiências por classe
> [!info] Provisório
> As proficiências serão confirmadas na revisão de cada classe.

Todo personagem é proficiente em armas Simples.

| Classe | Categorias |
| ------ | ---------- |
| [[Guerreiro]] | Simples, Leves, Balanceadas, Pesadas, Longas |
| [[Defensor]] | Simples, Leves, Balanceadas |
| [[Ladino]] | Simples, Leves |
| [[Guarda]] | Simples, Arcos, Pólvora |
| [[Jóquei]] | Simples, Leves, Balanceadas, Longas |
| [[Lutador]] | Simples |
| [[Guerreiro Arcano]] | Simples, Leves, Balanceadas (e armas com a propriedade Foco) |
| [[Mago]] e [[Invocador]] | Simples, Focos |
| [[Arauto]] | Simples, Leves, Focos, Arcos |
| [[Artífice]] | Simples, Focos, Arcos, Pólvora |

## Exemplos de armas
Exemplos de como as variações criam armas diferentes dentro das categorias:

| Arma | Categoria | Perfil |
| ---- | --------- | ------ |
| Adaga | Leves | 1d4 · PRE +1 · CRI 11 · 1 mão · Arremessável |
| Espada curta | Leves | 1d6 · PRE +1 · CRI 11 · 1 mão |
| Florete | Leves | 1d4 · PRE +1 · CRI 10 · 1 mão |
| Chicote | Leves | 1d4 · PRE +1 · CRI 11 · 1 mão · Alcance 2 |
| Katana | Leves | 1d8 · PRE +1 · CRI 11 · 2 mãos |
| Espada longa | Balanceadas | 1d8 (1d10 com duas mãos) |
| Cimitarra | Balanceadas | 1d6 (1d8 com duas mãos) · CRI 11 |
| Maça | Balanceadas | 1d6 (1d8 com duas mãos) · Perfura-armadura |
| Machado de guerra | Balanceadas | 1d10 (1d12 com duas mãos) · PRE −1 |
| Montante | Pesadas | 1d12 · PRE −1 · 2 mãos |
| Martelo de guerra | Pesadas | 1d10 · PRE −1 · 2 mãos · Perfura-armadura |
| Lança | Longas | 1d6 · 2 mãos · Alcance 2 |
| Alabarda | Longas | 1d8 · PRE −1 · 2 mãos · Alcance 2 |
| Bastão | Simples | 1d6 · 2 mãos · Não letal |
| Arco | Arcos | 1d6 · Alcance 6 |
| Besta leve | Arcos | 1d10 · Alcance 8 · Recarga |
| Mosquete | Pólvora | 2d6 · Alcance 2 a 10 · Linha reta · Recarga |
| Pistola | Pólvora | 2d4 · 1 mão · Alcance 2 a 6 · Linha reta · Recarga |
| Cajado | Focos | 1d4 · CRI 11 · 2 mãos |

> [!warning] Provisório
> Os números das armas de disparo ainda serão testados em mesa.
