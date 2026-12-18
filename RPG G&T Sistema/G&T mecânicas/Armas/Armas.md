Tags: #armas #combate 

# Armas
As armas de G&T são divididas em **categorias** (arquétipos). Cada categoria tem um perfil padrão: o atributo usado no teste, os dados de dano, a precisão, a taxa de crítico, as mãos e as propriedades. Cada arma específica pertence a uma categoria e usa o perfil dela, com no máximo uma variação (veja *Variações*).

As classes são proficientes em categorias, não em armas específicas.

## Como uma arma funciona
- **Teste de ataque:** 1d12 + dado do atributo da categoria + PRE (veja [[Status]]). O PRE soma AST ÷ 3 e o bônus da arma.
- **Dano:** dados da arma + DAN (VIG ÷ 2) + outros bônus, menos a DEF do alvo. Armas com a propriedade *Sem DAN* não somam o DAN.
- **Taxa de crítico (CRI):** valor mínimo no d12 natural para o ataque ser um crítico (nunca abaixo de 10). No crítico, a quantidade de dados de dano é dobrada. Veja [[Combate]].
- **Alcance:** em quadrados. Armas corpo a corpo têm alcance 1, a menos que a propriedade diga outra coisa.
- **Sem proficiência:** qualquer personagem pode usar uma arma de categoria em que não é proficiente, com −2 no teste de ataque.

## Categorias
| Categoria | Exemplos | Teste | Dano | PRE | CRI | Mãos | Propriedades |
| --------- | -------- | ----- | ---- | --- | --- | ---- | ------------ |
| **Simples** | Faca, porrete, tocha, ferramentas, desarmado | DES ou VIG | 1d4 | 0 | 12 | 1 | Qualquer personagem é proficiente |
| **Leves** | Adaga, espada curta, florete, sabre leve | DES | 1d6 | +1 | 11 | 1 | — |
| **Balanceadas** | Espada, cimitarra, maça, machado de guerra, katana | DES ou VIG | 1d8 (1d10 com duas mãos) | 0 | 12 | 1 ou 2 | — |
| **Pesadas** | Montante, machado grande, martelo de guerra | VIG | 1d12 | −1 | 12 | 2 | — |
| **Longas** | Lança, alabarda, glaive | DES ou VIG | 1d6 | 0 | 12 | 2 | Alcance 2 |
| **Arcos** | Arco curto, arco longo, funda | DES | 1d8 | 0 | 12 | 2 | Alcance 2 a 6 |
| **Bestas** | Besta leve, besta pesada | DES | 1d12 | 0 | 12 | 2 | Alcance 2 a 8 · Recarga · Sem DAN |
| **Pólvora** | Mosquete, bacamarte, pistola | DES | 2d8 | 0 | 12 | 2 | Alcance 2 a 10 · Linha reta · Recarga · Sem DAN |
| **Focos** | Cajado, varinha, orbe, tomo | VIG (corpo a corpo) | 1d4 | 0 | 12 | 1 | Foco |

**As armas de disparo formam uma escala:** quanto menos flexível, mais dano. O **arco** atira em qualquer direção e não precisa recarregar. A **besta** também atira em qualquer direção, mas precisa recarregar. A **arma de fogo** precisa recarregar e só atira em linha reta, mas causa o maior dano. Bestas e armas de fogo são mecânicas: não dependem da força do atirador (não somam DAN).

## Propriedades
- **Alcance N:** a arma ataca alvos a até N quadrados.
- **Alcance mínimo 2** (escrito "Alcance 2 a N"): a arma não pode atacar alvos adjacentes.
- **Linha reta:** só ataca alvos na mesma linha ou coluna do atacante (sem diagonais). A linha de visão segue as regras normais.
- **Recarga:** depois de disparar, a arma fica descarregada. Recarregar custa uma ação de movimento. Toda arma começa o combate carregada.
- **Sem DAN:** o dano não soma o DAN do atacante.
- **Arremessável:** a arma pode ser arremessada contra um alvo a até 3 quadrados. Depois, precisa ser recuperada.
- **Perfura-armadura:** o ataque ignora 2 de DEF do alvo.
- **Foco:** permite conjurar magias com a arma na mão. O bônus de qualidade da arma também vale para os testes de magia. Veja *Focos* abaixo.

## Variações
Para criar uma arma nova dentro de uma categoria, use o perfil padrão e faça **no máximo uma troca** de valor equivalente:
- **−1 degrau de dado** (d8 → d6) em troca de **+1 de PRE**, **−1 de CRI** ou **uma propriedade** (Arremessável, Alcance 2, Perfura-armadura).
- **+1 degrau de dado** em troca de **−1 de PRE**.
- **Usar duas mãos** vale **+1 degrau de dado** (já está embutido nas Balanceadas).

Os degraus de dado são: d4 → d6 → d8 → d10 → d12.

## Desarmado
Todo personagem pode atacar desarmado, como uma arma **Simples** (1d4). O [[Lutador]] tem regras próprias para lutar desarmado e para usar manoplas.

## Focos
Focos são as armas dos conjuradores. Além de permitirem conjurar com a arma na mão, focos de qualidade alta podem ter uma **magia gravada**: qualquer conjurador proficiente em Focos pode conjurá-la pagando o custo normal em PE, mesmo sem conhecê-la e mesmo que ela seja de outra escola. Só é possível conjurar a magia gravada em um patamar que o personagem já tenha liberado (veja [[Magias]]).

> [!warning] Pendente
> As regras de magias gravadas (qualidade mínima, runas) serão definidas junto com a progressão das armas. O [[Arsenal Arcano]] será convertido para estas regras (armas com a propriedade Foco) junto com o [[Guerreiro Arcano]].

## Munição
A munição de arcos, bestas e armas de fogo não é contada em combate. Considere que os atiradores repõem a munição entre as aventuras.

## Qualidade
A qualidade da arma segue a [[economia_do_sistema|economia]]:

| Qualidade | Efeito |
| --------- | ------ |
| Precária | −1 no teste de ataque e no dano |
| Comum | — |
| Refinada | +1 no teste de ataque |
| Artesanal de Mestre | +1 no teste de ataque e no dano. Aceita runas |
| Lendária | Propriedades únicas |

> [!warning] Pendente
> A progressão das armas (qualidades, runas, armas especiais como a besta de repetição) ainda será detalhada.

## Proficiências por classe
> [!info] Provisório
> As proficiências serão confirmadas na revisão de cada classe.

| Classe | Categorias |
| ------ | ---------- |
| [[Guerreiro]] | Simples, Leves, Balanceadas, Pesadas, Longas |
| [[Defensor]] | Simples, Leves, Balanceadas |
| [[Ladino]] | Simples, Leves |
| [[Guarda]] | Simples, Arcos, Bestas, Pólvora |
| [[Jóquei]] | Simples, Balanceadas, Longas |
| [[Lutador]] | Simples (e desarmado próprio) |
| [[Guerreiro Arcano]] | Simples, Leves, Balanceadas (e armas com a propriedade Foco) |
| [[Mago]] e [[Invocador]] | Simples, Focos |
| [[Arauto]] | Simples, Focos, Arcos |
| [[Artífice]] | Simples, Focos, Bestas, Pólvora |

## Lista de armas
| Arma | Categoria | Perfil |
| ---- | --------- | ------ |
| [[Adaga]] | Leves | 1d4 · PRE +1 · CRI 11 · 1 mão · Arremessável |
| [[Espada curta]] | Leves | 1d6 · PRE +1 · CRI 11 · 1 mão |
| [[Florete]] | Leves | 1d4 · PRE +1 · CRI 10 · 1 mão |
| [[Chicote]] | Leves | 1d4 · PRE +1 · CRI 11 · 1 mão · Alcance 2 |
| [[Cimitara\|Cimitarra]] | Balanceadas | 1d6 (1d8 com duas mãos) · CRI 11 |
| [[Maça de ferro]] | Balanceadas | 1d6 (1d8 com duas mãos) · Perfura-armadura |
| [[Machado de guerra]] | Balanceadas | 1d10 (1d12 com duas mãos) · PRE −1 |
| [[Katana]] | Balanceadas | 1d8 · CRI 11 · 2 mãos |
| Espada longa | Balanceadas | 1d8 (1d10 com duas mãos) |
| Montante | Pesadas | 1d12 · PRE −1 · 2 mãos |
| [[Martelo de guerra]] | Pesadas | 1d10 · PRE −1 · 2 mãos · Perfura-armadura |
| [[Lança]] | Longas | 1d6 · 2 mãos · Alcance 2 |
| Alabarda | Longas | 1d8 · PRE −1 · 2 mãos · Alcance 2 |
| [[Bastão de combate]] | Simples | 1d6 · 2 mãos |
| Arco curto / longo | Arcos | 1d8 · Alcance 2 a 6 |
| Besta leve | Bestas | 1d12 · Alcance 2 a 8 · Recarga · Sem DAN |
| Mosquete | Pólvora | 2d8 · Alcance 2 a 10 · Linha reta · Recarga · Sem DAN |
| Pistola | Pólvora | 2d6 · 1 mão · Alcance 2 a 6 · Linha reta · Recarga · Sem DAN |
| [[Manopla]] | (Lutador) | Para os demais personagens, conta como desarmado (Simples) |

> [!warning] Provisório
> Os números das armas de disparo ainda serão testados em mesa.
