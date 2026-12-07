# Sistema de Magias

A magia em **Guerreiros & Tesouros** é canalizada através dos **Pontos de Energia (PE)** do conjurador, moldando a essência arcana em efeitos elementais, proteções, ilusões, maldições ou manipulações da realidade. Não existem truques gratuitos (0º Círculo); toda conjuração exige gasto de energia.

## 1. Regras Gerais de Conjuração

* **Atributo-Chave:** Definido pela classe do conjurador (geralmente *Intelecto* para Magos e Artífices, ou *Presença/Sabedoria* para Arautos).
* **Classe de Dificuldade (CD) das Magias:**
  $$\text{CD} = 10 + \text{Bônus de Proficiência} + \text{Modificador do Atributo-Chave}$$
* **Ataque Mágico:** Quando uma magia exige uma rolagem de ataque, usa-se `1d20 + Bônus de Proficiência + Modificador do Atributo-Chave` contra a Defesa do alvo.
* **Limite de Gasto por Conjuração:** O custo total de uma magia (Custo Base + Aprimoramentos) **nunca pode exceder o Nível atual do personagem**.
* **Concentração:** Magias contínuas com a tag *Concentração* exigem foco. Você só pode manter **1 magia de concentração ativa por vez**. Ao sofrer dano enquanto concentra, deve passar em um Teste de Resistência Física (CD `10` ou metade do dano sofrido, o que for maior) para não perder o efeito.

### Tabela de Círculos e Progressão

| Círculo | Custo Base | Nível Mínimo | Equivalência de Poder |
| :--- | :---: | :---: | :--- |
| **1º Círculo** | **1 PE** | Nível 1 | Impacto tático imediato, utilidade ou dano equivalente a um golpe marcial |
| **2º Círculo** | **3 PE** | Nível 3 | Controle de área menor, mobilidade avançada ou dano concentrado |
| **3º Círculo** | **5 PE** | Nível 5 | Virada de combate, dano em área expressivo ou alteração de campo |
| **4º Círculo** | **8 PE** | Nível 8 | Magias de alto impacto capazes de encerrar encontros ou alterar a cena |

---

## 2. As 7 Escolas de Magia

Toda magia pertence a uma das **7 Escolas de Magia**. A classe do personagem define quantas e quais escolas ele pode aprender:

1. **Abjuração:** Magias de proteção, barreiras físicas ou mágicas, anulação de feitiços, banimento e resistências elementais.
2. **Adivinhação:** Magias de detecção, premonição, leitura de intenções, revelação de segredos e precisão tática em combate.
3. **Convocação:** Magias de teleporte, criação de objetos/barreiras materiais, invocação de aliados e manipulação do espaço.
4. **Evocação:** Manipulação bruta de energia elemental (fogo, gelo, raio, força) para causar dano direto, explosões e cura vital.
5. **Ilusão:** Alteração da percepção sensorial, invisibilidade, duplicatas, charme, fascínio e comandos sutis que enganam a mente.
6. **Maldição:** Manipulação de energia sombria, dreno vital, debilitamento físico, terror, agonia e dominação forçada da vontade.
7. **Transmutação:** Alteração das propriedades físicas de corpos, armas, velocidade e matéria.

---

## 3. Grimório Completo (84 Magias)

### 1. Escola de Abjuração

#### 1º Círculo (`1 PE`)
* **Armadura Arcana** — *Ação Padrão | Toque | Cena (1 hora)*
  * Envolve um alvo sem armadura com força invisível, definindo sua **Defesa base como 13 + Modificador de Agilidade**.
* **Escudo Reativo** — *Reação (ao ser atacado) | Pessoal | 1 rodada*
  * Ergue um disco de energia que concede **+4 na Defesa** contra o ataque desencadeador e até o início do seu próximo turno.
* **Proteção Elemental** — *Ação Padrão | Toque | Concentração (10 minutos)*
  * Concede **Resistência (metade do dano)** a um tipo de dano elemental escolhido (Fogo, Gelo, Raio ou Ácido).

#### 2º Círculo (`3 PE`)
* **Dissipar Magia** — *Ação Padrão | Médio (18m) | Instantânea*
  * Encerra automaticamente qualquer magia ativa de **2º Círculo ou inferior** em um alvo ou objeto. Para círculos maiores, exige teste do Atributo-Chave contra CD `10 + Custo em PE da magia`.
* **Cúpula de Refração** — *Ação Padrão | Raio de 3m | Concentração (1 minuto)*
  * Cria uma barreira estacionária translúcida. Ataques à distância vindos de fora têm **Desvantagem** contra aliados dentro da cúpula.
* **Selo de Ancoragem** — *Ação Padrão | Curto (9m) | 3 rodadas*
  * Marca uma criatura (Teste de Resistência Mental). Se falhar, ela não pode usar teleporte, ficar invisível ou atravessar planos enquanto durar o efeito.

#### 3º Círculo (`5 PE`)
* **Contramágica** — *Reação (ao ver alguém conjurar) | Médio (18m) | Instantânea*
  * Anula imediatamente a conjuração de qualquer magia de **3º Círculo ou inferior**. Contra 4º Círculo, exige teste do Atributo-Chave (CD `15`).
* **Aura de Pureza** — *Ação Padrão | Raio de 4,5m (Pessoal) | Concentração (1 minuto)*
  * Você e aliados dentro da aura ganham **+2 em todos os Testes de Resistência** e imunidade às condições *Envenenado*, *Amedrontado* e *Paralisado* de [[Status]].
* **Santuário de Repulsão** — *Ação Padrão | Toque | 3 rodadas*
  * Qualquer inimigo que tentar atacar o alvo protegido deve passar em um Teste de Resistência Mental; se falhar, perde o ataque ou deve escolher outro alvo.

#### 4º Círculo (`8 PE`)
* **Muralha de Força** — *Ação Padrão | Médio (18m) | Concentração (1 minuto)*
  * Cria uma parede invisível e indestrutível de energia pura (até 12m de comprimento por 3m de altura). Nada físico ou mágico atravessa, exceto teleporte.
* **Globo de Invulnerabilidade** — *Ação Padrão | Raio de 3m (Pessoal) | Concentração (3 rodadas)*
  * Nenhuma magia de **3º Círculo ou inferior** lançada de fora consegue atravessar ou afetar qualquer criatura dentro da esfera.
* **Banimento Planar** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Tenta expulsar 1 criatura (Teste de Resistência Mental). Se falhar, ela desaparece em um semiplano inofensivo. Se for uma criatura extraplanar (abissal/astral) e você mantiver a concentração por 1 minuto, ela é banida permanentemente.

---

### 2. Escola de Adivinhação

#### 1º Círculo (`1 PE`)
* **Detectar Magia e Auras** — *Ação Padrão | Raio de 9m | Concentração (10 minutos)*
  * Você enxerga auras mágicas, identifica a escola de cada efeito e percebe criaturas ocultas por magia.
* **Golpe Certeiro** — *Ação Bônus | Pessoal | 1 rodada*
  * Você lê a abertura na guarda do oponente. Seu próximo ataque neste turno recebe **+3 na rolagem de ataque** e ignora cobertura leve.
* **Compreender Idiomas e Símbolos** — *Ação Padrão | Pessoal | 1 hora*
  * Permite ler e compreender qualquer idioma falado ou escrito, incluindo runas antigas e códigos simples.

#### 2º Círculo (`3 PE`)
* **Detectar Pensamentos** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Lê os pensamentos superficiais de 1 criatura (Teste de Resistência Mental). Em combate, concede **+2 na Defesa** contra ataques feitos por esse alvo.
* **Visão da Verdade Menor** — *Ação Padrão | Pessoal | 10 minutos*
  * Seus olhos brilham com luz prateada: você enxerga perfeitamente na escuridão mágica e vê através de ilusões de 1º e 2º Círculo.
* **Presságio Tático** — *Reação (quando um aliado a até 9m rolar um d20) | Curto (9m) | Instantânea*
  * Você avisa o aliado frações de segundo antes, permitindo que ele **role o d20 novamente** e escolha o melhor resultado.

#### 3º Círculo (`5 PE`)
* **Clarividência** — *Ação Padrão | Longo (100m) | Concentração (10 minutos)*
  * Cria um sensor invisível em um local conhecido ou visível, permitindo que você veja ou ouça tudo ao redor dele como se estivesse lá.
* **Analisar Fraqueza** — *Ação Bônus | Médio (18m) | 3 rodadas*
  * Revela todas as resistências, imunidades e vulnerabilidades de 1 criatura. Todos os aliados ganham **+1d6 de dano extra** contra esse alvo enquanto durar a magia.
* **Localizar Criatura ou Objeto** — *Ação Padrão | Alcance Regional (1 km) | Concentração (1 hora)*
  * Indica a direção exata de um objeto específico ou criatura que você já tenha visto de perto, contanto que não esteja bloqueado por chumbo ou abjuração.

#### 4º Círculo (`8 PE`)
* **Premonição de Combate** — *Ação Padrão | Pessoal | 10 minutos*
  * Você enxerga alguns segundos no futuro. Recebe **Vantagem** em todas as rolagens de ataque, testes de perícia e Testes de Resistência, e inimigos têm **Desvantagem** para atacar você.
* **Visão Verdadeira Completa** — *Ação Padrão | Toque | 1 hora*
  * O alvo enxerga a forma real de metamorfos, vê criaturas invisíveis, atravessa qualquer ilusão e enxerga no plano etéreo até 18m.
* **Oráculo das Marés** — *Ação Padrão | Pessoal | Instantânea*
  * Faz até **3 perguntas objetivas** ao Mestre sobre o desenrolar de uma missão ou perigo iminente, recebendo respostas verdadeiras em formato de visões claras.

---

### 3. Escola de Convocação

#### 1º Círculo (`1 PE`)
* **Passo Nebuloso** — *Ação Bônus | Pessoal | Instantânea*
  * Você se dissolve em névoa e reaparece em um espaço visível a até **9 metros**, sem provocar ataques de oportunidade.
* **Névoa Obscurecente** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Cria uma nuvem densa de 6m de raio que bloqueia totalmente a linha de visão (escuridão pesada) para quem está dentro ou olhando através dela.
* **Invocar Arma ou Ferramenta** — *Ação Bônus | Pessoal | 10 minutos*
  * Materializa em sua mão qualquer arma simples/marcial comum ou kit de ferramentas feito de energia sólida.

#### 2º Círculo (`3 PE`)
* **Correntes Dimensionais** — *Ação Padrão | Médio (18m) | Concentração (3 rodadas)*
  * Grilhões etéreos prendem 1 criatura (Teste de Resistência Física). Se falhar, fica *Imobilizada* (repete o teste no fim de cada turno).
* **Poço de Piche / Espinhos** — *Ação Padrão | Médio (18m) | Concentração (1 minuto)*
  * Transforma o solo em um raio de 4,5m em terreno difícil. Criaturas que começam o turno na área sofrem **2d6 de dano** (ácido ou perfurante).
* **Invocar Guardião Menor** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Invoca um espírito elemental ou construto menor em um espaço vazio. Ele age no seu turno, tem **20 PV, Defesa 14** e realiza um ataque corpo a corpo de **1d8 + seu Atributo-Chave**.

#### 3º Círculo (`5 PE`)
* **Portal Tático** — *Ação Padrão | Médio (18m) | 2 rodadas*
  * Abre dois portais interligados de 2m de diâmetro dentro do alcance. Aliados ou projéteis que entram em um saem instantaneamente pelo outro.
* **Tempestade de Estilhaços Invocados** — *Ação Padrão | Cone de 9m | Instantânea*
  * Materializa dezenas de lâminas espectrais no ar. Criaturas no cone fazem Teste de Resistência de Agilidade, sofrendo **5d6 de dano cortante** (metade se passarem).
* **Troca Espacial** — *Ação Bônus | Médio (18m) | Instantânea*
  * Você troca instantaneamente de posição com um aliado voluntário dentro do alcance (ou com um inimigo, caso ele falhe em um Teste de Resistência Mental).

#### 4º Círculo (`8 PE`)
* **Porta Dimensional em Grupo** — *Ação Padrão | Longo (60m) | Instantânea*
  * Você e até **4 aliados adjacentes** teleportam-se instantaneamente para qualquer ponto dentro do alcance, mesmo sem linha de visão direta.
* **Invocar Elemental Colossal** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Invoca um avatar elemental de grande porte (**65 PV, Defesa 16**). Ele ocupa 3x3m, bloqueia passagem e faz dois ataques por turno causando **2d8 + 4 de dano elemental** cada.
* **Prisão de Estase** — *Ação Padrão | Médio (18m) | Concentração (3 rodadas)*
  * Encapsula 1 criatura em um cubo de cristal dimensional (Teste de Resistência de Agilidade). Se falhar, fica *Paralisada* e totalmente isolada do mundo externo (não sofre nem causa dano) até o fim da magia.

---

### 4. Escola de Evocação

#### 1º Círculo (`1 PE`)
* **Mísseis Mágicos** — *Ação Padrão | Médio (18m) | Instantânea*
  * Dispara 3 dardos de força pura que atingem automaticamente (sem teste) um ou mais alvos, causando **1d4 + 1 de dano** cada. *(+1 PE: +2 dardos).*
* **Mãos Flamejantes** — *Ação Padrão | Cone de 4,5m | Instantânea*
  * Um leque de chamas irrompe de suas mãos (Teste de Resistência de Agilidade): causa **2d6 de dano de fogo** (metade se passar). *(+1 PE: +1d6).*
* **Onda Curativa** — *Ação Bônus | Curto (9m) | Instantânea*
  * Canaliza energia vital positiva em 1 aliado visível, recuperando **1d8 + Modificador do Atributo-Chave** em [[Pontos de Vida]]. *(+1 PE: +1d8).*

#### 2º Círculo (`3 PE`)
* **Relâmpago em Linha** — *Ação Padrão | Linha de 18m x 1,5m | Instantânea*
  * Dispara um raio elétrico perfurante (Teste de Resistência de Agilidade): causa **4d6 de dano elétrico** (metade se passar). Alvos com armadura metálica têm Desvantagem.
* **Esfera Flamejante** — *Ação Padrão | Médio (18m) | Concentração (1 minuto)*
  * Cria uma esfera de fogo de 1,5m de diâmetro. Como Ação Bônus em seus turnos, você pode movê-la 6m e colidir com um inimigo, causando **2d8 de dano de fogo** (Teste de Agilidade reduz à metade).
* **Raio Ardente** — *Ação Padrão | Médio (18m) | Instantânea*
  * Dispara 3 raios de fogo. Faça um Ataque Mágico para cada raio; cada acerto causa **2d6 de dano de fogo**.

#### 3º Círculo (`5 PE`)
* **Bola de Fogo** — *Ação Padrão | Longo (30m) | Instantânea*
  * Explode em um raio de **6 metros** (Teste de Resistência de Agilidade): causa **6d6 de dano de fogo** em todos na área (metade se passarem). *(+2 PE: +2d6).*
* **Pulso de Restauração** — *Ação Padrão | Raio de 6m (Pessoal) | Instantânea*
  * Libera energia revitalizante que cura **3d8 + Modificador do Atributo-Chave** em [[Pontos de Vida]] para você e até 4 aliados na área.
* **Lança de Gelo Perfurante** — *Ação Padrão | Longo (30m) | Instantânea*
  * Ataque Mágico contra 1 alvo: causa **5d8 de dano de frio** e o alvo fica *Imobilizado* pelo gelo até gastar uma Ação Padrão para se libertar (ou sofrer dano de fogo).

#### 4º Círculo (`8 PE`)
* **Corrente de Relâmpagos** — *Ação Padrão | Longo (30m) | Instantânea*
  * Um raio atinge um alvo principal e salta para até **3 outros inimigos** a até 9m dele. Todos fazem Teste de Agilidade, sofrendo **6d8 de dano elétrico** (metade se passarem).
* **Coluna de Fogo Solar** — *Ação Padrão | Longo (30m) | Instantânea*
  * Um pilar vertical de fogo sagrado/arcano (raio de 3m, altura 12m) desce dos céus (Teste de Agilidade): causa **4d6 de dano de fogo + 4d6 de dano radiante** (metade se passar).
* **Tempestade Glacial** — *Ação Padrão | Longo (30m) | Instantânea (terreno difícil por 2 rodadas)*
  * Granizo gigante cai em um raio de **9 metros** (Teste de Resistência Física): causa **6d8 de dano de impacto/frio** e deixa os alvos *Lentos* por 1 rodada.

---

### 5. Escola de Ilusão *(Inclui Charme e Manipulação Sensorial)*

#### 1º Círculo (`1 PE`)
* **Enfeitiçar Pessoa** — *Ação Padrão | Curto (9m) | 10 minutos*
  * Altera a percepção de 1 humanoide sobre você (Teste de Resistência Mental). Se falhar, ele o vê como um amigo confiável e não o atacará, a menos que você ou seus aliados o firam.
* **Imagem Silenciosa** — *Ação Padrão | Médio (18m) | Concentração (10 minutos)*
  * Cria a ilusão visual de um objeto, criatura ou parede de até 4,5m cúbicos. Interagir fisicamente ou passar em um teste de Percepção/Investigação revela a farsa.
* **Disfarce Ilusório** — *Ação Padrão | Pessoal | 1 hora*
  * Altera completamente sua aparência, roupas e voz. Concede **+5 em testes de Enganação/Disfarce** para se passar por outra pessoa.

#### 2º Círculo (`3 PE`)
* **Invisibilidade** — *Ação Padrão | Toque | Concentração (10 minutos)*
  * O alvo fica invisível. Ataques contra ele têm Desvantagem e seus ataques têm Vantagem. Encerra imediatamente se o alvo atacar ou conjurar magia.
* **Comando Irresistível** — *Ação Padrão | Curto (9m) | 1 rodada*
  * Você implanta uma sugestão hipnótica de uma palavra (*Fuja, Caia, Largue, Pare ou Aproxime-se*) na mente de 1 criatura (Teste de Resistência Mental). Se falhar, ela gasta o próximo turno obedecendo.
* **Reflexos Ilusórios** — *Ação Padrão | Pessoal | 1 minuto*
  * Cria **3 duplicatas** idênticas a você no seu espaço. Ao ser alvo de um ataque direto, role 1d4: em `1, 2 ou 3`, o ataque destrói uma cópia em vez de acertar você.

#### 3º Círculo (`5 PE`)
* **Padrão Hipnótico** — *Ação Padrão | Médio (18m) | Concentração (1 minuto)*
  * Cria um caleidoscópio de luzes giratórias em um cubo de 9m. Criaturas que olharem fazem Teste de Resistência Mental; se falharem, ficam *Fascinadas/Atordoadas* (sem ações e deslocamento 0) até sofrerem dano ou serem sacudidas por um aliado.
* **Terreno Ilusório** — *Ação Padrão | Longo (30m) | 1 hora*
  * Faz uma área de até 15m de raio parecer algo totalmente diferente (ex: disfarça um abismo como uma ponte segura, ou cria uma floresta falsa para emboscadas).
* **Invisibilidade Aprimorada** — *Ação Padrão | Toque | Concentração (1 minuto)*
  * Funciona como *Invisibilidade*, mas **não termina** quando o alvo ataca ou conjura magias.

#### 4º Círculo (`8 PE`)
* **Assassino Fantasmagórico** — *Ação Padrão | Médio (18m) | Concentração (3 rodadas)*
  * Cria uma ilusão letal visível apenas para 1 criatura (Teste de Resistência Mental). Se falhar, a vítima fica *Amedrontada* e sofre **4d10 de dano psíquico** no início de cada turno dela até passar no teste.
* **Sugestão em Massa** — *Ação Padrão | Médio (18m) | 1 hora*
  * Implanta uma diretriz mental razoável (ex: *"Voltem para suas casas e descansem"*) em até **5 criaturas** (Teste de Resistência Mental). Quem falhar abandona o combate para cumprir a sugestão.
* **Miragem Arcana** — *Ação Padrão | Longo (60m) | 10 minutos*
  * Cria uma ilusão completa com som, cheiro, temperatura e sensação tátil em uma área de 30m. A ilusão é tão real que pode criar pontes ilusórias capazes de suportar peso leve ou bloquear visão completamente.

---

### 6. Escola de Maldição *(Inclui Necromancia, Terror e Dominação)*

#### 1º Círculo (`1 PE`)
* **Toque Vampírico Menor** — *Ação Padrão | Toque | Instantânea*
  * Ataque Mágico corpo a corpo que causa **2d6 de dano sombrio/necrótico** e cura você em **metade do dano causado**.
* **Maldição da Fraqueza** — *Ação Bônus | Médio (18m) | Concentração (1 minuto)*
  * Amaldiçoa 1 alvo. Sempre que você acertar um ataque nele, causa **+1d6 de dano sombrio extra**, e o alvo sofre **-1 em testes de ataque**.
* **Aura de Terror** — *Ação Padrão | Cone de 4,5m | 1 rodada*
  * Libera uma onda de pavor sombrio (Teste de Resistência Mental). Quem falhar fica *Amedrontado* de [[Status]] e deve usar seu movimento para se afastar de você.

#### 2º Círculo (`3 PE`)
* **Raio do Enfraquecimento** — *Ação Padrão | Médio (18m) | Concentração (1 minuto)*
  * Um feixe negro drena o vigor do alvo (Teste de Resistência Física). Se falhar, o alvo causa **metade do dano** com ataques físicos e sofre **-2 na Defesa** (repete o teste no fim de cada turno).
* **Agonia Mental** — *Ação Padrão | Curto (9m) | 1 rodada*
  * Causa dor excruciante nos nervos de 1 criatura (Teste de Resistência Mental). Se falhar, sofre **3d8 de dano psíquico/sombrio** e fica *Atordoada* por 1 rodada.
* **Cegueira / Surdez Amaldiçoada** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Amaldiçoa os sentidos de 1 alvo (Teste de Resistência Física). Se falhar, fica *Cego* ou *Surdo* (à sua escolha) enquanto durar a magia.

#### 3º Círculo (`5 PE`)
* **Dominar Pessoa** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Subjuga a vontade de 1 humanoide (Teste de Resistência Mental). Se falhar, você assume o controle total das ações dele em combate. O alvo ganha um novo teste sempre que sofrer dano.
* **Praga Virulenta** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Infecta 1 alvo com uma maldição apodrecedora (Teste de Resistência Física). Sofre **3d6 de dano necrótico** por turno e, se morrer sob o efeito, a praga salta para um inimigo a até 3m.
* **Vórtice de Dreno Vital** — *Ação Padrão | Raio de 4,5m (Pessoal) | Instantânea*
  * Drena a energia de todos os inimigos adjacentes (Teste de Resistência Física): cada um sofre **4d6 de dano sombrio** (metade se passar), e você recupera **1d8 PV** para cada criatura que falhou no teste.

#### 4º Círculo (`8 PE`)
* **Dedo da Morte / Ruína** — *Ação Padrão | Médio (18m) | Instantânea*
  * Dispara uma lança de energia entrópica contra 1 criatura (Teste de Resistência Física). Causa **7d8 + 10 de dano sombrio** (metade se passar).
* **Palavra de Pavor e Submissão** — *Ação Padrão | Médio (18m) | 3 rodadas*
  * Profere uma maldição ancestral contra até **4 inimigos** (Teste de Resistência Mental). Quem falhar cai *Prostrado* (caído), larga o que estiver segurando e fica *Amedrontado* sem poder se levantar por 1 rodada.
* **Vínculo de Sofrimento** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Amaldiçoa 1 inimigo (Teste de Resistência Mental). Enquanto durar a magia, **50% de todo o dano que você sofrer** é transferido diretamente para esse alvo como dano sombrio.

---

### 7. Escola de Transmutação

#### 1º Círculo (`1 PE`)
* **Golpe Elemental** — *Ação Bônus | Toque | Concentração (1 minuto)*
  * Transmuta a lâmina ou ponta de uma arma em Fogo, Gelo ou Raio. Ataques com ela causam **+1d6 de dano elemental** e contam como mágicos.
* **Salto e Queda Suave** — *Reação ou Ação Bônus | Curto (9m) | 1 minuto*
  * Altera a gravidade sobre até 3 criaturas: anula completamente dano de queda e triplica a distância de salto dos alvos.
* **Pele de Pedra Menor** — *Ação Padrão | Toque | Concentração (10 minutos)*
  * Endurece a pele do alvo, concedendo **Redução de Dano (RD) 2** contra ataques físicos (cortante, perfurante e impacto).

#### 2º Círculo (`3 PE`)
* **Acelerar Reflexos** — *Ação Padrão | Toque | Concentração (1 minuto)*
  * O alvo ganha **+3m de deslocamento**, **+2 na Defesa** e pode realizar **1 Ação Bônus extra** por turno.
* **Aumentar / Reduzir** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Dobra o tamanho de um aliado (ganha **+1d4 de dano** em ataques corpo a corpo e Vantagem em testes de Força) ou encolhe um inimigo (Teste de Resistência Física; sofre **-1d4 no dano** e Desvantagem em Força).
* **Moldar Rocha e Metal** — *Ação Padrão | Toque | Instantânea*
  * Transforma até 1,5m cúbico de pedra ou metal comum em qualquer formato (abre passagens em paredes, derrete grades de prisão ou cria cobertura rápida).

#### 3º Círculo (`5 PE`)
* **Voo Arcano** — *Ação Padrão | Toque | Concentração (10 minutos)*
  * Altera a densidade corporal do alvo, concedendo deslocamento de **Voo de 12 metros**.
* **Velocidade Suprema** — *Ação Padrão | Toque | Concentração (1 minuto)*
  * O alvo age em velocidade sobre-humana: ganha **+1 Ação Padrão adicional** por turno (pode ser usada para fazer 1 ataque extra, disparar, desengajar ou usar item). Ao terminar, o alvo fica *Lento* por 1 rodada devido à exaustão.
* **Transformar em Fera (Metamorfose Menor)** — *Ação Padrão | Pessoal | Concentração (10 minutos)*
  * Você assume a forma de uma fera poderosa (urso, lobo atroz ou águia gigante), ganhando **40 PV temporários**, **Defesa 15** e ataques naturais de **2d6 + 3**.

#### 4º Círculo (`8 PE`)
* **Carne em Pedra** — *Ação Padrão | Curto (9m) | Concentração (1 minuto)*
  * Tenta petrificar 1 criatura (Teste de Resistência Física). Se falhar, fica *Restrita* enquanto seu corpo endurece; se falhar em 3 testes seguidos (1 por turno), torna-se uma estátua de pedra sólida (*Petrificada*).
* **Desintegrar** — *Ação Padrão | Médio (18m) | Instantânea*
  * Dispara um raio verde que reduz matéria a pó (Teste de Resistência de Agilidade). Se falhar, o alvo sofre **8d6 + 15 de dano de força**. Se zerar os PV com este dano, o alvo é completamente desintegrado. Destrói automaticamente criações mágicas como *Muralha de Força*.
* **Telecinese** — *Ação Padrão | Médio (18m) | Concentração (1 minuto)*
  * Você move objetos pesados (até 500 kg) ou criaturas pelo ar usando a mente. Contra uma criatura (Teste de Resistência Física), você pode erguê-la, deixá-la *Imobilizada* no ar e arremessá-la a até 9m, causando **3d6 de dano de impacto**.