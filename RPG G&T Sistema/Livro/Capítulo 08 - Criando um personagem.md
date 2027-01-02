### Capítulo 8. ~ Criando um personagem

**Introdução:**
==Agora que você já sabe o que cada número faz, é hora de criar o seu personagem. Este capítulo mostra a ordem das escolhas, as contas da ficha e um exemplo completo. As raças, as classes e as listas vêm nos capítulos seguintes, na mesma ordem dos passos.==

**Passo a passo:**
==São 8 passos. Nos capítulos indicados, leia só o que precisar para escolher: ninguém precisa conhecer todas as classes para criar um personagem.==

| Passo | O que fazer | Onde está |
| ----- | ----------- | --------- |
| ==**1. Ideia**== | ==Imagine quem é o personagem: o nome, de onde ele vem e o que ele quer.== | ==na sua cabeça== |
| ==**2. Raça**== | ==Escolha uma raça e uma das habilidades ativas dela.== | ==Capítulo 9== |
| ==**3. Classe**== | ==Escolha uma classe e um dos poderes iniciais dela.== | ==Capítulo 10== |
| ==**4. Atributos**== | ==Aplique a raça e anote o valor e o dado de cada atributo.== | ==*Distribuindo os pontos*== |
| ==**5. Capacidades**== | ==Combine com o mestre o que o personagem aprendeu ao longo da vida.== | ==Capítulo 11== |
| ==**6. Equipamento**== | ==Gaste as 300 moedas iniciais, o bastante para 3 equipamentos.== | ==Capítulo 12== |
| ==**7. Magias**== | ==Só para quem conjura: escolha as primeiras magias.== | ==Capítulo 13== |
| ==**8. Contas**== | ==Calcule os subatributos e anote tudo na ficha.== | ==*Subatributos* e *Perfil de ataque*== |

**Distribuindo os pontos:**
==Cada atributo tem um *valor* e um *dado* (explicados no Capítulo 4). No combate, cada um serve para uma coisa:==

| Atributo | Em combate |
| -------- | ---------- |
| **Astúcia (AST)** | Aumenta o PRE, que entra em todo teste de ataque e de magia, e o dano das magias. |
| **Destreza (DES)** | Acerta e causa dano à distância e com armas Leves. Aumenta a ESQ e o MOV. |
| **Vigor (VIG)** | Acerta e causa dano com qualquer arma corpo a corpo. Aumenta os PV e a Carga. |
| **Vontade (VON)** | Acerta com magias: toda magia é conjurada com VON. Aumenta a RES e os PE. |

==Para definir os valores:==
1. **Comece com 0** (1d6) em todos os atributos.
2. **Aplique a raça.** Cada raça tem um atributo forte, que começa com **+3** (1d8), e um fraco, que começa com **−2** (1d4). Os Humanos não têm nenhum dos dois: eles recebem **4 PA** para distribuir como quiserem. Veja o Capítulo 9.
3. **A cada nível depois do 1º,** some **+1 PA** em um atributo à sua escolha. Veja *Subindo de nível*.

No nível 20, são 19 PA ganhos por nível, o que não basta para levar tudo ao máximo. Um exemplo de personagem de nível 20: 1d12, 1d12, 1d10 e 1d8.

**Subatributos:**
Os *subatributos* são os números que definem o personagem em combate. Cada um vem de um atributo, do nível, da raça, da classe e dos itens. Você calcula uma vez, anota na ficha e só muda quando algum deles mudar.

Nas fórmulas, "AST", "DES", "VIG" e "VON" são o **valor** do atributo (em PA), não o dado. As divisões são arredondadas para baixo.

| Subatributo | Fórmula |
| ----------- | ------- |
| **PV** (pontos de vida) | PV da raça + PV da classe × nível + VIG × 2 |
| **PE** (pontos de energia) | 5 + PE da classe × nível + VON × 2 |
| **MOV** (movimento) | MOV da raça + DES ÷ 4 |
| **ESQ** (esquiva) | 8 + DES ÷ 2 + itens |
| **RES** (resistência) | 8 + VON ÷ 2 + itens |
| **DEF** (defesa) | só itens: armadura, capacete e, nos ataques bloqueados, escudo |

- **PV e MOV da raça:** veja a tabela no Capítulo 9.
- **PV e PE da classe:** 2 a 4 PV e 1 a 3 PE por nível. Veja a tabela no Capítulo 10.

Use esta tabela para não fazer contas na mesa. As divisões já estão arredondadas para baixo, inclusive nos valores negativos.

| Valor (PA) | −2 | −1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| ---------- | -- | -- | - | - | - | - | - | - | - | - | - |
| **Dado** | d4 | d4 | d6 | d6 | d8 | d8 | d10 | d10 | d10 | d12 | d12 |
| **÷ 2** (ESQ e RES) | −1 | −1 | 0 | 0 | +1 | +1 | +2 | +2 | +3 | +3 | +4 |
| **÷ 3** (PRE) | −1 | −1 | 0 | 0 | 0 | +1 | +1 | +1 | +2 | +2 | +2 |
| **÷ 4** (MOV) | −1 | −1 | 0 | 0 | 0 | 0 | +1 | +1 | +1 | +1 | +2 |

- **O máximo é 8.** O maior dado (1d12) chega no 7. O 8º ponto não muda o dado, só os subatributos.

**Perfil de ataque:**
Estes valores dependem da arma ou da magia usada, então cada arma tem os seus.

| Subatributo | Fórmula | Para que serve |
| ----------- | ------- | -------------- |
| **PRE** (precisão) | AST ÷ 3 + bônus da arma | Soma no teste de ataque ou de magia. |
| **DAN** (dano) | dado + atributo-chave + outros bônus | O dano do golpe, antes da DEF do alvo. |
| **CRI** (taxa de crítico) | só da arma e dos itens: 12, 11 ou, no máximo, 10 | O valor do d12 natural que faz um crítico. |

- **Teste de ataque:** 1d12 + dado do atributo-chave da arma + PRE, contra a ESQ do alvo.
- **Teste de magia:** 1d12 + dado de VON + PRE, contra a RES do alvo.

O **atributo-chave** é o que soma no DAN:
- **Ataques físicos:** é o da arma (veja *Armas*, no Capítulo 12), e vale para o teste de ataque **e** para o DAN. As armas Leves aceitam DES ou VIG: escolha um dos dois para as duas coisas.
- **Magias:** usam dois atributos. A VON acerta, e a AST é o atributo-chave do DAN.
- **Vários ataques por turno:** quem ataca muitas vezes no mesmo turno soma só metade do atributo-chave (arredondada para baixo) em cada ataque. É o caso dos golpes do Lutador (explicação mais detalhada no Capítulo 10).

O **dado** é o da arma ou da magia. O material da arma define quantos ela rola (veja *Materiais*, no Capítulo 12). Na ficha, anote em cada arma o DAN já pronto, como 1d8 + 6. O **dano** é o que sobra depois de rolar o DAN e descontar a DEF do alvo.

**Exemplo de uma personagem de nível 1:**
Dalva é uma orc guerreira. ==Veja como ela foi criada, passo a passo:==

1. ==*Ideia:* Dalva cresceu na ferraria da família. Ela saiu de casa para provar que luta tão bem quanto forja.==
2. *Raça:* orc. ==Entre as habilidades ativas, ela escolhe *Empurrão Brutal*.==
3. *Classe:* guerreira, com o poder inicial *Esgrimista*.
4. *Atributos:* orcs têm VIG forte e AST fraca. O resto começa com 0.

| AST | DES | VIG | VON |
| --- | --- | --- | --- |
| −2 (1d4) | 0 (1d6) | 3 (1d8) | 0 (1d6) |

5. ==*Capacidades:* com os 3 pontos da regra opcional, ela sabe Ferraria, Cozinhar e Cavalgar.==
6. *Equipamento:* com as 300 moedas iniciais, ela compra um machado de guerra, uma cota de malha e um elmo, todos de ferro.
7. ==*Magias:* nenhuma, porque guerreiros não conjuram.==
8. *Contas:*

| | Conta | Total |
| - | ----- | ----- |
| **PV** | 18 da raça + 4 × 1 da classe + 3 × 2 do VIG | **28** |
| **PE** | 5 + 2 × 1 da classe + 0 × 2 da VON | **7** |
| **MOV** | 4 da raça + 0 da DES − 1 da armadura pesada | **3** |
| **ESQ** | 8 + 0 da DES − 1 da armadura pesada | **7** |
| **RES** | 8 + 0 da VON | **8** |
| **DEF** | 3 da cota de malha + 1 do elmo | **4** |

O machado de guerra tem 1d12 de dano, PRE −1 e CRI 12. ==Com ele, o *perfil de ataque* dela fica assim:==

| | Conta | Total |
| - | ----- | ----- |
| **PRE** | −1 da AST − 1 do machado + 1 do *Esgrimista* | **−1** |
| **DAN** | 1d12 do machado + 3 do VIG | **1d12 + 3** |
| **CRI** | 12 do machado − 1 do *Esgrimista* | **11** |

Quando ela ataca, rola 1d12 + 1d8 − 1. Contra um goblin com ESQ 9 e DEF 1, ela acerta com 9 ou mais e causa 1d12 + 3 − 1 de dano. Se o d12 mostrar 11 ou 12, é um crítico, e ela rola 2d12.

**Subindo de nível:**
Quanto maior o nível do seu personagem, mais poderoso ele é. O nível máximo é 20. ==É o mestre quem decide quando o grupo sobe de nível (explicação mais detalhada no Capítulo 14).==
Subir de nível dá uma série de benefícios:
- **A cada nível:** +1 PA (veja *Distribuindo os pontos*), + os PV da classe e + os PE da classe (veja *Subatributos*).
- **A cada nível par:** +1 PP, para adquirir ou aprimorar um poder da sua Classe (veja *Como funcionam os poderes*, no Capítulo 10).
- **Conjuradores:** as escolhas de magia ou de invocação da classe (veja o Capítulo 13, e *Familiares e invocações*, no Capítulo 10).

*O que cada nível libera:*
O PA e o PP da tabela são o total ganho até ali.

| Nível | PA | PP | Novidades |
| ----- | -- | -- | --------- |
| **1** | — | — | Um poder inicial, itens de ferro e magias do 1º círculo |
| **2** | 1 | 1 | O primeiro poder comum ou inato |
| **3** | 2 | 1 |  |
| **4** | 3 | 2 |  |
| **5** | 4 | 2 |  |
| **6** | 5 | 3 | **Etapa intermediária** dos poderes, itens de **aço** e magias do **2º círculo** |
| **7** | 6 | 3 | +1 espaço de acessório (4 no total) |
| **8** | 7 | 4 |  |
| **9** | 8 | 4 |  |
| **10** | 9 | 5 | Magias do **3º círculo** |
| **11** | 10 | 5 |  |
| **12** | 11 | 6 |  |
| **13** | 12 | 6 |  |
| **14** | 13 | 7 | **Etapa perito** dos poderes, itens de **prata** e magias do **4º círculo** |
| **15** | 14 | 7 | +1 espaço de acessório (5 no total) |
| **16** | 15 | 8 |  |
| **17** | 16 | 8 |  |
| **18** | 17 | 9 |  |
| **19** | 18 | 9 |  |
| **20** | 19 | 10 | O nível máximo |

Os níveis 6 e 14 dividem a campanha em três fases (1 a 5, 6 a 13 e 14 a 20), e quase tudo muda neles. O nível do material é só uma referência de quando ele costuma aparecer (veja *Níveis dos itens*, no Capítulo 12).
