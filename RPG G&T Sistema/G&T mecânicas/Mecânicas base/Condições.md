Tags: #base #condições

Condições são efeitos temporários, positivos ou negativos, que magias, poderes, habilidades raciais e itens aplicam em uma criatura. Elas são de dois tipos, e os dois já vêm impressos na ficha:
- **Bônus e penalidades:** números que somam ou subtraem de um valor, como +2 de DEF.
- **Condições com nome:** efeitos com uma regra própria, como *Imobilizado*. São só 7.

## Bônus e penalidades
Todo bônus ou penalidade temporário em um destes valores entra nesta tabela, mesmo que o texto do efeito não fale dela. Por exemplo, a magia *Barreira* dá +2 de DEF, e a ação *Defender* dá +5 de DEF, +2 de ESQ e +2 de RES.

| Valor   | Bônus                                                 | Penalidade                                              |
| ------- | ----------------------------------------------------- | ------------------------------------------------------- |
| **DEF** | +X de DEF                                             | −X de DEF                                               |
| **ESQ** | +X de ESQ                                             | −X de ESQ                                               |
| **RES** | +X de RES                                             | −X de RES                                               |
| **PRE** | +X nos testes de ataque e de magia                    | −X nos testes de ataque e de magia                      |
| **DAN** | +X de dano (pode ser um dado, como +1d4)              | −X de dano                                              |
| **MOV** | +X de MOV                                             | MOV ÷ 2 (arredondado para baixo) ou −X de MOV           |
| **PV**  | +X/rodada: recupera X PV no início de cada turno dele | −X/rodada: sofre X de dano no início de cada turno dele |

### Regras
1. **Um bônus e uma penalidade por valor.** Cada valor tem no máximo um bônus e uma penalidade ao mesmo tempo, cada um com a sua duração.
2. **Mesmo sinal: fica o maior.** Se um valor que já tem um bônus receber outro, fica o de maior valor, com a duração dele. Se os dois forem iguais, fica a maior duração: é assim que se renova um efeito. Um bônus menor é ignorado. As penalidades seguem a mesma regra. Exemplo: um personagem com +1 de DEF por 3 rodadas recebe +3 de DEF por 1 rodada e fica com +3 por 1 rodada.
3. **Sinais opostos: se compensam.** O bônus e a penalidade de um valor se compensam enquanto os dois durarem, e cada um termina no seu tempo. Exemplo: um personagem com −1 de DEF por 3 rodadas recebe +2 de DEF por 1 rodada. Ele fica com +1 na primeira rodada e com −1 nas 2 rodadas seguintes.
4. **Somam com o resto.** Bônus permanentes (atributos, itens, poderes passivos) e situacionais (flanqueamento, terreno) não entram na tabela e somam normalmente com ela.
5. **Dados.** Para comparar um dado com um número na regra 2, use a média do dado: 1d4 vale 2,5, 1d6 vale 3,5, 1d8 vale 4,5, e assim por diante.
6. **MOV.** Quase toda penalidade de MOV é ÷ 2. A única fixa é a do *Elixir da tartaruga* (−1 de MOV, veja [[Consumíveis]]), e se as duas valerem ao mesmo tempo, fica só a ÷ 2. Se também houver um bônus, some o bônus antes de dividir.

### Penalidade de PV
Venenos, sangramentos, queimaduras e pragas são todos a mesma coisa: uma **penalidade de PV** (−X/rodada). O que muda é a duração. Um veneno costuma durar algumas rodadas. Um sangramento costuma durar a **cena** inteira, a menos que alguém cuide dele (veja *Como ajudar* em [[Pontos de Vida]]).

## Condições com nome
Cada uma é uma regra só, curta o bastante para caber na ficha:

| Condição | O que faz |
| -------- | --------- |
| **Imobilizado** | Não pode se deslocar. |
| **Caído** | Precisa gastar a ação de movimento para se levantar. Ataques corpo a corpo contra ele recebem +2 no teste de ataque. |
| **Atordoado** | Perde a próxima ação padrão. |
| **Amedrontado** | Não pode atacar quem o amedrontou. |
| **Provocado** | Só pode atacar quem o provocou. |
| **Silenciado** | Não pode conjurar magias. |
| **Invisível** | Só quem está adjacente pode mirar nele. |

*Invisível* é a única positiva. As outras são **condições negativas**.

### Detalhes
- **Sem números.** Se um efeito também dá um bônus ou uma penalidade, o número está escrito no próprio efeito e vai para a outra tabela. São dois efeitos separados: remover um não remove o outro.
- **Repetir não soma.** Se a condição já está ativa, fica a maior duração.
- **Atordoado** termina assim que a ação padrão é perdida. O personagem ainda pode se deslocar e usar reações.
- **Amedrontado** e **Provocado** valem para armas, poderes e magias. Um ataque em área também conta: um *Provocado* pode atingir outros, desde que também atinja quem o provocou, e um *Amedrontado* não pode incluir na área quem o amedrontou. Reações, como o ataque de oportunidade, continuam valendo contra qualquer um.
- **Invisível** não protege de ataques em área. Ele também não conta como o aliado mais próximo, a menos que esteja adjacente (veja *Controlando Inimigos* em [[Combate]]).
- **Ninguém trava uma luta.** Nenhum efeito tira o ataque do último inimigo que ainda pode atacar, nem protege o último aliado que ainda pode ser atacado. Por isso um chefe sozinho não fica *Atordoado* (veja *A luta continua* em [[Combate]]).

### Desmaiado e Morrendo
Os dois ficam ao lado dos PV na ficha, e não junto com as outras. As regras estão em *0 PV*, em [[Pontos de Vida]].
- **Desmaiado:** não age, não reage e não conta como o aliado mais próximo.
- **Morrendo:** está com 0 PV ou menos. Quando a contagem chega a 3, morre.

### Efeitos sem nome
Um efeito que só existe em uma magia ou em um poder não precisa de um nome aqui: o texto dele já explica tudo. É o caso das magias *Cegueira*, *Dominar*, *Enfeitiçar* e *Padrão Hipnótico*. Na ficha, escreva o efeito em **Outras**: "Hipnotizado, 2 rodadas".

Ao criar um poder, só dê nome a uma condição nova se ela aparecer em **3 lugares ou mais**.

## Na ficha
Tudo já vem impresso. Durante o jogo, basta marcar e escrever a duração.

**Bônus e penalidades.** Uma linha para cada um dos 7 valores.

| Valor | Bônus | Duração | Penalidade | Duração |
| ----- | ----- | ------- | ---------- | ------- |
| DEF | +2 | 1 rodada | −1 | 3 rodadas |
| ESQ | | | | |
| RES | | | | |
| PRE | +1 | 1 rodada | | |
| DAN | | | | |
| MOV | +1 | concentração | | |
| PV | | | −1d6/rodada | cena |

**Condições.** As 7 com nome. *Amedrontado* e *Provocado* têm uma linha para você escrever quem causou a condição.

| | Condição | Por quem | Duração |
| - | -------- | -------- | ------- |
| ○ | Imobilizado | | |
| ○ | Caído | | |
| ○ | Atordoado | | |
| ○ | Amedrontado | _________ | |
| ● | Provocado | Escudeira | 1 rodada |
| ○ | Silenciado | | |
| ○ | Invisível | | |

**Outras.** Linhas em branco para os efeitos sem nome, que aparecem pouco.

| Efeito | Duração |
| ------ | ------- |
| Hipnotizado | 2 rodadas |
| | |

**Ao lado do MOV.** Uma bolinha para quem está voando, com a duração (veja *Voar* em [[Tabuleiro]]).

| MOV | Voador | Duração |
| --- | ------ | ------- |
| 4 | ● | concentração |

**Ao lado dos PE.** Duas linhas para as magias de concentração e uma linha **livre**. A segunda concentração só serve para quem tem o poder *Mente Dividida* (veja [[Mago]]). A linha livre é da magia que se sustenta sozinha, com *Permanência*, e é a única com um espaço para escrever quantas rodadas restam.

**Ao lado dos PV.** Uma bolinha para *Desmaiado* e três para a contagem do *Morrendo*, que só zera no fim da cena. Não é preciso marcar o *Morrendo* em si, porque ele é ter 0 PV ou menos.

## Duração e remoção
- **Duração:** as durações contam como nas [[Magias]]: "N rodadas" vão até o início do N-ésimo turno seguinte do lado de quem aplicou o efeito. Algumas durações são um evento e acabam quando ele acontece: *concentração*, *até o próximo ataque*, *enquanto estiver montado*, *Fúria*. ***Cena*** quer dizer até o fim da cena.
- **Remoção:** um efeito termina quando a duração acaba, quando o evento indicado acontece ou quando é removido por outro efeito (como a magia *Purificar*).

## O que não é condição
- **PV temporários:** são um recurso. Também não se somam: fica o maior valor (veja [[Pontos de Vida]]).
- **Concentração:** é um estado do conjurador.
- **Voar:** é um tipo de movimento (veja [[Tabuleiro]]).
- **Terreno e flanqueamento:** dependem de onde o personagem está, e não duram.
