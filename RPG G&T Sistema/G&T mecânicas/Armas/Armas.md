Tags: #armas #combate 

# Armas
As armas de G&T são divididas em **categorias** (arquétipos). Cada categoria tem um perfil padrão: o atributo usado no teste, os dados de dano, a precisão, a taxa de crítico, as mãos e as propriedades. Cada arma específica pertence a uma categoria e usa o perfil dela, com no máximo uma variação (veja *Variações*).

As classes são proficientes em categorias, não em armas específicas.

## Como uma arma funciona
- **Teste de ataque:** 1d12 + dado do atributo da categoria + PRE (veja [[Status]]). O PRE soma AST ÷ 3 e o bônus da arma.
- **Dano:** dados da arma + DAN (VIG ÷ 2) + outros bônus, menos a DEF do alvo. Armas com a propriedade *Sem DAN* não somam o DAN.
- **Taxa de crítico (CRI):** valor mínimo no d12 natural para o ataque ser um crítico (nunca abaixo de 10). No crítico, a quantidade de dados de dano é dobrada. Veja [[Combate]].
- **Alcance:** em quadrados. Armas corpo a corpo têm alcance 1, a menos que a propriedade diga outra coisa.
- **Sem proficiência:** qualquer personagem pode usar uma arma de categoria em que não é proficiente, com −2 no teste de ataque. Em armas com Recarga, ele também só pode recarregar com a ação padrão.

## Categorias
| Categoria | Exemplos | Teste | Dano | PRE | CRI | Mãos | Propriedades |
| --------- | -------- | ----- | ---- | --- | --- | ---- | ------------ |
| **Simples** | Faca, porrete, tocha, ferramentas, desarmado | DES ou VIG | 1d4 | 0 | 12 | 1 | Qualquer personagem é proficiente |
| **Punhos** | Soqueira, manopla, faixas | DES ou VIG | 1d4 | +1 | 12 | 2 (um par) | Não letal. Só o [[Lutador]] é proficiente |
| **Leves** | Adaga, espada curta, florete, sabre leve | DES | 1d6 | +1 | 11 | 1 | — |
| **Balanceadas** | Espada, cimitarra, maça, machado de guerra, katana | DES ou VIG | 1d8 (1d10 com duas mãos) | 0 | 12 | 1 ou 2 | — |
| **Pesadas** | Montante, machado grande, martelo de guerra | VIG | 1d12 | −1 | 12 | 2 | — |
| **Longas** | Lança, alabarda, glaive | DES ou VIG | 1d6 | 0 | 12 | 2 | Alcance 2 |
| **Arcos** | Arco curto, arco longo, funda | DES | 1d8 | 0 | 12 | 2 | Alcance 6 |
| **Bestas** | Besta leve, besta pesada | DES | 1d12 | 0 | 12 | 2 | Alcance 8 · Recarga · Sem DAN |
| **Pólvora** | Mosquete, bacamarte, pistola | DES | 2d8 | 0 | 12 | 2 | Alcance 2 a 10 · Linha reta · Recarga · Sem DAN |
| **Morteiros** | Morteiro, trabuco, lança-granadas | DES | 1d8 | 0 | 12 | 2 | Alcance 4 a 10 · Área (diamante 1) · Indireto · Recarga · Sem DAN |
| **Focos** | Cajado, varinha, orbe, tomo | VIG (corpo a corpo) | 1d4 (1d6 com duas mãos) | 0 | 12 | 1 ou 2 | Foco |

**As armas de disparo formam uma escala:** quanto menos flexível, mais dano. O **arco** atira em qualquer direção, inclusive em alvos adjacentes, e não precisa recarregar. A **besta** também, mas precisa recarregar. A **arma de fogo** precisa recarregar, só atira em linha reta e não atira em alvos adjacentes (sem treino específico, o disparo explode perto demais), mas causa o maior dano. O **morteiro** troca o alvo único por uma área: atira por cima de obstáculos e da linha de frente, mas não acerta nada perto do atirador e pode atingir aliados. Bestas, armas de fogo e morteiros são mecânicos: não dependem da força do atirador (não somam DAN).

## Propriedades
- **Alcance N:** a arma ataca alvos a até N quadrados.
- **Alcance mínimo** (escrito "Alcance M a N"): a arma não pode atacar alvos a menos de M quadrados. Com alcance mínimo 2, ela não ataca alvos adjacentes.
- **Linha reta:** só ataca alvos na mesma linha ou coluna do atacante (sem diagonais). A linha de visão segue as regras normais.
- **Recarga:** depois de disparar, a arma fica descarregada. Recarregar custa uma ação de movimento, que também pode ser feita com a ação padrão (sem proficiência, só com a ação padrão). Toda arma começa o combate carregada.
- **Sem DAN:** o dano não soma o DAN do atacante.
- **Área (diamante 1):** o ataque atinge todas as criaturas num diamante de tamanho 1 centrado num quadrado dentro do alcance, inclusive aliados. Faça um único teste de ataque e compare com a ESQ de cada criatura.
- **Indireto:** o ataque não precisa de linha de visão até o centro da área: o disparo passa por cima de obstáculos e criaturas.
- **Arremessável:** a arma pode ser arremessada contra um alvo a até 3 quadrados. Depois, precisa ser recuperada.
- **Perfura-armadura:** o ataque ignora 2 de DEF do alvo.
- **Não letal:** um inimigo derrotado com a arma fica com 1 PV e *Desmaiado*, em vez de *Morrendo* (veja *0 PV* em [[Pontos de Vida]]). Têm esta propriedade os ataques desarmados, os Punhos, os porretes e os bastões.
- **Foco:** permite conjurar magias com a arma na mão. O bônus de PRE da arma também vale para os testes de magia. Veja *Focos* abaixo.

## Variações
Para criar uma arma nova dentro de uma categoria, use o perfil padrão e faça **no máximo uma troca** de valor equivalente:
- **−1 degrau de dado** (d8 → d6) em troca de **+1 de PRE**, **−1 de CRI** ou **uma propriedade** (Arremessável, Alcance 2, Perfura-armadura).
- **+1 degrau de dado** em troca de **−1 de PRE**.
- **Usar duas mãos** vale **+1 degrau de dado** (já está embutido nas Balanceadas e nos Focos).

Os degraus de dado são: d4 → d6 → d8 → d10 → d12.

## Desarmado
Todo personagem pode atacar desarmado, como uma arma **Simples** (1d4) com a propriedade *Não letal*, ou usar as *Ações de luta* (veja [[Combate]]).

O [[Lutador]] tem regras próprias: ele troca a ação padrão por vários golpes, desarmado, com Punhos ou com outras armas *Não letais*.

> [!warning] Pendente
> Os itens da categoria Punhos e as variações deles serão definidos junto com a progressão das armas. As trocas de *Variações* ainda não valem para eles.

## Focos
Focos são as armas dos conjuradores. Além de permitirem conjurar com a arma na mão, focos especiais podem ter uma **magia gravada**: qualquer conjurador proficiente em Focos pode conjurá-la pagando o custo normal em PE, mesmo sem conhecê-la e mesmo que ela seja de outra escola. Só é possível conjurar a magia gravada em um patamar que o personagem já tenha liberado (veja [[Magias]]).

Um foco pode ser usado com uma ou duas mãos. Com duas mãos, ele pode trocar o degrau extra de dado por uma variação, como o cajado de CRI 11 dos exemplos (veja *Variações*). A taxa de crítico do foco vale para a *rolagem de apoio* do [[Arauto]]. Nas magias, só o PRE do foco conta, no teste de magia.

> [!warning] Pendente
> As regras de magias gravadas serão definidas junto com a progressão das armas.

## Munição
A munição de arcos, bestas, armas de fogo e morteiros não é contada em combate. Considere que os atiradores repõem a munição entre as aventuras.

## Progressão
> [!warning] Pendente
> A progressão das armas (qualidade, melhorias, armas especiais como a besta de repetição) ainda será definida.

## Proficiências por classe
> [!info] Provisório
> As proficiências serão confirmadas na revisão de cada classe.

Todo personagem é proficiente em armas Simples. A proficiência em Arcos vale também para Bestas, e a de Pólvora vale também para Morteiros.

| Classe | Categorias |
| ------ | ---------- |
| [[Guerreiro]] | Simples, Leves, Balanceadas, Pesadas, Longas |
| [[Defensor]] | Simples, Leves, Balanceadas |
| [[Ladino]] | Simples, Leves |
| [[Guarda]] | Simples, Arcos (inclui Bestas), Pólvora (inclui Morteiros) |
| [[Jóquei]] | Simples, Balanceadas, Longas |
| [[Lutador]] | Simples, Punhos |
| [[Guerreiro Arcano]] | Simples, Leves, Balanceadas (e armas com a propriedade Foco) |
| [[Mago]] e [[Invocador]] | Simples, Focos |
| [[Arauto]] | Simples, Leves, Focos, Arcos (inclui Bestas) |
| [[Artífice]] | Simples, Focos, Bestas, Pólvora (inclui Morteiros) |

## Exemplos de armas
Exemplos de como as variações criam armas diferentes dentro das categorias:

| Arma | Categoria | Perfil |
| ---- | --------- | ------ |
| Adaga | Leves | 1d4 · PRE +1 · CRI 11 · 1 mão · Arremessável |
| Espada curta | Leves | 1d6 · PRE +1 · CRI 11 · 1 mão |
| Florete | Leves | 1d4 · PRE +1 · CRI 10 · 1 mão |
| Chicote | Leves | 1d4 · PRE +1 · CRI 11 · 1 mão · Alcance 2 |
| Espada longa | Balanceadas | 1d8 (1d10 com duas mãos) |
| Cimitarra | Balanceadas | 1d6 (1d8 com duas mãos) · CRI 11 |
| Maça | Balanceadas | 1d6 (1d8 com duas mãos) · Perfura-armadura |
| Machado de guerra | Balanceadas | 1d10 (1d12 com duas mãos) · PRE −1 |
| Katana | Balanceadas | 1d8 · CRI 11 · 2 mãos |
| Montante | Pesadas | 1d12 · PRE −1 · 2 mãos |
| Martelo de guerra | Pesadas | 1d10 · PRE −1 · 2 mãos · Perfura-armadura |
| Lança | Longas | 1d6 · 2 mãos · Alcance 2 |
| Alabarda | Longas | 1d8 · PRE −1 · 2 mãos · Alcance 2 |
| Bastão | Simples | 1d6 · 2 mãos · Não letal |
| Soqueira | Punhos | 1d4 · PRE +1 · Não letal |
| Arco | Arcos | 1d8 · Alcance 6 |
| Besta leve | Bestas | 1d12 · Alcance 8 · Recarga · Sem DAN |
| Mosquete | Pólvora | 2d8 · Alcance 2 a 10 · Linha reta · Recarga · Sem DAN |
| Pistola | Pólvora | 2d6 · 1 mão · Alcance 2 a 6 · Linha reta · Recarga · Sem DAN |
| Cajado | Focos | 1d4 · CRI 11 · 2 mãos |

> [!warning] Provisório
> Os números das armas de disparo ainda serão testados em mesa.
