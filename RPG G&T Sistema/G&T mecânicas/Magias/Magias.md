Tags: #base #magias

A magia em G&T é canalizada pelos **Pontos de Energia (PE)** do conjurador. Não existem magias gratuitas: toda conjuração custa PE. Toda magia é conjurada com **VON** (veja [[Atributos]]).

## Escolas
| Escola | Tema | Quem acessa |
| ------ | ---- | ----------- |
| [[Abjuração]] | Proteção, barreiras, cura e restauração | Mago, [[Arauto]] |
| [[Adivinhação]] | Detecção, leitura do inimigo, previsão | Mago |
| [[Translocação]] | Teleporte, espaço e controle de posição | Mago |
| [[Evocação]] | Energia bruta e elementos (fogo, gelo, raio) | Mago, [[Magiduelista]] |
| [[Ilusão]] | Percepção, invisibilidade, enganação e comandos | Mago |
| [[Maldição]] | Debilitação, dreno vital, terror e dominação | Mago, [[Invocador]] |
| [[Transmutação]] | Alteração de corpos, armas, velocidade e matéria | Mago, [[Artífice]] |

- O [[Mago]] acessa todas as escolas. Adivinhação, Ilusão e Translocação são exclusivas dele.
- As outras classes conjuradoras acessam **uma escola**, sem restrição de círculo ou patamar.
- **Afinidade:** magias da escola da sua classe custam **1 PE a menos** (mínimo 1 PE). Cada classe também tem uma interação própria com a sua escola, descrita na página da classe. O Mago não tem Afinidade: no lugar dela, ele tem a *Metamagia*, descrita na página da classe.
- O [[Arauto]] só pode conjurar empunhando um foco (veja a página da classe).
- Invocações não fazem parte das escolas: são exclusivas do Invocador (veja [[Familiares e Invocações]]).

## Círculos e patamares
Toda magia pertence a um **círculo** e tem até 3 **patamares** (I, II e III), como os [[Poderes]]. Um novo círculo libera as magias dele e também o próximo patamar das magias dos círculos anteriores.

| Nível | Libera |
| ----- | ------ |
| 1 | 1º círculo (patamar I) |
| 6 | 2º círculo (I) · patamar II do 1º círculo |
| 10 | 3º círculo (I) · patamar III do 1º · patamar II do 2º |
| 14 | 4º círculo · patamar III do 2º · patamar II do 3º |

Por isso o 3º círculo tem 2 patamares e o 4º tem apenas 1.

## Potência e custo
A **potência** de uma conjuração é **círculo + patamar − 1** (de 1 a 4). O custo depende só da potência:

| Potência | 1 | 2 | 3 | 4 |
| -------- | - | - | - | - |
| Custo | 1 PE | 3 PE | 5 PE | 8 PE |

Ao conjurar, você pode escolher qualquer patamar que já aprendeu daquela magia. Assim, é possível regular a força da magia e economizar PE.

## Aprendendo magias
Cada **escolha de magia** permite aprender uma magia nova (no patamar I) ou subir em 1 o patamar de uma magia conhecida, desde que o círculo e o patamar já estejam liberados.

| Classe | Escolhas de magia | Total no nível 20 |
| ------ | ----------------- | ----------------- |
| Mago | 3 no nível 1, +1 a cada nível seguinte e +1 extra nos níveis 6, 10 e 14 | 25 |
| Invocador, Artífice, Magiduelista | 1 no nível 1 e +1 a cada nível par | 11 |
| Arauto | 1 a cada nível ímpar (1, 3, 5… 19) | 10 |

As escolhas de magia são separadas dos Pontos de Poder. Além das magias que escolhe, o Mago conhece *Dissipar Magia* desde o nível 1.

## Conjurando
- **Ação:** conjurar é uma ação padrão, a menos que a magia diga outra coisa.
- **Mãos:** para conjurar, você precisa de uma mão livre ou de um foco na mão. O foco soma o PRE e a CRI dele ao teste de magia e, a partir do aço, dados ao dano ou à cura (veja *Focos* em [[Armas]]).
- **Teste de magia:** magias marcadas **contra RES** exigem um teste: 1d12 + dado de VON + PRE, contra a RES de cada alvo. Em magias de área, faça um único teste e compare com a RES de cada alvo. Se não alcançar, a magia não tem efeito naquele alvo. Magias em aliados ou em você mesmo não precisam de teste.
- **Dano e cura:** aos valores escritos em cada magia, some a **AST** (o atributo-chave do DAN das magias, veja [[Status]]), uma vez por alvo. Dano mágico não é reduzido por DEF. O dano que uma magia soma a um ataque com arma, como o do *Golpe Carregado*, não recebe a AST, porque o ataque já soma o próprio atributo.
- **Crítico:** em magias com teste, o crítico dobra a quantidade de dados de dano, como nos ataques (veja [[Combate]]). Magias sem teste não causam crítico.
- **Alcances:** Pessoal (você), Toque (quadrado adjacente), Curto (3 quadrados), Médio (6 quadrados), Longo (10 quadrados).
- **Áreas:** usam as formas da grade, como o *diamante* (veja [[Combate]]). *Linha N* são N quadrados em linha reta, começando em um quadrado adjacente a você. Uma área centrada em você não afeta você.
- **Duração:** "N rodadas" duram até o início do seu N-ésimo turno seguinte. "Cena" dura até o fim do combate ou da situação.
- **Concentração:** você só pode manter 1 magia de concentração por vez. Ela termina se você conjurar outra magia de concentração, sofrer um crítico ou ficar *Desmaiado*.

## Condições
Os efeitos das magias (Imobilizado, Atordoado, MOV ÷ 2, bônus temporários de DEF ou ESQ, etc.) são [[Condições]]. Bônus e penalidades temporários seguem as regras de bônus e penalidades de [[Condições]].

- **PV temporários:** algumas magias dão PV temporários. As regras estão em [[Pontos de Vida]].

## Guia para escrever magias
Valores de referência por potência, antes de somar a AST:

| Potência | Dano ou cura (1 alvo) | Dano ou cura (área) | Bônus em testes, ESQ, RES ou PRE | DEF |
| -------- | --------------------- | ------------------- | -------------------------------- | --- |
| 1 | 1d6 | 1d4 | +1 | +2 |
| 2 | 1d10 + 2 | 1d8 | +1 | +3 |
| 3 | 2d8 + 3 | 2d6 + 1 | +2 | +4 |
| 4 | 2d10 + 6 | 2d8 + 3 | +2 | +6 |

- O dano de magia é menor que o das armas porque não é reduzido por DEF.
- Prefira dados grandes com bônus fixo a muitos dados pequenos: o crítico dobra a quantidade de dados.
- Efeitos que mexem no tabuleiro (empurrar, teleportar, criar obstáculos) combinam mais com o sistema do que bônus numéricos.
