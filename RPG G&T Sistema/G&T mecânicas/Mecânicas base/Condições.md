Tags: #base #condições

Condições são efeitos temporários, positivos ou negativos, que magias, poderes, habilidades raciais e itens aplicam em uma criatura. Elas são de dois tipos, e cada tipo tem a sua tabela na ficha:
- **Bônus e penalidades:** números que somam ou subtraem de um valor, como +2 de DEF.
- **Condições com nome:** efeitos com regras próprias, como *Imobilizado* ou *Cego*.

## Bônus e penalidades
Todo bônus ou penalidade temporário em um destes valores entra nesta tabela, mesmo que o texto do efeito não fale dela. Por exemplo, a magia *Barreira* dá +2 de DEF, e a ação *Defender* dá +5 de DEF, +2 de ESQ e +2 de RES.

| Valor   | Bônus                                                 | Penalidade                                              |
| ------- | ----------------------------------------------------- | ------------------------------------------------------- |
| **DEF** | +X de DEF                                             | −X de DEF                                               |
| **ESQ** | +X de ESQ                                             | −X de ESQ                                               |
| **RES** | +X de RES                                             | −X de RES                                               |
| **PRE** | +X nos testes de ataque e de magia                    | −X nos testes de ataque e de magia                      |
| **DAN** | +X de dano (pode ser um dado, como +1d4)              | −X de dano                                              |
| **MOV** | +X de MOV                                             | MOV ÷ 2 (arredondado para baixo)                        |
| **PV**  | +X/rodada: recupera X PV no início de cada turno dele | −X/rodada: sofre X de dano no início de cada turno dele |

### Regras
1. **Um bônus e uma penalidade por valor.** Cada valor tem no máximo um bônus e uma penalidade ao mesmo tempo, cada um com a sua duração.
2. **Mesmo sinal: fica o maior.** Se um valor que já tem um bônus receber outro, fica o de maior valor, com a duração dele. Se os dois forem iguais, fica a maior duração: é assim que se renova um efeito. Um bônus menor é ignorado. As penalidades seguem a mesma regra. Exemplo: um personagem com +1 de DEF por 3 rodadas recebe +3 de DEF por 1 rodada e fica com +3 por 1 rodada.
3. **Sinais opostos: se compensam.** O bônus e a penalidade de um valor se compensam enquanto os dois durarem, e cada um termina no seu tempo. Exemplo: um personagem com −1 de DEF por 3 rodadas recebe +2 de DEF por 1 rodada. Ele fica com +1 na primeira rodada e com −1 nas 2 rodadas seguintes.
4. **Somam com o resto.** Bônus permanentes (atributos, itens, poderes passivos) e situacionais (flanqueamento, terreno) não entram na tabela e somam normalmente com ela.
5. **Dados.** Para comparar um dado com um número na regra 2, use a média do dado: 1d4 vale 2,5, 1d6 vale 3,5, 1d8 vale 4,5, e assim por diante.
6. **MOV.** Toda penalidade de MOV é ÷ 2. Se houver bônus e penalidade ao mesmo tempo, some o bônus antes de dividir.

### Penalidade de PV
Venenos, sangramentos, queimaduras e pragas são todos a mesma coisa: uma **penalidade de PV** (−X/rodada). O que muda é a duração. Um veneno costuma durar algumas rodadas. Um sangramento costuma durar a **cena** inteira, a menos que alguém cuide dele (veja *Como ajudar* em [[Pontos de Vida]]).

### Na ficha
| Valor | Bônus | Duração | Penalidade | Duração |
| ----- | ----- | ------- | ---------- | ------- |
| DEF | +2 | 1 rodada | −1 | 3 rodadas |
| PRE | +1 | 1 rodada | −2 (Aura de Terror) | 2 rodadas |
| MOV | | | ÷ 2 | 2 rodadas |
| PV | | | −1d6/rodada | cena |

A duração pode ser em rodadas ou um evento. ***Cena*** quer dizer até o fim da cena, e serve para qualquer bônus ou penalidade. Outros eventos: *concentração*, *até o próximo ataque*, *enquanto estiver montado* ou *Fúria*.

## Condições com nome
São efeitos com regras que não são números. Na ficha, ficam numa tabela própria, só com o nome e a duração:

| Condição | Duração |
| -------- | ------- |
| Amedrontado | 2 rodadas |
| Imobilizado | 1 rodada |

Reaplicar uma condição com nome que já está ativa não soma nada: fica a maior duração.

O *Morrendo* tem um espaço próprio na ficha, com duas partes:
- **uma bolinha**, marcada enquanto ele estiver ativo e desmarcada quando o personagem é salvo;
- **uma barra de 3 partes**, a contagem até a morte, que só zera no fim da cena.

Fora o *Morrendo*, condições com nome não têm números. Se um efeito também dá um bônus ou uma penalidade (por exemplo, a magia *Cegueira* deixa o alvo *Cego* e com −2 de PRE), o número está escrito no próprio efeito e vai para a tabela de bônus e penalidades. Os dois contam como efeitos separados: remover um não remove o outro.

### Positivas
- **Invisível:** não pode ser alvo de ataques nem de magias de alvo único, exceto de criaturas adjacentes, e é ignorado na regra do aliado mais próximo (veja [[Combate]]).
- **Voando:** ignora terreno difícil, buracos e obstáculos baixos.
- **Purificado:** não pode receber novas penalidades nem novas condições negativas.

### Negativas
- **Imobilizado:** não pode se deslocar.
- **Atordoado:** perde a ação padrão do próximo turno. Só quem já está lento pode ficar Atordoado (veja *Como atordoar*, abaixo).
- **Adormecido:** não age e não pode se deslocar. Termina se sofrer dano.
- **Amedrontado:** não pode terminar o movimento mais perto da origem do medo.
- **Cego:** só pode atacar alvos adjacentes.
- **Silenciado:** não pode conjurar magias.
- **Irresponsivo:** não pode usar reações, nem mesmo o ataque de oportunidade.
- **Confuso:** no turno dele, o mestre escolhe o alvo dos ataques dele, que pode ser um aliado.
- **Enfeitiçado:** vê quem o enfeitiçou como um amigo e não o ataca. Termina se for atacado por ele ou pelos aliados dele.
- **Dominado:** quem o dominou decide as ações dele. Termina se sofrer dano.
- **Provocado:** no turno dele, só pode atacar quem o provocou, com armas ou magias. Se não conseguir, não ataca ninguém. Um ataque em área pode atingir outros, desde que também atinja quem o provocou. Reações, como o ataque de oportunidade, continuam valendo contra qualquer um.
- **Caído:** precisa gastar a ação de movimento para se levantar. Ataques corpo a corpo contra ele recebem +2 no teste de ataque.
- **Espremido:** dividindo um quadrado com outro personagem (veja [[Combate]]).
- **Desmaiado:** não age nem reage, perde a concentração e é ignorado na regra do aliado mais próximo. Dura até o fim da cena (veja *0 PV* em [[Pontos de Vida]]).
- **Morrendo:** está com 0 PV ou menos. Quando a contagem chega a 3, morre (veja *0 PV* em [[Pontos de Vida]]).

### Como atordoar
Todo efeito que atordoa tem dois passos, e ele mesmo faz os dois. Quando ele atinge uma criatura:
1. **Se ela não estava lenta quando este turno começou,** ela fica **lenta**: MOV ÷ 2 por 2 rodadas.
2. **Se ela já estava lenta quando este turno começou,** ela fica *Atordoada*.

Ou seja, quem atordoa não depende de ninguém: basta acertar o mesmo alvo em dois turnos seguidos. Outros efeitos que dão MOV ÷ 2, como o gelo do [[Mago]] ou a magia *Lentidão*, servem de atalho. Eles contam como o primeiro passo, e o efeito que atordoa já começa no segundo.

- **Sem acumular:** quem já está *Atordoado* não pode ser atordoado de novo.
- **Recomeço:** quando o atordoamento termina, a lentidão termina junto, e é preciso recomeçar do primeiro passo.
- **Lentidão curta:** uma lentidão de 1 rodada não serve de atalho, porque acaba assim que o turno seguinte começa.

Exemplo, sozinho: o Guerreiro acerta um ogro com *Golpe de Mestre*, e o ogro fica lento. No turno seguinte, ele acerta outro *Golpe de Mestre*, e o ogro fica Atordoado.

Exemplo, em dupla: o Mago congela o ogro em um turno. No turno seguinte, um único *Golpe de Mestre* do Guerreiro já deixa o ogro Atordoado.

## Duração e remoção
- **Duração:** as durações contam como nas [[Magias]]: "N rodadas" vão até o início do N-ésimo turno seguinte do lado de quem aplicou o efeito. Algumas durações são um evento (como "até o próximo ataque") e acabam quando ele acontece. Os efeitos de uma magia de concentração acabam junto com a concentração.
- **Remoção:** um efeito termina quando a duração acaba, quando o evento indicado acontece ou quando é removido por outro efeito (como a magia *Purificar*).

## O que não é condição
- **PV temporários:** são um recurso. Também não se somam: fica o maior valor (veja [[Pontos de Vida]]).
- **Concentração:** é um estado do conjurador, não uma condição.
