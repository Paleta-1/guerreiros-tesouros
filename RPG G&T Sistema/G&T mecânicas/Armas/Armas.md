Tags: #armas #combate 

# Armas
As armas de G&T são divididas em **categorias** (arquétipos). Cada categoria tem um perfil padrão (Arcos e Pólvora têm dois): o atributo-chave, o dado, a precisão, a taxa de crítico, as mãos e as propriedades. Dentro da categoria, cada arma troca parte do dado por precisão, crítico, impacto ou outra propriedade (veja *Lista de armas*).

As classes são proficientes em categorias, não em armas específicas.

## Como uma arma funciona
- **Atributo-chave:** o atributo da arma (coluna *Atributo* da tabela). Ele vale para o teste de ataque **e** para o DAN. Armas de disparo usam DES. Armas corpo a corpo usam VIG, mas as **Leves** também aceitam DES: escolha um dos dois para as duas coisas.
- **Teste de ataque:** 1d12 + dado do atributo-chave + PRE (veja [[Status]]). O PRE soma AST ÷ 3 e o bônus da arma.
- **DAN:** dados da arma + atributo-chave + outros bônus. O material define quantos dados a arma rola (veja *Materiais*). O dano é o DAN rolado menos a DEF do alvo.
- **Taxa de crítico (CRI):** valor mínimo no d12 natural para o ataque ser um crítico (nunca abaixo de 10). No crítico, a quantidade de dados de dano é dobrada. Veja [[Combate]].
- **Alcance:** em quadrados. Armas corpo a corpo têm alcance 1, a menos que a propriedade diga outra coisa.
- **Sem proficiência:** qualquer personagem pode usar uma arma de categoria em que não é proficiente, com −2 no teste de ataque. Em armas com Recarga, ele também só pode recarregar com a ação padrão.

## Categorias
| Categoria | Exemplos | Atributo | Dado | PRE | CRI | Mãos | Propriedades |
| --------- | -------- | -------- | ---- | --- | --- | ---- | ------------ |
| **Simples** | Faca, porrete, bastão, ferramentas, desarmado | VIG | 1d4 | 0 | 12 | 1 | Qualquer personagem é proficiente |
| **Leves** | Espada curta, florete, adaga, sabre, katana | DES ou VIG | 1d6 | +2 | 11 | 1 | — |
| **Balanceadas** | Espada longa, cimitarra, maça, machado de batalha | VIG | 1d8 (1d10 com duas mãos) | 0 | 12 | 1 ou 2 | — |
| **Pesadas** | Machado de guerra, maça de duas mãos, montante | VIG | 1d12 | −1 | 12 | 2 | — |
| **Longas** | Lança, alabarda, glaive | VIG | 1d8 | +1 | 12 | 2 | Alcance 2 |
| **Arcos** | Arco curto, arco longo, funda | DES | 1d6 | +1 | 12 | 2 | Alcance 6 |
| **Arcos** (bestas) | Besta leve, besta pesada | DES | 1d10 | 0 | 12 | 2 | Alcance 8 · Recarga |
| **Pólvora** | Mosquete, fuzil, pistola | DES | 2d6 | 0 | 12 | 2 | Alcance 2 a 10 · Linha reta · Recarga |
| **Pólvora** (morteiros) | Morteiro, lança-granadas | DES | 1d4 | 0 | 12 | 2 | Alcance 4 a 10 · Área (diamante 1) · Indireto · Recarga |
| **Focos** | Cajado, varinha, orbe, tomo | VIG (corpo a corpo) | 1d4 (1d6 com duas mãos) | 0 | 12 | 1 ou 2 | Foco |

O dado da tabela é o de uma arma de ferro. Com aço e prata, a arma rola mais dados (veja *Materiais*).

**Arcos** e **Pólvora** têm dois perfis, mas cada uma é uma categoria só: quem é proficiente nela sabe usar os dois.

**As armas de disparo formam uma escala:** quanto menos flexível, mais dano. O **arco** atira em qualquer direção, inclusive em alvos adjacentes, e não precisa recarregar. A **besta** também, mas precisa recarregar. A **arma de fogo** precisa recarregar, só atira em linha reta e não atira em alvos adjacentes (sem treino específico, o disparo explode perto demais), mas causa o maior dano e, como toda arma de Pólvora, não pode ser bloqueada com um escudo comum (veja [[Escudos]]). O **morteiro** troca o alvo único por uma área: atira por cima de obstáculos e da linha de frente, mas não acerta nada perto do atirador e pode atingir aliados.

## Propriedades
- **Alcance N:** a arma ataca alvos a até N quadrados.
- **Alcance mínimo** (escrito "Alcance M a N"): a arma não pode atacar alvos a menos de M quadrados. Com alcance mínimo 2, ela não ataca alvos adjacentes.
- **Linha reta:** só ataca alvos na mesma linha ou coluna do atacante (sem diagonais). A linha de visão segue as regras normais.
- **Recarga:** depois de disparar, a arma fica descarregada. Recarregar custa uma ação de movimento, que também pode ser feita com a ação padrão (sem proficiência, só com a ação padrão). Toda arma começa o combate carregada.
- **Repetição:** a arma só precisa ser recarregada depois do 3º disparo.
- **Área (diamante 1):** o ataque atinge todas as criaturas num diamante de tamanho 1 centrado num quadrado dentro do alcance, inclusive aliados. Faça um único teste de ataque e compare com a ESQ de cada criatura.
- **Área (linha 3):** o ataque atinge todas as criaturas nos 3 primeiros quadrados em linha reta a partir de você, inclusive aliados. Também usa um único teste de ataque.
- **Indireto:** o ataque não precisa de linha de visão até o centro da área: o disparo passa por cima de obstáculos e criaturas.
- **Arremessável:** a arma pode ser arremessada contra um alvo a até 3 quadrados. Depois, precisa ser recuperada.
- **Impacto N:** o ataque ignora DEF do alvo. O valor cresce com o material da arma: N com ferro, 2 × N com aço e 3 × N com prata. Uma maça (Impacto 2) ignora 2, 4 e 6 de DEF.
- **Derruba:** em um crítico, o alvo também fica *Caído* (veja [[Condições]]).
- **Não letal:** um inimigo derrotado com a arma fica com 1 PV e *Desmaiado*, em vez de *Morrendo* (veja *0 PV* em [[Pontos de Vida]]). Têm esta propriedade os ataques desarmados, os porretes e os bastões.
- **Foco:** permite conjurar magias com a arma na mão. O PRE e a CRI da arma também valem nos testes de magia, e o material dela melhora as magias. Veja *Focos* abaixo.

## Materiais
Toda arma é feita de um **material**, que define **quantos dados** ela rola.

| Material | Dados da arma | Espada longa | Machado de guerra | Mosquete | Níveis |
| -------- | ------------- | ------------ | ----------------- | -------- | ------ |
| **Ferro** | × 1 | 1d8 | 1d12 | 2d6 | 1 a 5 |
| **Aço** | × 2 | 2d8 | 2d12 | 4d6 | 6 a 13 |
| **Prata** | × 3 | 3d8 | 3d12 | 6d6 | 14 a 20 |

Uma arma **forjada** soma +1 ao DAN.

Exemplo: uma espada longa de aço forjada, com VIG 8, tem DAN 2d8 + 9 (8 do VIG e 1 da forja). Um crítico com ela causa 4d8 + 9.

- **Níveis:** indicam quando cada material costuma aparecer. Não são um requisito para usar a arma: o mestre decide, como com qualquer tesouro.
- **Só no DAN:** o material nunca entra no teste de ataque.
- **"+1 dado de dano":** quando um poder ou uma habilidade usa essa expressão, é um dado a mais do tipo da arma, não importa o material. Uma espada longa de aço passa de 2d8 para 3d8.
- **Armas de disparo** usam o material da arma, não o da munição. Arcos, bastões e cajados usam os mesmos nomes: o metal está nos reforços.
- **Desarmado** não tem material: rola sempre 1d4. A exceção é o [[Lutador]] com um par de acessórios de mão (veja [[Itens de Mão]]).
- **Focos:** nas magias, o material soma um bônus fixo, e não dados (veja *Focos*).

### Forjar e reforjar
Um ferreiro, ou um personagem com a capacidade *Forja de armas finas* (veja [[Capacidades]]), pode melhorar uma arma de duas formas. O teste, o tempo e o custo estão em [[Dinheiro e Fabricação]].
- **Forjar:** a arma recebe +1 de DAN. Cada arma só pode ser forjada uma vez em cada material.
- **Reforjar:** a arma é refeita em um material melhor. O metal pode ser comprado ou vir de qualquer arma desse material, que é derretida no processo. A arma continua a mesma, mas perde o +1 da forja anterior e pode ser forjada de novo.

## Lista de armas
> [!info] Provisório
> Os números foram ajustados por simulação e ainda serão testados em mesa.

O dado é o da arma de ferro. Os nomes com link levam à descrição e à imagem da arma.

O **peso** é 1 para armas de uma mão e 3 para armas de duas mãos (veja [[Limite de Carga]]). Os preços estão em [[Dinheiro e Fabricação]].

### Simples
| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| Faca | 1d4 · PRE +1 · CRI 11 · 1 mão · Arremessável | 1 | arremesso |
| Porrete | 1d4 · 1 mão · Impacto 1 · Não letal | 1 | contra blindados |
| [[Bastão de combate\|Bastão]] | 1d6 · PRE +1 · 2 mãos · Não letal | 3 | precisão |
| Ferramenta pesada (machado de lenha, picareta) | 1d6 · PRE −1 · 1 mão | 1 | dano |

### Leves
| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| [[Espada curta]] | 1d6 · PRE +2 · CRI 11 · 1 mão | 1 | precisão |
| [[Florete]] | 1d6 · PRE +1 · CRI 10 · 1 mão | 1 | crítico |
| [[Adaga]] | 1d4 · PRE +2 · CRI 11 · 1 mão · Impacto 2 · Arremessável | 1 | acha as frestas da armadura |
| Sabre | 1d8 · CRI 12 · 1 mão | 1 | dano |
| Machadinha | 1d6 · PRE +1 · CRI 11 · 1 mão · Arremessável | 1 | arremesso |
| [[Chicote]] | 1d6 · PRE +1 · CRI 12 · 1 mão · Alcance 2 | 1 | alcance |
| [[Katana]] | 1d8 · PRE +2 · CRI 11 · 2 mãos | 3 | duas mãos com DES |

### Balanceadas
O dado entre parênteses é o da arma empunhada com duas mãos.

| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| Espada longa | 1d8 (1d10) | 1 | equilíbrio |
| [[Cimitara\|Cimitarra]] | 1d6 (1d8) · PRE +1 · CRI 10 | 1 | crítico |
| [[Maça de ferro\|Maça]] | 1d6 (1d8) · Impacto 2 | 1 | contra blindados |
| Mangual | 1d8 (1d10) · PRE −1 · Impacto 1 | 1 | dano e impacto |
| [[Machado de guerra\|Machado de batalha]] | 1d10 (1d12) · PRE −2 | 1 | dano |
| Bico de corvo | 1d6 (1d8) · CRI 11 · Impacto 1 | 1 | crítico e impacto |
| Lança curta | 1d6 (1d8) · PRE +2 · Arremessável | 1 | precisão e arremesso |

### Pesadas
| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| [[Machado de guerra]] | 1d12 · PRE −1 · 2 mãos | 3 | maior dado |
| [[Maça de ferro\|Maça de duas mãos]] | 1d10 · PRE −1 · 2 mãos · Impacto 2 | 3 | contra blindados |
| Montante | 1d10 · CRI 11 · 2 mãos | 3 | equilíbrio |
| Foice de guerra | 1d10 · PRE −1 · CRI 10 · 2 mãos | 3 | crítico |
| [[Martelo de guerra]] | 1d10 · PRE −2 · 2 mãos · Impacto 3 · Derruba | 3 | armaduras pesadas |

### Longas
Todas têm Alcance 2 e usam duas mãos, menos onde estiver escrito.

| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| [[Lança]] | 1d8 · PRE +1 | 3 | equilíbrio |
| Alabarda | 1d10 · PRE −2 | 3 | dano |
| Glaive | 1d8 · PRE −1 · CRI 11 | 3 | crítico |
| Martelo de haste | 1d8 · PRE −1 · Impacto 1 | 3 | contra blindados |
| Tridente | 1d6 · PRE +2 · CRI 11 · Arremessável | 3 | precisão e arremesso |
| Lança de cavalaria | 1d8 · 1 mão enquanto você estiver montado | 3 | [[Jóquei]] com escudo |

### Arcos
| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| Arco curto | 1d6 · PRE +1 · 2 mãos · Alcance 6 | 3 | precisão |
| Arco longo | 1d8 · PRE −1 · 2 mãos · Alcance 2 a 8 | 3 | distância |
| Arco composto | 1d6 · 2 mãos · Alcance 6 · Impacto 1 | 3 | contra blindados |
| Funda | 1d4 · 1 mão · Alcance 5 · Impacto 2 | 1 | uma mão |
| Besta leve | 1d10 · 2 mãos · Alcance 8 · Recarga | 3 | dano |
| Besta pesada | 1d10 · PRE −1 · 2 mãos · Alcance 2 a 8 · Impacto 2 · Recarga | 3 | contra blindados |
| Besta de mão | 1d8 · 1 mão · Alcance 4 · Recarga | 1 | uma mão |
| Besta de repetição | 1d8 · PRE −1 · 2 mãos · Alcance 6 · Recarga · Repetição | 3 | sem parar para recarregar |

### Pólvora
| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| Mosquete | 2d6 · 2 mãos · Alcance 2 a 10 · Linha reta · Recarga | 3 | dano |
| Fuzil de precisão | 1d10 · PRE +1 · CRI 11 · 2 mãos · Alcance 4 a 12 · Linha reta · Recarga | 3 | distância e crítico |
| Pistola | 2d4 · 1 mão · Alcance 2 a 6 · Linha reta · Recarga | 1 | uma mão |
| Bacamarte | 2d4 · 2 mãos · Área (linha 3) · Recarga | 3 | vários alvos de perto |
| Morteiro | 1d4 · 2 mãos · Alcance 4 a 10 · Área (diamante 1) · Indireto · Recarga | 3 | vários alvos de longe |
| Lança-granadas | 1d6 · 2 mãos · Alcance 3 a 6 · Linha reta · Área (diamante 1) · Recarga | 3 | área com mais dano |

### Focos
O dado é o de um golpe corpo a corpo com o foco e não entra nas magias. O que cada foco soma às magias está em *Focos*, abaixo.

| Arma | Perfil | Peso | Destaque |
| ---- | ------ | ---- | -------- |
| Varinha | 1d4 · PRE +1 · 1 mão | 1 | magias de controle |
| Orbe | 1d4 · CRI 11 · 1 mão | 1 | críticos |
| Cetro | 1d4 · 1 mão · +1 no dano e na cura das magias | 1 | dano e cura |
| Tomo | 1d4 · 1 mão · espaço para 2 magias gravadas, e não 1 | 1 | variedade |
| Cajado | 1d6 · CRI 11 · 2 mãos · +1 no dano e na cura das magias | 3 | dano e cura |
| Báculo | 1d6 · 2 mãos · +1 no dano e na cura das magias · as magias de alcance Toque e a *Cura* pela voz do [[Arauto]] chegam a 3 quadrados | 3 | cura à distância |

## Variações
Para criar uma arma nova, parta de uma arma da lista e faça trocas de valor equivalente:
- **−1 degrau de dado** vale **duas vantagens**, à escolha: +2 de PRE, −1 de CRI, Impacto 1 (ou +1 no Impacto que ela já tem) ou Arremessável. A mesma vantagem pode ser escolhida duas vezes. **Alcance 2** custa as duas.
- **+1 degrau de dado** em troca de **−2 de PRE**.
- **Usar duas mãos** vale **+1 degrau de dado**.
- **Focos** seguem uma conta própria: um foco de uma mão tem 1d4 e **uma** vantagem (+1 de PRE, −1 de CRI, +1 no dano e na cura das magias ou mais uma magia gravada). Um de duas mãos tem 1d6, o +1 no dano e na cura das magias e mais uma vantagem.

Os degraus de dado são: d4 → d6 → d8 → d10 → d12.

## Desarmado
Todo personagem pode atacar desarmado, como uma arma **Simples** (1d4) com a propriedade *Não letal*, ou usar as *Ações de luta* (veja [[Combate]]).

O [[Lutador]] tem regras próprias: ele troca a ação padrão por vários golpes, desarmado ou com armas *Não letais*, e escolhe entre DES e VIG em todos eles. Soqueiras e manoplas não são armas, e sim acessórios de mão (veja [[Itens de Mão]]).

## Focos
Focos são as armas dos conjuradores. Além de permitir conjurar com a arma na mão, um foco melhora as magias de quem é proficiente nele:
- **PRE e CRI:** os dois valem nos testes de magia. A CRI também vale na *rolagem de apoio* do [[Arauto]].
- **Dano e cura:** o foco soma um bônus fixo ao dano ou à cura de uma magia. O valor depende do material e está na tabela abaixo. Um foco *forjado* soma mais +1. No crítico, esse bônus não dobra.
	- *Vale* uma vez por conjuração, em um alvo só, no dano ou na cura que a magia faz na hora. A *Cura* do [[Arauto]] pela voz, em um alvo, também recebe o bônus.
	- *Não vale* para magias em área, efeitos que se repetem a cada rodada, PV temporários e dano somado a um ataque com arma.
- **Magia gravada:** cada foco tem espaço para 1 magia gravada: do 1º círculo num foco de ferro, até o 2º círculo num de aço e até o 3º num de prata. Você pode conjurá-la pagando o custo normal em PE, mesmo sem conhecê-la e mesmo que ela seja de outra escola. Só é possível conjurá-la em um patamar que você já tenha liberado (veja [[Magias]]).

| Bônus no dano e na cura | Ferro | Aço | Prata |
| ----------------------- | ----- | --- | ----- |
| Varinha, Orbe e Tomo | 0 | +2 | +4 |
| Cetro, Cajado e Báculo | +1 | +3 | +5 |

**Sem um foco,** qualquer conjurador pode conjurar com uma mão livre, mas sem esses bônus. A exceção é o Arauto, que só conjura magias empunhando um foco.

Exemplo: um Mago com AST 6 e um cajado de aço conjura *Disparo Elemental II*. O DAN é 1d10 + 2 da magia, mais 3 do cajado e mais 6 da AST: 1d10 + 11 no total.

Para gravar uma magia em um foco, veja *Gravar uma magia* em [[Dinheiro e Fabricação]].

## Munição
A munição das armas de disparo não é contada em combate. Considere que os atiradores repõem a munição entre as aventuras.

## Proficiências por classe
Todo personagem é proficiente em armas Simples.

| Classe | Categorias |
| ------ | ---------- |
| [[Guerreiro]] | Simples, Leves, Balanceadas, Pesadas, Longas |
| [[Defensor]] | Simples, Leves, Balanceadas |
| [[Ladino]] | Simples, Leves |
| [[Guarda]] | Simples, Arcos, Pólvora |
| [[Jóquei]] | Simples, Leves, Balanceadas, Longas |
| [[Lutador]] | Simples |
| [[Magiduelista]] | Simples, e todas quando são armas etéreas (veja a página da classe) |
| [[Mago]] e [[Invocador]] | Simples, Focos |
| [[Arauto]] | Simples, Leves, Focos, Arcos |
| [[Artífice]] | Simples, Focos, Arcos, Pólvora |
