# Economia do Sistema

O sistema **Guerreiros & Tesouros** utiliza uma **moeda única** para todas as transações comerciais, recompensas de contratos e espólios. Não existem divisões em centavos ou moedas de metais diferentes (como cobre, prata ou ouro) — apenas a variação na quantidade acumulada.

> [!info] Unidade Monetária
> **Nome:** Moeda (sigla: **M** ou **$**) *(Nota: você pode substituir pelo nome oficial do seu cenário, como Marcos, Coroas ou Dracmas)*
> **Lastro Base (`1 M`):** O valor mínimo de comércio, equivalente ao item mais simples e barato disponível no mercado (como um pão rústico, uma fruta comum, uma tocha ou uma flecha de madeira). Todos os valores do sistema são **números inteiros**.

---

## 1. Custos do Dia a Dia e Serviços

Valores de referência para manutenção do personagem, viagens, hospedagem e serviços urbanos comuns.

| Categoria | Item / Serviço | Custo | Observações |
| :--- | :--- | :---: | :--- |
| **Alimentação** | Fruta, pão simples ou caneca de água/cerveja fraca | **1 M** | Unidade mínima de consumo |
| **Alimentação** | Refeição comum (ensopado, pão e bebida) | **3 M** | Padrão de taverna |
| **Alimentação** | Ração de viagem (1 dia) | **4 M** | Comida seca conservada (ocupa 0,5 espaço) |
| **Alimentação** | Banquete ou refeição nobre | **15 M** | Estabelecimentos de luxo |
| **Hospedagem** | Espaço no salão comum da estalagem (1 noite) | **2 M** | Dormir próximo à lareira |
| **Hospedagem** | Quarto simples em estalagem (1 noite) | **6 M** | Cama individual e tranca na porta |
| **Hospedagem** | Suíte luxuosa em estalagem (1 noite) | **25 M** | Inclui banho quente e duas refeições |
| **Transporte** | Estábulo e ração para montaria (1 dia) | **3 M** | Cuidados básicos |
| **Transporte** | Passagem de carroça ou balsa fluvial (por dia) | **5 M** | Viagem entre assentamentos próximos |
| **Transporte** | Passagem de navio mercante (por dia) | **15 M** | Viagem marítima de longa distância |
| **Serviços** | Mensageiro urbano (mesma cidade) | **2 M** | Entrega no mesmo dia |
| **Serviços** | Mensageiro regional (entre cidades) | **12 M** | Sujeito a riscos de estrada |
| **Serviços** | Mão de obra comum / carregador (1 dia) | **5 M** | Não entra em combate |
| **Serviços** | Cura mundana / tratamento médico básico | **10 M** | Estabiliza ferimentos e acelera descanso |

---

## 2. Itens Consumíveis e Utilitários

Itens de uso único ou com cargas limitadas, essenciais para sobrevivência em masmorras e recuperação de recursos (`Pontos de Vida` e `Pontos de Energia`).

| Item                              | Tipo          |   Custo   | Efeito / Uso                                                                  |
| :-------------------------------- | :------------ | :-------: | :---------------------------------------------------------------------------- |
| **Tocha**                         | Iluminação    |  **1 M**  | Ilumina 6m por 1 hora (pode ser usada como arma improvisada)                  |
| **Flecha / Virote comum (1 un.)** | Munição       |  **1 M**  | Munição padrão para arcos e bestas (aljava com 20 un. = **20 M**)             |
| **Giz ou Carvão (barra)**         | Utilitário    |  **1 M**  | Marcação de caminhos em masmorras                                             |
| **Bandagem Simples**              | Médico        |  **3 M**  | Concede +1 em testes de Medicina para estancar sangramento                    |
| **Óleo de Lanterna (frasco)**     | Iluminação    |  **4 M**  | Abastece uma lanterna por 6 horas ou cria área inflamável (3m)                |
| **Ração de Emergência (1 uso)**   | Sobrevivência |  **5 M**  | Evita penalidade de fome por 24 horas                                         |
| **Água Benta / Sal Purificado**   | Alquímico     | **15 M**  | Causa dano extra contra criaturas abissais ou mortos-vivos                    |
| **Antídoto Comum**                | Alquímico     | **20 M**  | Remove a condição *Envenenado* (venenos comuns)                               |
| **Poção de Cura Menor**           | Poção         | **25 M**  | Recupera **1d8 + 2 PV** (Ação Bônus para beber)                               |
| **Tônico de Energia Menor**       | Poção         | **30 M**  | Recupera **1d4 + 1 PE** (Ação Bônus para beber)                               |
| **Bomba de Fumaça**               | Alquímico     | **25 M**  | Cria nuvem densa de 4,5m de raio (escuridão leve/pesada) por 3 rodadas        |
| **Fogo Alquímico (frasco)**       | Alquímico     | **35 M**  | Arremesso: causa dano de fogo contínuo até o alvo gastar uma ação para apagar |
| **Poção de Cura Média**           | Poção         | **75 M**  | Recupera **2d8 + 4 PV** (Ação Bônus para beber)                               |
| **Tônico de Energia Médio**       | Poção         | **90 M**  | Recupera **2d4 + 2 PE** (Ação Bônus para beber)                               |
| **Elixir de Resistência**         | Poção         | **110 M** | Concede resistência a um tipo de dano elemental por 10 minutos                |

---

## 3. Equipamentos (Base, Material e Qualidade)

O valor final de qualquer arma, armadura, escudo ou ferramenta é calculado multiplicando seu **Preço Base** pelo modificador do **Material** utilizado e pela **Qualidade** da manufatura:

$$\text{Preço Final} = \text{Preço Base} \times \text{Material} \times \text{Qualidade}$$

*(Caso o cálculo resulte em número quebrado, arredonde sempre para baixo).*

### A. Preço Base por Tipo de Equipamento

Valores referentes a um equipamento padrão feito de ferro/aço comum (para armas e armaduras) ou madeira/couro padrão, com acabamento comum.

| Tipo de Equipamento | Exemplos do Sistema | Preço Base |
| :--- | :--- | :---: |
| **Arma Leve / Simples** | [[Adaga]], [[Bastão de combate]], [[Chicote]] | **15 M** |
| **Arma Marcial de 1 Mão** | [[Espada curta]], [[Cimitara]], [[Florete]], [[Maça de ferro]], [[Lança]], [[Manopla]] | **35 M** |
| **Arma Marcial Pesada / Técnica** | [[Machado de guerra]], [[Martelo de guerra]], [[Katana]] | **60 M** |
| **Arma à Distância** | Arco curto, Arco longo, Besta leve, Besta pesada | **45 M** |
| **Escudo Leve / Broquel** | Escudo pequeno de madeira ou metal | **20 M** |
| **Escudo Pesado / Torre** | Escudo grande de corpo inteiro | **50 M** |
| **Armadura Leve** | Acolchoada, Couro, Couro Batido | **30 M** |
| **Armadura Média** | Gibão de Peles, Cota de Malha, Peitoral de Aço | **85 M** |
| **Armadura Pesada** | Cota de Talas, Meia-Armadura, Armadura Completa | **200 M** |
| **Kits de Perícia / Ferramentas** | Kit de Ladinagem, Ferramentas de Ferreiro, Kit Médico | **40 M** |
| **Foco Arcano / Catalisador** | Cajado rúnico, Orbe de cristal, Grimório em branco | **55 M** |

---

### B. Modificadores por Material

O material define a resistência estrutural, o peso e a afinidade mágica do equipamento.

| Material | Multiplicador | Propriedade Mecânica Sugerida |
| :--- | :---: | :--- |
| **Madeira / Osso / Pedra** | **x0,5** | Frágil; sofre penalidade contra armas de metal ou quebra em falha crítica |
| **Bronze / Ferro Bruto** | **x0,8** | Pesado; +1 no espaço ocupado em [[Limite de Carga]] |
| **Aço Comum / Couro Curtido** | **x1,0** | Padrão do sistema (sem penalidades ou bônus adicionais) |
| **Aço Temperado / Couro de Fera** | **x2,0** | Durável; +1 na resistência contra quebra e redução de 1 no peso/espaço |
| **Prata Alquímica** | **x3,0** | Supera resistências de criaturas sombrias, licantropos e mortos-vivos |
| **Mithral (Metal Leve)** | **x5,0** | Reduz a categoria de peso da armadura em 1 nível; remove desvantagem em Furtividade |
| **Adamantina (Metal Pesado)** | **x6,0** | Ignora redução de dano de objetos/construtos; reduz dano crítico sofrido (em armaduras) |
| **Liga Arcana / Oricalco** | **x8,0** | Ideal para [[Arsenal Arcano]]; reduz em 1 PE o custo de canalização uma vez por turno |

---

### C. Modificadores por Qualidade da Mercadoria

A qualidade reflete a habilidade do artesão que produziu a peça.

| Qualidade | Multiplicador | Efeito Mecânico no Equipamento |
| :--- | :---: | :--- |
| **Precária / Enferrujada** | **x0,5** | **-1** em testes de ataque/dano (armas) ou **-1** na Defesa (armaduras). Quebra facilmente. |
| **Comum / Padrão** | **x1,0** | Desempenho normal de combate sem modificadores extras. |
| **Refinada / Obra-Prima** | **x2,5** | **+1** em testes de ataque (armas) ou reduz em 1 a penalidade de armadura/carga. |
| **Artesanal de Mestre** | **x5,0** | **+1** em ataque e dano (armas) ou **+1** na Defesa (armaduras). Aceita encaixes de runas. |
| **Relíquia / Lendária** | **x12,0+** | Item único de campanha; possui propriedades mágicas próprias e não pode ser comprado em lojas comuns. |

---

## 4. Exemplos Práticos de Precificação

Para facilitar a consulta rápida do Mestre e dos jogadores durante o comércio:

* **Adaga Precária de Ferro Bruto:** $15 \times 0,8 \times 0,5 = \mathbf{6\text{ M}}$ *(arma típica de bandidos de estrada).*
* **Espada Curta Comum de Aço:** $35 \times 1,0 \times 1,0 = \mathbf{35\text{ M}}$ *(equipamento padrão de um guarda).*
* **Katana Obra-Prima de Aço Temperado:** $60 \times 2,0 \times 2,5 = \mathbf{300\text{ M}}$ *(arma de um duelista experiente).*
* **Armadura Média de Mithral Comum:** $85 \times 5,0 \times 1,0 = \mathbf{425\text{ M}}$ *(equipamento avançado de nível intermediário).*
* **Martelo de Guerra de Adamantina (Mestre):** $60 \times 6,0 \times 5,0 = \mathbf{1.800\text{ M}}$ *(equipamento de elite de fim de campanha).*

---

## 5. Guia de Recompensas por Patamar (Referência para Contratos)

Para manter a economia equilibrada com a tabela acima, utilize esta referência ao definir pagamentos de [[Contratos]] e tesouros:

| Patamar de Nível | Recurso Inicial (Criação) | Recompensa por Contrato (por Jogador) | Equipamento Esperado |
| :--- | :---: | :---: | :--- |
| **Níveis 1 – 2** | **100 M** | **80 M – 150 M** | Equipamento Comum (x1,0) e consumíveis menores |
| **Níveis 3 – 4** | — | **200 M – 400 M** | Armas/Armaduras Refinadas ou de Aço Temperado |
| **Níveis 5 – 7** | — | **500 M – 1.200 M** | Materiais especiais (Prata, Mithral) e itens de Mestre |
| **Níveis 8+** | — | **1.500 M+** | Ligas Arcanas, Adamantina e Relíquias |