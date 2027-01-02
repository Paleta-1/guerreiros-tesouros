### Capítulo 6. ~ Combate avançado

**Direção:**
A direção importa para quem ataca o personagem. Durante sua vez, o personagem pode se virar à vontade. Durante seu movimento, o personagem olha para a direção em que se moveu. No fim de sua vez, o personagem olha para a direção do último quadrado que atacou ou afetou:
A imagem abaixo tem um *aliado*, e os quadrados em volta dele estão numerados de acordo com a direção para a qual ele vai olhar se afetá-los:

![[direcao.png|360]]

- 1: para cima · 2: para a direita · 3: para baixo · 4: para a esquerda.
- Ponto (diagonal perfeita): o personagem escolhe um dos dois lados. Ex.: se o *aliado* atacou o quadrado \[2, F], ele escolhe se termina olhando para cima ou para a direita.
- Se não atacou nem afetou nenhum quadrado, ele escolhe para que lado olhar.

**Flanqueamento:**
Quem ataca pelas *costas* do alvo recebe +2 no teste de ataque: é o bônus de *flanqueamento*. As costas são o cone que se abre atrás dele:

![[costas.png|360]]

Uma criatura grande tem um cone para cada quadrado de trás:

![[costas_criatura_grande.png|400]]

Já a *lateral* é tudo o que não está à frente do alvo. Só personagens da classe ladino (explicação mais detalhada das classes no Capítulo 10) recebem o bônus de flanqueamento na lateral.
Ela é formada pela linha que passa pelos lados do personagem e por todos os quadrados atrás dessa linha (a frente é a direção para a qual ele está olhando):

![[lateral.png|360]]

Em uma criatura grande, ela começa na fileira da frente:

![[lateral_criatura_grande.png|400]]

**Alcance:**
==O *alcance* diz para onde um personagem pode mirar. A *área de efeito*, explicada na próxima seção, diz quem é atingido.==
==Como explicado no capítulo anterior, o alcance normalmente forma um *diamante*: com alcance 3, o personagem pode mirar em qualquer quadrado a até 3 de distância. Algumas armas, magias e criaturas mudam isso.==

==*Alcance mínimo:* aparece escrito como "alcance 2 a 3". O personagem não pode mirar em quadrados mais próximos do que o primeiro número. Aqui, ele não consegue atacar alvos *adjacentes*:==

![[alcance_minimo.png|360]]

==*Linha reta:* o personagem só pode mirar em quadrados da mesma linha ou coluna que a dele, sem diagonais. É o caso das armas de fogo. Este é um alcance 3 em linha reta:==

![[alcance_linha_reta.png|360]]

==*Indireto:* o disparo passa por cima de obstáculos e criaturas, então não precisa de *linha de visão*. É o caso do morteiro.==

*Criaturas grandes:* para medir a distância até uma criatura que ocupa mais de um quadrado, conte até o quadrado dela que estiver mais perto. Aqui, o inimigo está a 3 quadrados:

![[distancia_criatura_grande.png|360]]

O alcance dela conta a partir de qualquer um dos quadrados que ela ocupa. Com alcance 1, este inimigo atinge todos os quadrados azuis:

![[alcance_criatura_grande.png|360]]

==As armas que usam cada alcance estão no Capítulo 12. As magias trocam os números por nomes, como *Curto* e *Médio*, explicados no Capítulo 13.==

**Áreas de efeito:**
Alguns ataques e magias atingem uma área, e não um alvo só. O texto deles diz qual:
- *Diamante de tamanho N:* todos os quadrados a até N de distância do centro.
- *Quadrado NxN:* um bloco de N quadrados de largura por N de comprimento.
- *Linha N:* N quadrados em linha reta, na horizontal ou na vertical.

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

**Terrenos:**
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

- **Bônus de terreno** são situacionais, como o flanqueamento, e somam normalmente com os da ficha (veja *Bônus e penalidades*, no Capítulo 7).
- **Terrenos combinados:** um quadrado pode ter dois tipos, como mata sobre uma colina. Os dois efeitos se aplicam.
- **Ataques e visão:** Difícil, Mata e Perigoso não bloqueiam ataques nem linha de visão.
- **Terreno homogêneo:** quando um terreno cobre o mapa inteiro (uma batalha no meio de uma floresta, no alto de um monte, dentro de um forte), ele conta como **Normal**, porque valeria igualmente para todos. Só recebem um tipo os quadrados que se destacam: uma clareira, um rochedo, uma trincheira.

**Voar:**
Quem voa:
- ignora o custo de movimento de Difícil e Mata, mas não recebe o +1 de ESQ da Mata;
- ignora o dano do chão Perigoso;
- passa por cima de buracos, abismos e obstáculos baixos;
- não pode ficar *Caído*.

Algumas criaturas voam sempre. Um personagem só voa com a magia *Voo* ou enquanto monta uma criatura que voa. Na ficha, marque a bolinha *voador*, ao lado do MOV, e escreva a duração.

**Empurrões e quedas:**
Alguns ataques, poderes e magias empurram o alvo de 1 a 3 quadrados, em linha reta. Se o texto não disser a direção, é para longe de quem empurrou. Se o alvo estiver em uma diagonal perfeita, quem empurrou escolhe um dos dois lados. Ser empurrado não provoca ataques de oportunidade.
- **Colisão:** se houver um obstáculo ou outra criatura no caminho, o alvo para antes e sofre 1d6 de dano para cada quadrado que ainda faltava andar. A criatura em que ele bateu sofre o mesmo dano.
- **Queda:** quem cai sofre 1d6 de dano para cada quadrado de altura e fica *Caído*.
- **Abismo:** quem é empurrado para um abismo consegue se segurar na borda. Ele para no último quadrado firme, fica *Caído* e sofre 2d6 de dano. Se for empurrado para o abismo outra vez enquanto ainda estiver *Caído*, cai de vez e está fora da luta.

Todos esses danos são físicos: a DEF de quem os sofre reduz normalmente.

Ex.: um defensor empurra um orc 3 quadrados, mas há uma parede depois do primeiro. O orc anda 1 quadrado, bate nela e sofre 2d6 de dano, menos a DEF dele, porque ainda faltavam 2. Se houvesse outro orc no lugar da parede, os dois sofreriam o dano. ==Na imagem, o quadrado mais claro é onde o orc estava:==

![[empurrao_com_parede.png|360]]

**Dividindo um quadrado:**
No geral, cada criatura ocupa o seu próprio quadrado, mas às vezes duas acabam no mesmo: um Lutador arremessou alguém em cima de outro, um *Enxame* do Invocador entrou no quadrado de um inimigo, ou dois personagens decidiram se aconchegar no meio da batalha. Enquanto dividirem o quadrado:
- **Todos sofrem juntos:** um ataque naquele quadrado, mesmo de alvo único, acerta todos os que estiverem nele, e cada um sofre o dano inteiro.
- **Sem espaço:** todos no quadrado sofrem −2 no teste de ataque para cada criatura além da primeira.
- **Para sair:** com a ação de movimento, você anda para fora normalmente ou *dispersa* os outros, que vão para quadrados vazios adjacentes, à sua escolha. Se não houver quadrado vazio adjacente, eles vão para o mais próximo.

O mestre pode proibir ações que ponham duas criaturas no mesmo quadrado, se achar que atrapalha.
