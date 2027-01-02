Tags: #base #combate #tabuleiro

# Tabuleiro
A primeira lei do combate do G&T é: **o Tabuleiro é Sagrado**. Toda cena de combate usa o tabuleiro e as regras rígidas desta página: onde cada um fica, até onde alcança, o que o terreno faz e para que lado cada um olha. Os turnos, as ações e os ataques estão em [[Combate]].

## Montando o tabuleiro
O tabuleiro é uma área dividida em quadrados. Cada quadrado tem 1,5 m de lado, ou 2,25 m² (entendeu por que é melhor contar em quadrados do que em metros?).

Com um lápis e um papel você já faz um, e não precisa de cores: dá para se virar só com símbolos. Algumas formas melhores:
- **Papel quadriculado:** você não precisa tomar cuidado para não apagar as linhas. Mas papel é frágil: depois de apagar várias vezes, é provável que rasgue.
- **Quadro branco:** dá para desenhar e apagar infinitas vezes. Um só vai servir para sempre (talvez não dê para dizer o mesmo das canetas (^^” ).
- **Tabuleiro próprio de RPG:** o mais caro, porém o melhor. Você desenha nele como no quadro branco, as linhas não somem, e alguns têm a imagem de um campo ou de um piso. É o que mais recomendamos, mas não é preciso gastar um tostão se não quiser.
- **Planilha digital:** a mais fácil em uma sessão on-line, no computador. Permite mudanças rápidas, com símbolos e cores.

Os desenhos desta página foram feitos em uma planilha, com estas cores:

| Cor | Significado |
| --- | ----------- |
| Branco | dentro do tabuleiro |
| Cinza | fora do tabuleiro, ou um obstáculo |
| Verde | jogador |
| Vermelho | inimigo |
| Azul | alcance |
| Amarelo | área de efeito |
| Laranja | inimigo dentro de uma área de efeito |

#### Dentro e fora
Só valem os quadrados de dentro do tabuleiro. Como quase sempre sobram quadrados, pinte ou risque os que ficam de fora. Para paredes, marque um X.

![[tabuleiro_dentro_e_fora.png|360]]

O mestre avisa antes da batalha o que acontece com quem tenta sair: em uma arena fechada é impossível, e em um campo aberto pode contar como fugir. Dá até para misturar os dois, como em um corredor.

#### Quem está no tabuleiro
- **Dois lados:** os aliados e os inimigos (veja *Termos de combate* em [[Combate]]). Quem está na cena, mas não participa, não aparece no tabuleiro. A exceção é alguém que precisa ser protegido, como em uma missão de escolta.
- **Um por quadrado:** cada criatura ocupa um quadrado. As grandes ocupam mais: 2x2, 3x3 ou até mais do que isso. Para dois no mesmo quadrado, veja *Dividindo um quadrado*.
- **Direção:** todo personagem olha para um dos quatro lados, e uma seta mostra qual (veja *Direção e flanqueamento*).
- **Quem é quem:** seja criativo! Uma letra, um número ou uma forma em cada quadrado já resolve. Para uma criatura grande, repita o símbolo em cada quadrado ou faça uma seta grande.

![[tabuleiro_personagens.png|360]]

Se quiser regras diferentes, como olhar na diagonal ou ter olhos nas costas, veja os [[Expansões|suplementos]]. Para um jogo mais simples e fluido, siga as regras base.

## Distância
Tudo se mede em quadrados, andando de 1 em 1 e **sem diagonais**.

![[distancia.png|360]]

Os números são a distância até o ponto (4, d), ou seja, linha 4 e coluna D. Repare no desenho que eles formam: um **diamante**. Um "diamante de tamanho 3" são todos os quadrados a até 3 de distância do centro. É assim que medimos o seu MOV, o alcance dos ataques e muitas das áreas.

Os quadrados a 1 de distância são os **adjacentes**, um diamante de tamanho 1:

![[distancia_adjacentes.png|360]]

Para quem gosta de matemática, essa é a distância de Manhattan: some as diferenças entre as coordenadas. De (4, d) até (7, e), são 3 + 1 = 4.

#### Andando
O MOV é quantos quadrados você anda em um deslocamento. Se algo estiver no caminho, você precisa contornar, e o diamante fica torto. Com MOV 4, este jogador não alcança (4, g) nem (5, g):

![[movimento_com_parede.png|360]]

- **Aliados** não atrapalham: você passa pelo quadrado deles.
- **Inimigos** precisam ser contornados.
- **Para parar,** o quadrado precisa estar vazio.

#### Criaturas grandes
Para medir a distância até uma criatura que ocupa mais de um quadrado, conte até o quadrado dela que estiver mais perto. Aqui, o inimigo está a 3 quadrados:

![[distancia_criatura_grande.png|360]]

O alcance dela conta a partir de qualquer um dos quadrados que ela ocupa. Com alcance 1, este inimigo atinge todos os quadrados azuis:

![[alcance_criatura_grande.png|360]]

#### Linha de visão
Um buraco ou um problema no chão impede você de andar, mas não de atacar:

![[visao_buraco.png|360]]

Já uma parede, ou outro obstáculo que tape a visão, bloqueia o ataque. Para saber se ela atrapalha, trace uma linha do centro do seu quadrado até o centro do quadrado do alvo, no olho ou com uma régua. Aqui, a linha não toca o obstáculo, e o ataque é possível:

![[visao_livre.png|360]]

Aqui, ela acerta o obstáculo, e o ataque não é possível:

![[visao_bloqueada.png|360]]

Se a linha pegar só de raspão, ou só encostar em uma ponta, **o ataque é permitido normalmente**, sem penalidade e sem rolar nada. Vale para os dois lados:

![[visao_de_raspao.png|360]]

![[visao_na_ponta.png|360]]

Raramente um obstáculo ocupa o quadrado inteiro, então considere que o personagem se inclinou um pouco. Na dúvida, o mestre decide, de preferência a favor de quem ataca.

- **Magias em área** podem ser conjuradas mesmo através de paredes, menos uma linha que sai de você (veja *Áreas de efeito*). As de alvo único precisam da linha de visão.
- **Quem está escondido atrás de uma parede** não é visto. A ação *Investigar* pode descobrir se há alguém lá.

## Áreas de efeito
Alguns ataques e magias atingem uma área, e não um alvo só. O texto deles diz qual:
- **Diamante de tamanho N:** todos os quadrados a até N de distância do centro.
- **Quadrado NxN:** um bloco de N quadrados de largura por N de comprimento.
- **Linha N:** N quadrados em linha reta, na horizontal ou na vertical.

Este é um diamante de tamanho 1. O ponto marca o centro:

![[area_diamante_1.png|150]]

Este é um quadrado 3x3. O centro dele também é o quadrado do meio:

![[area_quadrado_3x3.png|150]]

Uma área 2x2 não tem um quadrado bem no meio. Por isso, você escolhe qual dos quatro é o centro:

![[area_quadrado_2x2.png|560]]

Em uma área 4x4 é parecido: o centro é um dos quatro quadrados do meio, à sua escolha:

![[area_quadrado_4x4.png|560]]

A linha pode aparecer de dois jeitos. Se o texto não disser o alcance, ou disser *Pessoal*, ela sai de você, começando em um quadrado adjacente. É o caso do *Relâmpago*, uma linha de 6 quadrados:

![[area_linha_do_personagem.png|360]]

Uma parede interrompe essa linha, e quem está atrás dela não é atingido:

![[area_linha_e_parede.png|360]]

Se o texto disser o alcance, você escolhe onde fica o centro, como nas outras áreas, e se a linha fica na horizontal ou na vertical. É o caso da *Muralha de Fogo*, uma linha de 5 quadrados que pode pegar vários inimigos lado a lado:

![[area_linha_com_centro.png|360]]

**Você escolhe onde fica o centro, dentro do seu alcance.** Por exemplo, este jogador vai conjurar uma magia de alcance 2, com um diamante de tamanho 1. O centro pode ficar em qualquer quadrado azul:

![[area_centro_no_alcance.png|360]]

O resto da área pode passar do alcance. Aqui, o centro está a 2 quadrados, e a área atinge o inimigo:

![[area_alem_do_alcance.png|360]]

- **Você** nunca é atingido pela sua própria magia, mas os seus aliados são.
- **O centro** fica em um quadrado vazio ou em outro personagem. Ele só fica em você quando a magia diz que a área é ao seu redor.
- **Criaturas grandes:** uma área atinge cada criatura uma vez só, mesmo que pegue vários quadrados dela.
- **Obstáculos:** um obstáculo baixo ou um defeito no chão não impede o centro de ficar ali. Uma parede ou um buraco, normalmente sim. O mestre decide.
- **Um teste só:** role uma vez e compare com a ESQ ou a RES de cada um que estiver na área. Role o dano uma vez e aplique a todos os que foram acertados, descontando a DEF de cada um se o dano for físico.

## Terrenos
Cada quadrado do mapa pode ter um tipo de terreno. O mestre marca os tipos (com cores ou símbolos) antes do combate.

| Terreno | Exemplos | Efeito |
| ------- | -------- | ------ |
| **Normal** | Chão, estrada, piso | Nenhum. |
| **Difícil** | Lama, neve, escombros, água rasa, gelo | Entrar no quadrado custa **2 quadrados** de movimento. |
| **Mata** | Floresta, ruínas, vegetação alta | Conta como terreno difícil, e quem está nele recebe +1 de ESQ. |
| **Elevação** | Colina, muralha, telhado | Ataques à distância feitos de um quadrado de elevação recebem +1 de alcance e +1 no teste de ataque contra alvos que estejam mais baixos. |
| **Fortificação** | Forte, trincheira, barricada | Quem está nele recebe +2 de DEF. |
| **Perigoso** | Fogo, espinhos, lava | Quem entra no quadrado ou começa o próprio turno nele sofre 1d6 de dano (ou mais, a critério do mestre). Dano de terreno não é reduzido por DEF. |
| **Intransponível** | Água funda, abismo, parede | Não pode ser atravessado. Água funda pode ser atravessada nadando, e abismos, voando. |

- **Bônus de terreno** são situacionais, como o flanqueamento, e somam normalmente com os da ficha (veja [[Condições]]).
- **Terrenos combinados:** um quadrado pode ter dois tipos, como mata sobre uma colina. Os dois efeitos se aplicam.
- **Ataques e visão:** Difícil, Mata e Perigoso não bloqueiam ataques nem linha de visão.
- **Terreno homogêneo:** quando um terreno cobre o mapa inteiro (uma batalha no meio de uma floresta, no alto de um monte, dentro de um forte), ele conta como **Normal**, porque valeria igualmente para todos. Só recebem um tipo os quadrados que se destacam: uma clareira, um rochedo, uma trincheira.

#### Voar
Quem voa:
- ignora o custo de movimento de Difícil e Mata, mas não recebe o +1 de ESQ da Mata;
- ignora o dano do chão Perigoso;
- passa por cima de buracos, abismos e obstáculos baixos;
- não pode ficar *Caído*.

Algumas criaturas voam sempre. Um personagem só voa com a magia *Voo* ou enquanto monta uma criatura que voa. Na ficha, marque a bolinha **voador**, ao lado do MOV, e escreva a duração.

## Empurrões e quedas
Alguns ataques, poderes e magias empurram o alvo de 1 a 3 quadrados, em linha reta. Se o texto não disser a direção, é para longe de quem empurrou. Se o alvo estiver em uma diagonal perfeita, quem empurrou escolhe um dos dois lados. Ser empurrado não provoca ataques de oportunidade.
- **Colisão:** se houver um obstáculo ou outra criatura no caminho, o alvo para antes e sofre 1d6 de dano para cada quadrado que ainda faltava andar. A criatura em que ele bateu sofre o mesmo dano.
- **Queda:** quem cai sofre 1d6 de dano para cada quadrado de altura e fica *Caído*.
- **Abismo:** quem é empurrado para um abismo consegue se segurar na borda. Ele para no último quadrado firme, fica *Caído* e sofre 2d6 de dano. Se for empurrado para o abismo outra vez enquanto ainda estiver *Caído*, cai de vez e está fora da luta.

Todos esses danos são físicos: a DEF de quem os sofre reduz normalmente.

Exemplo: o Defensor empurra um orc 3 quadrados, mas há uma parede depois do primeiro. O orc anda 1 quadrado, bate nela e sofre 2d6 de dano, menos a DEF dele, porque ainda faltavam 2. Se houvesse outro orc no lugar da parede, os dois sofreriam o dano.

## Direção e flanqueamento
#### Para que lado você olha
A direção importa para quem ataca **você**. Durante a sua vez, você pode se virar à vontade. No fim da sua vez, você fica olhando para o lado do último quadrado que atacou ou afetou:

![[direcao.png|360]]

- **1:** para cima · **2:** para a direita · **3:** para baixo · **4:** para a esquerda.
- **Ponto (diagonal perfeita):** escolha um dos dois lados. Se você atacou o quadrado (2, f), pode terminar olhando para cima ou para a direita.
- **Se não atacou nem afetou ninguém,** você escolhe para que lado olhar.

#### Costas
Quem ataca pelas **costas** do alvo recebe **+2 no teste de ataque**: é o bônus de **flanqueamento**. As costas são o cone que se abre atrás dele:

![[costas.png|360]]

Uma criatura grande tem um cone para cada quadrado de trás:

![[costas_criatura_grande.png|400]]

#### Lateral
A **lateral** é tudo o que não está à frente do alvo. Só o [[Ladino]] recebe o bônus de flanqueamento na lateral:

![[lateral.png|360]]

Em uma criatura grande, ela começa na fileira da frente:

![[lateral_criatura_grande.png|400]]

## Dividindo um quadrado
O Tabuleiro é Sagrado, mas às vezes duas criaturas acabam no mesmo quadrado: um [[Lutador]] arremessou alguém em cima de outro, um *Enxame* do [[Invocador]] entrou no quadrado de um inimigo, ou dois personagens decidiram se aconchegar no meio da batalha. Enquanto dividirem o quadrado:
- **Todos sofrem juntos:** um ataque naquele quadrado, mesmo de alvo único, acerta todos os que estiverem nele, e cada um sofre o dano inteiro.
- **Sem espaço:** todos no quadrado sofrem −2 no teste de ataque para cada criatura além da primeira.
- **Para sair:** com a ação de movimento, você anda para fora normalmente ou *dispersa* os outros, que vão para quadrados vazios adjacentes, à sua escolha. Se não houver quadrado vazio adjacente, eles vão para o mais próximo.

O mestre pode proibir ações que ponham duas criaturas no mesmo quadrado, se achar que atrapalha.
