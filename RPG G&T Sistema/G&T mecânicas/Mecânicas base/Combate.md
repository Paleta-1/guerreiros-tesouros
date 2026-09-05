---

---
Tags: #ataque #defesa #combate


O combate é um dos pilares mais importantes do RPG. Nós miramos em algo bem gameficado, é basicamente um RPG tático no papel. Primeiramente porque o autor aqui adora um RPG tático, e segundo porque essa é a parte onde os jogadores mais gostam de roubar, então fazê-la o mais técnica e simples é bom pra evitar isso.

## Grade:

Todo combate formal se passa dentro de uma grade, com cada quadrado dela tendo lado equivalente a 1,5m

Exemplo de grade 5x5 vazia:

![[Pasted image 20260818231449.png|325]]

Por padrão, um único personagem consegue caber em um quadrado da grade

Uma grade com 2 jogadores e 1 inimigo:

![[Pasted image 20260818232713.png|443]]

No entanto, em ocasiões especiais, como um construtor (ver [[Classe]]) carregando um personagem, arremessando ele em um quadrado que já possuía outro, ou dois personagens que decidiram se aconchegar no meio da batalha, pode ser que dois personagens ocupem o mesmo espaço. Nesse caso, a penalidade por isso pode ser decidida pelo mestre.
Sugestões:
- Ataques àquele quadrado acertam ambos os personagens (sempre verdadeiro para ataques em área, esta opção é para ataques de alvo único)
+ -5 em testes de ataque para os personagens naquele quadrado
+ Chance de acertar o outro personagem ao invés do alvo escolhido ao atacar (o outro personagem no quadrado deve fazer um teste de esquiva >= o teste de ataque daquele que ataca)
+ Chance de 25%, 50% ou 75% (você decide) de acertar o outro personagem ao invés do alvo escolhido ao atacar

Em batalhas muito caóticas, como uma briga generalizada, o mestre pode decidir ignorar a grade.

### Áreas de efeito na grade:

Para o combate fluir, é necessário se atentar às áreas de efeito de cada ação. existem alguns tipos de área de efeito, a principal delas é o:
- Diamante
	- Um diamante é feito a partir de um quadrado (considerado um diamante 0), e a cada número a mais no diamante é adicionado um quadrado em cada lado do quadrado central e eles são conectados diagonalmente (nota, se alguém entende melhor de matemática, explica essa lei de formação de um jeito melhor). O diamante é muito comumente usado pois é a forma que surge ao medir o alcance de um personagem (note que alcance em blocos = número do diamante)
	- Exemplos:
		
		Um jogador com alcance de um diamante de 0m (um único quadrado é considerado um diamante de 0m pois é apenas o quadrado que o próprio personagem está):
		
		![[Pasted image 20260818235152.png|293]]
		
		Um jogador com um alcance diamante de 1,5m (1 quadrado) (provavelmente está empunhando uma espada ou adaga, ou até mesmo desarmado)
		
		![[Diamante - range.png|294]]
		
		Um jogador com um alcance de um diamante 4,5m (3 quadrados) (provavelmente portando uma arma de média distância, como um chicote ou algo arremessável)
		
		![[Pasted image 20260818235804.png|303]]
		
	- Não necessariamente um diamante precisa ser um alcance, ele pode ser uma área de efeito
	- Exemplos:
		Um jogador conjurando uma magia de área de efeito de um diamante de 1,5m (1 quadrado) (área amarela) e acertando 2 inimigos:
		
		![[Pasted image 20260819002458.png|343]]
		
		
- Quadrado:
	- O quadrado é outra área muito comum, usada principalmente para magias e explosivos



### Alcance x Área de Efeito:
- O alcance e área de efeito são conceitos distintos que podem ser confundidos. O Alcance são os quadrados válidos que seu ataque *pode* afetar, a área de efeito são os quadrados que *de fato* são afetados pelo seu ataque. Basicamente, o alcance é onde você escolhe onde vai estar a área de efeito.
- Exemplos:
<<<<<<< main
	![[IMG_1021.jpeg]] 
	![[IMG_1018.jpeg]]
	
	
	
	
	
=======
	 ![[Diamante - range.png]]
>>>>>>> origin/main



## [[Armas]]:
Toda arma possui:
- Margem de ameaça: número mínimo no dado para ser considerado crítico (por padrão 20)
- Multiplicador de crítico: número que multiplica o dano quando o acerto é crítico
- Alcance: distância máxima que a arma consegue alcançar um inimigo (medida em quadrados; 1 quadrado = área de 1,5m por 1,5m)
	Alcance padrão de cada arma:
	- Desarmado, espadas, adagas: 1,5m (1 quadrado de alcance)
	- Lanças: 3m (2 quadrados de alcance)
	- Chicotes, objetos arremessáveis (frascos, facas, explosivos): 4,5m (3 quadrados de alcance)
	- Arcos, armas de fogo: 9m (6 quadrados de alcance)
## [[Armaduras]]:
Toda armadura possui:
- Defesa: quantidade de dano reduzida quando acertado (dano mínimo = 1)
- Penalidade de armadura: penalidade de testes de manobra e deslocamento (a cada 5 pontos de penalidade de armadura = -1 quadrado de deslocamento)

## Escudos:
Todo escudo possui:
- Pontos de vida (PV): quantidade de dano que o escudo pode levar antes de quebrar
- Defesa (Def): quantidade de dano reduzida quando o escudo é acertado (dano mínimo = 1)
- Tamanho do escudo: dimensões do escudo, afetam o peso e a chance de bloqueio; podem ser: pequenos, médios, grandes e gigantes
- Chance de bloqueio: chance de um ataque acertar o escudo ao invés do personagem; para calcular a chance de acerto, role 1D4;
	- Escudos pequenos: 25% de chance; valor necessário no D4 = 4
	- Escudos médios: 50% de chance; valor necessário no D4 = 3 ou mais
	- Escudos grandes: 75% de chance; valor necessário no D4 = 2 ou mais
	- Escudos gigantes: 100% de chance; bloqueio garantido
- Quanto maior o escudo, maior a penalidade de ataque, normalmente um personagem carregando um escudo gigante não pode nem mesmo usar outras armas
### Ataque e Defesa:
- Para atacar um inimigo, sua distância até ele deve ser menor ou igual ao alcance da sua arma.
- Você gasta uma ação padrão para atacar.
- Para saber se o ataque acertou: Role um teste de briga (ver [[Perícias|perícias]]), se o valor for igual ou superior à [[Esquiva|esquiva]] do alvo, o ataque acerta e você rola o dano
- Para rolar o dano:
	- Role o dano da sua arma
	- Some os bônus que tiver
	- Multiplique pelos multiplicadores
	- Subtraia do dano a defesa do alvo (se a defesa for igual ou superior ao dano, o dano causado não será 0 ou negativo, será 1; um ataque que acerta sempre causa no mínimo 1 de dano no alvo)
- Se puder fazer múltiplos ataques em um turno role o teste de briga e dano individualmente para cada ataque