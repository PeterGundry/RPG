---
publish: true
title: Regras da Casa — Combate Equilibrado (Anima Beyond Fantasy)
created: 2026-12-31T01:49:19.387Z
modified: 2026-12-31T01:53:50.470Z
tags:
  - rpg
  - anima-beyond-fantasy
  - regras-da-casa
  - combate
  - balanceamento
---




> [!abstract] Objetivo deste Documento
> Este conjunto de regras corrige a inflação matemática e o efeito. O foco é manter o **d100 relevante**, premiar **estratégia e trabalho em equipe** e evitar que pequenas diferenças na ficha destruam o equilíbrio da mesa.

---

## Bloco 1: Contenção de Escala (Teto Elástico)

O combate de *Anima* começa a quebrar quando a diferença fixa entre o Ataque de um lado e a Defesa do outro (**Δ = HA - HD**) ultrapassa a casa dos **±50 pontos**. As regras abaixo mantêm a matemática na zona saudável onde o dado e a tática decidem a luta.

### 1.1 Categorias de Bônus Não-Cumulativos

* **Como funciona no sistema original (RAW):** Bônus de fontes diferentes se acumulam livremente (Qualidade de Arma + Técnica de Ki + Arte Marcial + Magia de Buff + Poder Psíquico + Legado de Sangue + Posicionamento). Um personagem otimizado consegue empilhar +100 ou +120 pontos no mesmo golpe.
* **Como funciona nesta mesa:** Todo bônus extra aplicado sobre **Habilidade de Ataque (HA)** ou **Habilidade de Defesa (HD)** pertence a uma de **3 categorias**:
  1. **Equipamento:** Qualidade de arma/armadura, escudos, itens especiais e artefatos passivos.
  2. **Sobrenatural:** Técnicas de Ki, efeitos de Ki, Magias de Buff, Poderes Psíquicos, Legados de Sangue ativos e bônus ativos de Artes Marciais.
  3. **Tático:** Bônus de Contra-Ataque, efeitos de manobras preparadas ou modificadores situacionais excepcionais não convertidos em Vantagem.
  * **Regra de acúmulo:** Aplica-se apenas o **maior bônus de cada categoria** (bônus da mesma categoria não se somam).
  * **Teto Global:** A soma de **Equipamento + Sobrenatural** nunca pode ultrapassar **+50 pontos** em HA ou HD.
* **Por quê?** Uma diferença fixa de +50 já multiplica o dano esperado em \~14× no sistema original; passar disso transforma o combate em vitória automática e torna impossível para o Mestre equilibrar um encontro para o grupo inteiro. O teto mantém itens mágicos, Ki e magias fortes sem quebrar a curva do d100.
* **O que mexer na ficha e lembrar em mesa:**
  * **Separe Base de Bônus:** Anote na ficha sua **HA/HD Base** (PDs investidos + Modificador de Atributo + Bônus de Classe por nível) separada dos bônus de equipamento e poderes.
  * **Redistribuição de CM e Magias:** Se o personagem possui Técnicas de Ki ou buffs focados apenas em somar +70/+90 de Ataque/Defesa, **realoque esses Pontos de Conhecimento Marcial (CM) ou escolhas de magia** para efeitos que não batem no teto: *Dano Adicional, Redução de TA, Ataques Extras, Efeitos Elementais, Condições/Controle, Alcance ou Redução de Custo de Ki*.
  * **Atenção:** Bônus de **Dano Base** e **Iniciativa** não sofrem esse teto de +50 (apenas HA e HD).

---

### 1.2 Faixa de Equilíbrio na Mesa

* **Como funciona no sistema original (RAW):** Não existe controle de discrepância entre jogadores. Um Guerreiro focado em otimização pode facilmente ter 60 a 80 pontos a mais de HA/HD Base do que um híbrido ou personagem temático do mesmo nível.
* **Como funciona nesta mesa:** A diferença de **HA/HD Base** entre o combatente mais especializado do grupo e os demais personagens que participam do combate não deve ultrapassar **30 a 40 pontos**. Ao criar ou evoluir a ficha, usa-se a média do grupo como referência.
* **Por quê?** Quando o **Δ** entre os jogadores e os inimigos permanece dentro da janela de **-40 a +40**, todos conseguem acertar, defender e contribuir na mesma luta, sem que um único inimigo seja "fácil demais para um e impossível para o resto".
* **O que mexer na ficha e lembrar em mesa:**
  * **Na Criação e ao Subir de Nível:** Compare sua HA e HD Base com o restante da mesa antes de fechar a distribuição de PDs.
  * **Onde gastar os PDs excedentes:** Se você já atingiu o teto combinado para o nível, invista os PDs restantes em **Perícias Secundárias, PVs, Iniciativa, Artes Marciais, Acúmulo de Ki/Zeón, Resistências ou Módulos táticos** — isso deixa o personagem mais completo e versátil sem inflar o combate.

> [!tip] Faixa de Referência (HA/HD Base por Nível)
> É um guia de calibração (ajustável conforme o nível de poder da campanha), mas pode ser ignorado em situações específicas:
> - **Nível 1:** 70 – 110
> - **Nível 3:** 100 – 140
> - **Nível 5:** 130 – 170
> - **Nível 7:** 160 – 200

---

## Bloco 2: Reequilíbrio do Combate (Fórmulas e Extremos)

Estes ajustes corrigem diretamente as fórmulas do *Core Exxet* para eliminar combates travados em zero de dano, a armadilha do contra-ataque e as mortes instantâneas por sorte pura.

### 2.1 Absorção e Peso da Armadura (TA)

* **Como funciona no sistema original (RAW):** A absorção segue a fórmula `20 + (10 × TA)`. Contra um oponente equivalente (`Δ = 0`) usando TA 4 (Absorção 60), a chance de causar ao menos 10% de dano sem Rolagem Aberta é de apenas **4,65%**.
* **Como funciona nesta mesa:** A nova fórmula de Absorção é:
  > **Absorção = 10 + (5 × TA)**
  > *(Variante mais resistente, se a mesa preferir armaduras mais pesadas: `20 + (5 × TA)`)*
  * **Cálculo direto de `%Dano` (dispensa a Tabela de Combate impressa):**
    1. Calcule a Margem de Acerto: `Margem = Resultado do Ataque - Resultado da Defesa`.
    2. Subtraia a Absorção: `Sobra = Margem - Absorção`.
    3. Arredonde a `Sobra` **para baixo** até o múltiplo de 10 mais próximo. Esse número é a **porcentagem do Dano Base** causada. *(Se a Sobra for menor que 10, o golpe não causa dano).*
* **Por quê?** Em um duelo equilibrado (`Δ = 0`) contra TA 4, a chance de causar dano real sem depender de Rolagem Aberta salta de **4,65% para 18,3%** (ou **12,75%** na variante `20 + 5 × TA`). Armaduras pesadas continuam reduzindo drasticamente o dano final, mas os combates param de travar em rodadas seguidas de "0 de dano". Além disso, a conta mental fica mais rápida do que consultar a tabela do livro.
* **O que mexer na ficha e lembrar em mesa:**
  * **Anotação obrigatória na ficha:** Ao lado de cada uma das 7 TAs (COR, IMP, PER, CAL, FRI, ELE, ENE), deixe pré-calculada a sua **Absorção**. Exemplo: `COR 4 (Abs 30) | PER 2 (Abs 20)`.
  * **Abandone a Tabela de Combate do livro:** A tabela impressa do *Core Exxet* usa a fórmula antiga e **não se aplica mais**. Use sempre a subtração direta.
  * **Redução de TA (armas perfurantes, golpes especiais):** Continua funcionando exatamente igual — cada -1 na TA do alvo reduz a Absorção dele em 5 pontos.

> [!example] Exemplo Prático do Novo Cálculo de Dano
> Atacante tira **198** no Ataque. Defensor tira **120** na Defesa e tem **TA 4** (**Absorção 30**).
> 1. `Margem` = 198 - 120 = **78**
> 2. `Sobra` = 78 - 30 = **48**
> 3. Arredondando para baixo (múltiplo de 10) = **40% do Dano Base** da arma.

---

### 2.2 Contra-Ataque

* **Como funciona no sistema original (RAW):** Sempre que a Defesa vence o Ataque por apenas 1 ponto, o defensor ganha um Contra-Ataque imediato com bônus igual à metade da margem de vitória. Em duelos parelhos (`Δ = 0`), atacar primeiro gera **49,5% de chance de sofrer contra-ataque** contra menos de 5% de causar dano — tornando a iniciativa ofensiva a pior decisão possível.
* **Como funciona nesta mesa:**
  * O Contra-Ataque só é disparado se a Defesa vencer o Ataque por uma **margem mínima de 30 pontos** (`HD final - HA final ≥ 30`), **OU** se o defensor tiver declarado **Defesa Total** (postura exclusivamente defensiva) no turno.
  * O bônus do Contra-Ataque continua sendo metade da margem (arredondado para baixo em múltiplos de 5), mas com **limite máximo de +30** (contando na categoria de **Bônus Tático**).
* **Por quê?** Reduz o risco de contra-ataque em um duelo equilibrado pela metade (de **49,5% para 24,85%**). Atacar primeiro volta a ser viável, enquanto defender excepcionalmente bem ou adotar postura defensiva intencional continua rendendo uma resposta poderosa.
* **O que mexer na ficha e lembrar em mesa:**
  * **Nada muda na ficha.**
  * **Lembrete em combate:** Ao vencer uma defesa por 1 a 29 pontos sem estar em Defesa Total, você simplesmente **bloqueou ou esquivou com sucesso** — sem contra-ataque automático.

---

### 2.3 Rolagens Abertas e Falhas Críticas

* **Como funciona no sistema original (RAW):** Rolagem Aberta ativa em 90–100 (explodindo indefinidamente) e Falha Crítica ativa em 01–03 (rolando um `-1d100` extra). Como cada troca envolve dois dados, mais de 25% dos golpes sofrem distorções absurdas fora da curva, gerando mortes instantâneas aleatórias.
* **Como funciona nesta mesa:**
  * **Rolagem Aberta:** Ativa apenas em **95–100** e soma um valor extra fixo de **+50** *(ou **+1d50**, se a mesa preferir manter um toque de aleatoriedade)*, **sem explosão infinita**.
    * *Alternativa:* Manter o gatilho em **90–100**, mas sempre usando o bônus limitado (**+50 fixo** ou **+1d50**).
  * **Falha Crítica:** Mantém o gatilho em **01–03**, mas aplica uma penalidade fixa de **-50** no resultado (sem rolar `-1d100` adicional). Consequências narrativas leves ficam a critério do Mestre, sem anular completamente a luta por um único dado.
* **Por quê?** Mantém a emoção de tirar um extremo no dado (um salto ou queda de \~50 pontos já muda completamente uma troca de golpes), mas elimina a loteria de "morrer em um golpe porque o inimigo emendou duas abertas seguidas".
* **O que mexer na ficha e lembrar em mesa:**
  * **Maestria (Habilidade Base 200+):** Continua reduzindo a Falha Crítica para **01–02** e expande a margem de Rolagem Aberta (por exemplo, de 95–100 para **92–100**, ou soma **+10 extras** quando a Aberta ativar).
  * **Vantagens/Desvantagens de sorte (ex.: *Sortudo*, *Desafortunado*, *Inumanidade*):** Ajustar proporcionalmente com o Mestre (ex.: reduzir ou expandir a margem em 1–2 pontos, em vez de empilhar explosões).

---

### 2.4 Crítico Baseado nos PVs Máximos

* **Como funciona no sistema original (RAW):** Um Crítico dispara sempre que um único golpe causa dano superior a **50% dos PVs atuais** do alvo. Se um personagem de 160 PV cai para 60 PV, qualquer golpe de 31 de dano dispara Crítico e impõe penalidades pesadas em todas as ações, criando uma espiral da morte irrecuperável.
* **Como funciona nesta mesa:** Um Crítico só dispara quando um único golpe causa dano igual ou superior a **50% dos PVs Máximos** do alvo *(ou **40% dos PVs Máximos**, caso a mesa queira um tom um pouco mais letal)*.
* **Por quê?** Elimina a espiral da morte onde um personagem ferido vira alvo de críticos sucessivos por golpes fracos. Críticos voltam a representar golpes verdadeiramente devastadores que podem virar a luta em qualquer momento.
* **O que mexer na ficha e lembrar em mesa:**
  * **Novo campo fixo na ficha:** Anote seu **Limiar de Crítico** ao lado dos PVs Máximos. Exemplo: `PV Máx: 160 | Limiar de Crítico: 80`. Esse número fica fixo até você subir de nível ou alterar permanentemente seus PVs máximos.

---

### 2.5 Múltiplas Defesas Suavizadas

* **Como funciona no sistema original (RAW):** Defender múltiplos ataques no mesmo turno aplica penalidades cumulativas severas: `0 / -30 / -50 / -70 / -90`. Receber 4 ataques no mesmo turno transforma o 4º inimigo em um oponente com +70 de ataque efetivo (\~25× mais dano esperado).
* **Como funciona nesta mesa:** A escala de penalidade para defesas adicionais no mesmo turno passa a ser:
  * **1ª Defesa:** `0`
  * **2ª Defesa:** `-15`
  * **3ª Defesa:** `-30`
  * **4ª Defesa:** `-45`
  * **5ª Defesa em diante:** `-60` *(teto máximo de penalidade)*
* **Por quê?** Ser cercado ou enfrentar inimigos com ataques múltiplos continua sendo perigoso e taticamente relevante, mas deixa de ser uma execução automática em um único turno.
* **O que mexer na ficha e lembrar em mesa:**
  * **Habilidades que reduzem penalidade de Defesa Adicional** (como *Maestria em Defesa*, estilos de *Artes Marciais* ou vantagens específicas): em vez de usar a tabela antiga do livro, cada grau de melhoria simplesmente **ignora uma defesa extra antes de iniciar a penalidade** (ex.: 1ª e 2ª defesas com `0`, 3ª com `-15`, etc.) ou reduz cada degrau em 5 pontos (a combinar com o Mestre).

---

## Bloco 3: Protagonismo Tático (Estratégia > Planilha)

As regras deste bloco fazem com que posicionamento, leitura de combate e cooperação do grupo gerem vantagens reais sem precisar inflar os números das fichas.

### 3.1 Vantagem e Desvantagem (`2d100`)

* **Como funciona no sistema original (RAW):** O jogo usa uma tabela extensa de micro-modificadores posicionais (`+10`, `+20`, `-15`, `-30`), que são trabalhosos de consultar e irrelevantes perto de buffs sobrenaturais.
* **Como funciona nesta mesa:** Manobras posicionais e circunstâncias táticas relevantes concedem **Vantagem** ou impõem **Desvantagem**, substituindo a maioria dos micro-modificadores da tabela situacional:
  * **Vantagem:** Role **2d100** e fique com o **maior** resultado.
  * **Desvantagem:** Role **2d100** e fique com o **menor** resultado.
  * **Cancelamento:** Se houver fontes simultâneas de Vantagem e Desvantagem, elas se anulam (rolagem normal de `1d100`), independentemente de quantas fontes existam.
  * **Regra do Dado de Destino (Críticos e Abertas):** Antes de rolar os `2d100`, **apenas 1 dado designado** (um dado de cor diferente na mesa física, ou sempre o **1º dado rolado** no VTT/chat) pode ativar **Rolagem Aberta** ou **Falha Crítica**. O segundo dado serve apenas para comparar o valor numérico.
* **Por quê?**
  * Matematicamente, a Vantagem eleva a média do dado de **50,5 para 67,2** (ganho efetivo de **+16,7 pontos**) e derruba a chance de tirar um resultado desastroso (20 ou menos) de **20% para apenas 4%** — tudo isso **sem aumentar o teto numérico da ficha**.
  * A regra do Dado de Destino impede que a Vantagem dobre artificialmente a frequência de Rolagens Abertas.
* **Exemplos de gatilhos em mesa:**
  * *Concedem Vantagem:* Flanquear um oponente, terreno elevado relevante, ataque surpresa/emboscada, atacar alvo caído ou distraído por um aliado, explorar o ambiente de forma criativa.
  * *Impõem Desvantagem:* Lutar em terreno difícil/instável, visibilidade reduzida, estar caído, cercado ou sob efeito de manobras de controle.
* **O que mexer na ficha e lembrar em mesa:**
  * **Nada muda na ficha.**
  * **No VTT / Mesa física:** Combine com o grupo qual dado é o **Dado de Destino** logo no início da sessão (ex.: *"no roll20/Foundry/Discord, sempre o primeiro número da esquerda"*).

---

### 3.2 TAs Assimétricas (Design de Inimigos e Leitura de Combate)

* **Como funciona no sistema original (RAW):** Inimigos frequentemente possuem armaduras homogêneas (ex.: TA 5 ou 6 em quase todos os tipos), o que reduz o combate a repetir sempre o ataque de maior dano bruto.
* **Como funciona nesta mesa:** Inimigos relevantes e chefes são construídos com **assimetria proposital nas 7 TAs** (`COR, IMP, PER, CAL, FRI, ELE, ENE`), combinando resistências altas (TA 6–8) com **brechas claras** (TA 0–2) em 2 ou 3 tipos de dano.
* **Por quê?** Explorar uma brecha de TA 1 em vez de bater em TA 7 reduz a Absorção do inimigo de **45 para 15** — um ganho equivalente a **+30 de ataque gratuito** (ou +60 no sistema original), conquistado inteiramente por observação, troca de arma ou combinação elemental com aliados.
* **O que mexer na ficha e lembrar em mesa:**
  * **Para Jogadores:** Vale muito a pena carregar uma **arma secundária com tipo de dano diferente** (ex.: espada de Corte + adaga/lança de Perfuração ou martelo de Impacto) e investir em perícias de leitura (*Percepção, Valorização, Ocultismo, Conhecimento de Monstros*).
  * **Ação de Leitura em Combate:** O Mestre permite usar testes de conhecimento/observação durante o turno para revelar pontos fracos e brechas de TA dos inimigos.

---

### 3.3 Manobras de Abertura (Jogo em Equipe)

* **Como funciona no sistema original (RAW):** Manobras táticas como Desarmar, Derrubar, Agarrar e Apontar possuem penalidades muito altas (`-40` a `-80`), tornando-as matematicamente piores do que simplesmente atacar para causar dano.
* **Como funciona nesta mesa:** Manobras de controle têm penalidades acessíveis e geram efeitos diretos e claros até o **próximo turno do alvo** (ou até o próximo ataque indicado), transformando o combate em trabalho de equipe:

| Manobra | Como Resolver | Efeito Mecânico |
| :--- | :--- | :--- |
| **Finta / Distração** | Ataque (ou Enganação/Truque de Mãos) vs. Defesa do alvo (sem penalidade, não causa dano) | Impõe **Desvantagem** na próxima Defesa do alvo (contra você ou um aliado escolhido). |
| **Quebrar Guarda / Abrir Brecha** | Ataque com **-15** vs. Defesa do alvo (causa metade do dano se acertar) | Reduz a **TA do alvo em 2 pontos** (Absorção -10) contra todos os ataques até o próximo turno dele. |
| **Derrubar** | Ataque com **-20** vs. Defesa do alvo (não causa dano) | Alvo fica **Caído**: ataques corpo a corpo contra ele têm **Vantagem**; ele tem **Desvantagem** para atacar/defender até se levantar. |
| **Agarrar / Imobilizar** | Ataque com **-15** vs. Defesa do alvo (resistível por Força/Agilidade no turno dele) | Alvo não pode se mover e sofre **Desvantagem** nas defesas contra ataques de outros aliados. |
| **Cegar / Atordoar Brevemente** | Ataque com **-20** (areia, clarão, golpe no elmo) vs. Defesa do alvo | Impõe **Desvantagem** no próximo ataque e na próxima defesa do alvo. |

* **Por quê?** Permite que personagens com menos dano bruto ou HA menor sejam decisivos no combate, abrindo brechas para o golpe pesado do aliado, quebrando defesas de chefes e criando combos táticos reais.
* **O que mexer na ficha e lembrar em mesa:**
  * **Nada precisa mudar na ficha**, mas personagens com boas perícias de *Truque de Mãos, Atletismo, Combate Desarmado* ou *Artes Marciais* ganham muito mais utilidade em combate.

---

## Checklist de Revisão de Ficha (Para Jogadores)

Antes da primeira sessão com estas regras, revise cada item na sua ficha:

- [ ] **Separar HA e HD Base** dos bônus de Equipamento e Sobrenatural.
- [ ] **Verificar Teto de Bônus:** Conferir se a soma `Equipamento + Sobrenatural` respeita o limite de **+50** (apenas o maior de cada categoria vale).
- [ ] **Revisar Técnicas de Ki / Magias de Buff:** Realocar CM ou escolhas que ultrapassavam o teto de HA/HD para efeitos secundários (dano, redução de TA, controle, economia de Ki).
- [ ] **Alinhar Faixa da Mesa:** Checar se sua HA/HD Base está dentro da margem de 30–40 pontos em relação aos demais combatentes do grupo.
- [ ] **Pré-calcular Absorções:** Anotar `Abs = 10 + (5 × TA)` ao lado das suas 7 TAs.
- [ ] **Anotar Limiar de Crítico:** Escrever `50% dos PVs Máximos` (ou `40%`, conforme definido na mesa) ao lado dos seus PVs.
- [ ] **Revisar Equipamento Secundário:** Considerar carregar uma opção de dano alternativo (Corte / Impacto / Perfuração) para explorar TAs assimétricas.

---

## Escudo do Mestre — Referência Rápida

### Tabela Rápida de Absorção (`10 + 5 × TA`)

| TA | Absorção | Margem mínima p/ 10% de dano |
| :---: | :---: | :---: |
| **0** | 10 | 20 |
| **1** | 15 | 25 |
| **2** | 20 | 30 |
| **3** | 25 | 35 |
| **4** | 30 | 40 |
| **5** | 35 | 45 |
| **6** | 40 | 50 |
| **7** | 45 | 55 |
| **8** | 50 | 60 |
| **9** | 55 | 65 |
| **10** | 60 | 70 |

> [!info] Resumo de Consulta em 5 Segundos
> - **Bônus:** Maior de cada categoria (*Equip / Sobrenatural / Tático*); `Equip + Sobrenatural ≤ +50`.
> - **Dano:** `(Ataque - Defesa) - Absorção`, arredondado p/ baixo (múltiplo de 10) = `% do Dano Base`.
> - **Contra-Ataque:** Só com margem **≥ 30** (ou Defesa Total); bônus máx. **+30**.
> - **Rolagem Aberta:** **95–100** → **+50** (ou `+1d50`), sem explodir.
> - **Falha Crítica:** **01–03** → **-50** fixo.
> - **Crítico:** Dano ≥ **50% dos PVs Máximos**.
> - **Múltiplas Defesas:** `0 / -15 / -30 / -45 / -60` (teto `-60`).
> - **Vantagem / Desvantagem:** `2d100` (maior/menor); apenas o **Dado de Destino** gera Aberta ou Falha Crítica.