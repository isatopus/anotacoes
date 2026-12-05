# Lógica Proposicional para Concursos

### 1\. Introdução às Proposições

A base da lógica é a **Proposição Lógica**, definida como uma **oração declarativa** à qual se pode atribuir um, e somente um, dos dois valores lógicos: **Verdadeiro (V)** ou **Falso (F)**.

### O que NÃO é Proposição

Para ser proposição, a sentença não pode cair nos casos abaixo:

- **Frases Exclamativas:** "Que dia lindo!"
- **Frases Interrogativas:** "Qual seu nome?"
- **Frases Imperativas:** Ordens ou pedidos ("Faça isso", "Estude mais").
- **Frases Optativas:** Desejos ("Que Deus te abencoe").
- **Paradoxos:** Frases que se contradizem ("Esta frase é falsa").
- **Sentenças Abertas:** Expressões matemáticas ou frases com variáveis não definidas (x + 5 = 10 ou "Ele foi um grande jogador"). *Nota: O uso de quantificadores ("Todo", "Algum", "Existe") transforma sentenças abertas em proposições.*
- **Subjetividade:** Opiniões pessoais ("Maria é bonita").

### Princípios da Lógica Bivalente

1. **Identidade:** Uma proposição verdadeira é sempre verdadeira; uma falsa é sempre falsa.
2. **Não Contradição:** Uma proposição não pode ser V e F ao mesmo tempo.
3. **Terceiro Excluído:** Uma proposição ou é V ou é F, não existe uma terceira opção ("talvez"). ⸻

### 2\. Proposições Simples e Negação

- **Proposição Simples:** Aquela que não pode ser dividida em partes menores. Representada por letras (p, q, r).
- **Negação (\sim ou \neg):** Operador que inverte o valor lógico. - Se p é V, \sim p é F.
    - Se p é F, \sim p é V.
    - **Dupla Negação:** \sim(\sim p) é equivalente a p.
    - *Dica:* Cuidado com antônimos. A negação de "Ganhei" não é necessariamente "Perdi" (pode ser "Empatei"). O correto é "Não ganhei". ⸻

### 3\. Proposições Compostas e Conectivos

São formadas pela união de proposições simples através de conectivos lógicos. O valor lógico depende dos valores das partes componentes.

**Tabela Resumo dos Conectivos (Item mais cobrado!)**

| Conectivo                                             | Nome                                                  | Símbolo                                               | Regra de Ouro (DECORE ISTO)                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| e                                                     | Conjunção                                             | \\land                                                | Verdadeira apenas se TUDO for V.                      |
| ou                                                    | Disjunção Inclusiva                                   | \\lor                                                 | Falsa apenas se TUDO for F.                           |
| ou... ou                                              | Disjunção Exclusiva                                   | \\underline{\\lor}                                    | Verdadeira se os valores forem DIFERENTES.            |
| se... então                                           | Condicional                                           | \\rightarrow                                          | Falsa apenas no caso V \\rightarrow F (Vera Fischer). |
| se e somente se                                       | Bicondicional                                         | \\leftrightarrow                                      | Verdadeira se os valores forem IGUAIS.                |

### Detalhes Importantes dos Conectivos:

- **Conjunção ("e"):** Palavras como "mas", "porém", "contudo", "entretanto" funcionam como o conectivo "e". - Ex: "Estudei, mas não passei" = p \land \sim q.
    - "Nem" = "e não" (Conjunção + Negação).

- **Disjunção Inclusiva ("ou"):** Basta um ser verdade para a frase ser verdadeira.
- **Condicional ("Se..., então..."):**- p \rightarrow q: p é condição **suficiente** para q; q é condição **necessária** para p.
    - A ordem importa! p \rightarrow q **não** é igual a q \rightarrow p (recíproca).
    - Sinônimos: "Como p, q", "p implica q", "Quando p, q", "p somente se q".

- **Bicondicional ("...se e somente se..."):** Equivalente a (p \rightarrow q) \land (q \rightarrow p). É condição necessária **e** suficiente. ⸻

### 4\. Conversão da Linguagem Natural

Para transformar frases em símbolos, deve-se respeitar a **Ordem de Precedência** dos operadores:

1. Negação (\sim)
2. Conjunção (\land)
3. Disjunção (\lor)
4. Condicional (\rightarrow)
5. Bicondicional (\leftrightarrow)

*Dica:* Se não houver pontuação (vírgulas) definindo a ordem, siga a precedência acima. O termo "Não é verdade que..." geralmente nega a proposição composta inteira que vem a seguir.  
⸻

### 5\. Tabela-Verdade

A tabela-verdade esgota todas as possibilidades de valores lógicos.

- **Número de Linhas:** O número de linhas de uma tabela verdade é dado por **2^n**, onde n é o número de proposições simples **distintas**. - Exemplo: Uma proposição com p, q, r terá 2^3 = 8 linhas.
    - *Atenção:* A negação (\sim) não aumenta o número de linhas. ⸻

### 6\. Tautologia, Contradição e Contingência

- **Tautologia:** Proposição composta que é **sempre Verdadeira**, independentemente dos valores das proposições simples. - Exemplo clássico: p \lor \sim p (Princípio do terceiro excluído).

- **Contradição:** Proposição composta que é **sempre Falsa**. - Exemplo clássico: p \land \sim p (Princípio da não contradição).

- **Contingência:** Proposição que pode ser Verdadeira ou Falsa (depende dos valores de entrada). A maioria das proposições são contingências.

**Método de Resolução (Prova por Absurdo):**  
Para verificar se algo é Tautologia sem fazer a tabela inteira, tente "forçar" o resultado a ser Falso. Se você chegar a um absurdo (como p sendo V e F ao mesmo tempo), então é impossível ser falsa, logo, é Tautologia.

### 7\. Implicação Lógica (p \Rightarrow q)

Dizemos que a proposição P implica a proposição Q (P \Rightarrow Q) quando a condicional P \rightarrow Q for uma **Tautologia** (sempre verdadeira).

## Resumo: Equivalências Lógicas e Álgebra de Proposições

Este resumo aborda os conceitos fundamentais de Equivalência Lógica e Álgebra de Proposições, com foco nas regras mais cobradas em concursos públicos.

### O que é Equivalência Lógica?

Duas proposições **A** e **B** são equivalentes quando apresentam a **mesma tabela-verdade**. Ou seja, para todas as combinações de valores lógicos das proposições simples, os resultados finais de A e B são idênticos.

- **Símbolos:** \Leftrightarrow ou \equiv
- **Conceito Informal:** Duas frases que dizem a mesma coisa, mas com estruturas diferentes.
- **Atenção:** Equivalência é diferente de igualdade textual. A frase muda, mas o sentido lógico permanece. ⸻

### 1\. Equivalências Lógicas Fundamentais (As mais cobradas)

Existem três estruturas clássicas que correspondem à grande maioria das questões de prova envolvendo a condicional ("Se... então").

### A. Contrapositiva da Condicional (A "Rainha" das provas)

É a forma de reescrever o "Se... então" mantendo o "Se... então".

- **Regra:** Invertem-se as posições do antecedente e do consequente e **negam-se** ambos.
- **Fórmula:** p \rightarrow q \equiv \sim q \rightarrow \sim p
- **Exemplo:** "Se chove, então molha" \equiv "Se não molha, então não chove".
- **Erro comum:** p \rightarrow q **NÃO** é equivalente a \sim p \rightarrow \sim q.

### B. Transformação da Condicional em Disjunção ("Neymar")

Transforma o "Se... então" em "Ou".

- **Regra:** **N**ega a primeira, coloca **ou**, **m**antém a segunda (Mnemônico: **N**e**y**mar ou "Nega-Ou-Mantém").
- **Fórmula:** p \rightarrow q \equiv \sim p \vee q
- **Exemplo:** "Se estudo, passo" \equiv "Não estudo ou passo".

### C. Transformação da Disjunção em Condicional

O caminho inverso da regra anterior.

- **Regra:** Nega o primeiro termo, troca o "ou" pelo "se... então", mantém o segundo.
- **Fórmula:** p \vee q \equiv \sim p \rightarrow q

### D. Equivalência da Bicondicional ("Se, e somente se")

A bicondicional equivale a "ir e voltar" com a condicional.

- **Fórmula:** p \leftrightarrow q \equiv (p \rightarrow q) \wedge (q \rightarrow p) ⸻

### 2\. Equivalências Provenientes da Negação (Leis de De Morgan e Outras)

Muitas questões pedem a **negação** de uma frase. Ao negar uma proposição composta, geramos uma nova proposição logicamente equivalente à negação da original.

### A. Dupla Negação

A negação da negação é a afirmação.

- **Fórmula:** \sim(\sim p) \equiv p

### B. Leis de De Morgan (Negação do "E" e do "OU")

- **Negação da Conjunção (E):** Nega tudo e troca "E" por "OU". - \sim(p \wedge q) \equiv \sim p \vee \sim q

- **Negação da Disjunção (OU):** Nega tudo e troca "OU" por "E". - \sim(p \vee q) \equiv \sim p \wedge \sim q

### C. Negação da Condicional (Regra do "MANÉ")

Para negar "Se... então", você **jamais** usa outro "Se... então".

- **Regra:** **MA**ntém a primeira **E** **NE**ga a segunda.
- **Fórmula:** \sim(p \rightarrow q) \equiv p \wedge \sim q
- **Exemplo:** Negação de "Se bebo, não dirijo" é "Bebo **e** dirijo".

### D. Negação da Bicondicional

A negação do "se, e somente se" transforma-se em uma Disjunção Exclusiva ("Ou... ou").

- **Fórmula:** \sim(p \leftrightarrow q) \equiv p \underline{\vee} q
- **Forma alternativa:** \sim(p \leftrightarrow q) \equiv (p \wedge \sim q) \vee (q \wedge \sim p)

### E. Negação da Disjunção Exclusiva

A negação do "Ou... ou" é a Bicondicional.

- **Fórmula:** \sim(p \underline{\vee} q) \equiv p \leftrightarrow q ⸻

### 3\. Álgebra de Proposições

O uso de propriedades para simplificar expressões lógicas complexas. Útil para resolver questões mais rapidamente sem montar tabelas-verdade gigantes.

### Principais Propriedades

1. **Propriedade Comutativa:**- A ordem dos fatores não altera o resultado para \wedge, \vee, \leftrightarrow, \underline{\vee}.
    - **Importante:** A condicional (p \rightarrow q) **NÃO** é comutativa (p \rightarrow q \neq q \rightarrow p).

2. **Propriedade Associativa:**- Se os conectivos são iguais, podemos mudar os parênteses de lugar.
    - (p \wedge q) \wedge r \equiv p \wedge (q \wedge r)
    - (p \vee q) \vee r \equiv p \vee (q \vee r)

3. **Propriedade Distributiva:**- Funciona como a multiplicação na matemática.
    - **Do "E" em relação ao "OU":** p \wedge (q \vee r) \equiv (p \wedge q) \vee (p \wedge r)
    - **Do "OU" em relação ao "E":** p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)

### Propriedades Auxiliares ("Bônus")

- **Identidade:**- p \wedge V \equiv p (E com verdade depende de p)
    - p \vee F \equiv p (Ou com falso depende de p)
    - p \vee V \equiv V (Ou com verdade dá sempre verdade - Tautologia)
    - p \wedge F \equiv F (E com falso dá sempre falso - Contradição)

- **Idempotência:**- p \wedge p \equiv p
    - p \vee p \equiv p

- **Absorção:**- p \vee (p \wedge q) \equiv p
    - p \wedge (p \vee q) \equiv p ⸻ **Resumo Prático para Provas**

| Estrutura Original                    | Equivalência / Negação                | Regra Prática                         |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Equivalência de p \\rightarrow q      | \\sim q \\rightarrow \\sim p          | Contrapositiva: Inverte e nega tudo.  |
| Equivalência de p \\rightarrow q      | \\sim p \\vee q                       | Neymar: Nega a 1ª OU Mantém a 2ª.     |
| Negação de p \\wedge q                | \\sim p \\vee \\sim q                 | De Morgan: Nega tudo, troca E por OU. |
| Negação de p \\vee q                  | \\sim p \\wedge \\sim q               | De Morgan: Nega tudo, troca OU por E. |
| Negação de p \\rightarrow q           | p \\wedge \\sim q                     | MANÉ: Mantém a 1ª E Nega a 2ª.        |

> **Dica final:** Sempre verifique se a questão pede a **equivalência** (mesmo sentido lógico) ou a **negação** (sentido oposto). Confundir essas duas operações é o erro mais comum em Raciocínio Lógico.

## Resumo de Matemática e Raciocínio Lógico: Proposições Quantificadas e Diagramas Lógicos

Este resumo consolida os conceitos fundamentais de proposições quantificadas e diagramas lógicos, focando na teoria essencial e nas armadilhas mais comuns exploradas pelas bancas examinadoras, especialmente a FCC.  
⸻

### 1\. Introdução: Sentenças Abertas

Para compreender proposições quantificadas, primeiro distinguimos entre sentenças abertas e fechadas (proposições).

- **Sentenças Abertas:** Expressões que possuem um **termo variável**. Não é possível atribuir um valor lógico (V ou F) sem saber o valor da variável. - *Exemplo:* x + 10 = 50 (Depende de x).
    - *Exemplo:* "Ele é careca" (Depende de quem é "ele").

- **Sentenças Fechadas (Proposições):** É possível julgar como Verdadeira ou Falsa. - *Exemplo:* 40 + 10 = 50 (Verdadeira).
    - **Atenção:** Se a variável desaparece durante a resolução matemática (ex: 0 \cdot x = 0), a sentença é fechada, pois o resultado independe da variável.

**Transformação:** Podemos transformar uma sentença aberta em proposição de duas formas:

1. Atribuindo um valor à variável.
2. Utilizando **Quantificadores**. ⸻

### 2\. Proposições Quantificadas

Os quantificadores transformam sentenças abertas em proposições lógicas. Existem dois tipos principais:

### A. Quantificador Universal (\forall)

- **Termos:** "Todo", "Para todo", "Qualquer", "Nenhum" (universal negativo).
- **Ideia:** Generalização total.
- *Exemplo:* \forall x, x+10=50 ("Para todo x, x mais 10 é igual a 50"). Valor lógico: Falso.

### B. Quantificador Existencial (\exists)

- **Termos:** "Existe", "Algum", "Pelo menos um", "Há".
- **Ideia:** Existência de pelo menos um caso que satisfaça a condição.
- *Exemplo:* \exists x : x+10=50 ("Existe um x tal que x mais 10 é igual a 50"). Valor lógico: Verdadeiro. ⸻

### 3\. Negação de Proposições Quantificadas (Tópico Mais Cobrado)

Este é o ponto crucial do tema. O erro mais comum é tentar negar um universal com outro universal (ex: negar "todo" com "nenhum"). **Isso está errado.**

A regra geral é: **Troca-se o quantificador (Universal \leftrightarrow Existencial) e NEGA-SE o predicado (o verbo/ação).**

**Tabela de Negação**

| Proposição Original                                                          | Como Negar (Passo a Passo)                                                   | Exemplo de Negação                                                           |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Todo A é B                                                                   | 1\. Troque "Todo" por "Algum"   
 2\. Negue o verbo ("não é")                | Algum A não é B   
 (ou "Pelo menos um A não é B")                           |
| Algum A é B                                                                  | 1\. Troque "Algum" por "Nenhum"   
 2\. O verbo já fica negado pelo "Nenhum" | Nenhum A é B   
 (ou "Todo A não é B")                                       |
| Nenhum A é B                                                                 | 1\. Troque "Nenhum" por "Algum"   
 2\. Mantenha o verbo afirmativo          | Algum A é B   
 (ou "Pelo menos um A é B")                                   |
| Algum A não é B                                                              | 1\. Troque "Algum" por "Todo"   
 2\. Negue o "não é" (vira "é")             | Todo A é B                                                                   |

> **Cuidado:**

- A negação de "Todo homem é fiel" **NÃO** é "Nenhum homem é fiel". A negação correta é "**Algum** homem **não** é fiel".
- Para negar "Nenhum", basta furar a regra com um único exemplo: "Algum é". ⸻

### 4\. Proposições Categóricas e Equivalências

As proposições categóricas relacionam classes ou categorias. Elas são classificadas por **Qualidade** (Afirmativa/Negativa) e **Quantidade** (Universal/Particular).

### Classificação (Formas A, E, I, O)

- **A (Universal Afirmativa):** Todo S é P.
- **E (Universal Negativa):** Nenhum S é P.
- **I (Particular Afirmativa):** Algum S é P.
- **O (Particular Negativa):** Algum S não é P.

### Equivalência Lógica Importante

Muitas questões pedem a equivalência do "Todo". Lembre-se que uma proposição categórica universal pode ser escrita como uma condicional (Se... então).

- **Proposição:** "Todo brasileiro é patriota."
- **Equivalência Condicional:** "Se é brasileiro, então é patriota." (P \to Q)
- **Contrapositiva (Equivalência Real):** "Se **não** é patriota, então **não** é brasileiro." (\sim Q \to \sim P)

> **Dica de Prova:** Se a questão pedir equivalência de "Todo A é B", procure nas alternativas: "Quem não é B, não é A".

⸻

### 5\. Diagramas Lógicos

O uso de desenhos (Círculos de Euler) é a melhor ferramenta para resolver questões de argumentação e inferência.

1. **Todo A é B:** O conjunto A está **dentro** do conjunto B. - *Nota:* Nem todo B é A.

2. **Nenhum A é B:** Os conjuntos são **disjuntos** (separados). Não há intersecção.
3. **Algum A é B:** Os conjuntos se **cruzam** (intersecção). Existe pelo menos um elemento comum.
4. **Algum A não é B:** Foca na parte do conjunto A que está **fora** da intersecção com B. ⸻

### 6\. Validade de Argumentos com Diagramas

Para testar se um argumento é válido:

1. Desenhe as premissas usando diagramas (círculos).
2. Se houver premissas com "Algum" (ambiguidade), desenhe todas as possibilidades ou o "pior cenário".
3. Verifique se a conclusão é **necessariamente** verdadeira em todos os desenhos possíveis.
4. Se existir um único desenho onde as premissas funcionam mas a conclusão falha, o argumento é **inválido**.

### Exemplo Típico de Análise:

- *Premissas:* "Todo A é B" e "Todo C é B".
- *Conclusão proposta:* "Todo A é C?"
- *Análise:* A está dentro de B. C está dentro de B. Mas A e C podem estar separados dentro de B. Logo, a conclusão não é garantida. Argumento Inválido.

### Estratégias para Questões:

- **Termos "Traiçoeiros":** Fique atento a termos como "apenas", "somente", "garante-se". Geralmente tornam a alternativa errada em diagramas abertos.
- **Negação de Conjunção (e):** Se a proposição quantificada vier composta ("Todo A é B **e** Nenhum C é D"), para negar, usa-se a Lei de De Morgan: Nega a primeira **OU** nega a segunda.

## Resumo: Lógica de Proposições e Argumentação

Este resumo abrange a resolução de questões clássicas de conectivos lógicos e a teoria completa de Lógica de Argumentação, com ênfase nos métodos de validação e itens mais cobrados em provas.  
⸻

### 1\. Conectivos Lógicos: Questões Clássicas

Este tipo de questão apresenta um conjunto de afirmações (premissas) e pede uma conclusão necessariamente verdadeira.

### Estratégia de Resolução (4 Etapas)

Para resolver essas questões com agilidade, não se deve analisar o contexto (texto), mas sim a estrutura lógica.

1. **Identificar os "Formatos Fáceis":** Busque afirmações que entregam o valor lógico de imediato.
2. **Simbolizar:** Transforme o texto em linguagem proposicional (A \to B, A \land B, etc.).
3. **Obter Valorações:** Determine V ou F para cada proposição simples.
4. **Verificar a Resposta:** Encontre a alternativa que resulta em uma verdade.

### Os "Formatos Fáceis" (Pontos de Partida)

As afirmações do enunciado são assumidas como **Verdadeiras** (exceto se dito o contrário). Deve-se começar a resolução por:

- **Proposição Simples:** Se afirmam "Pedro é alto", então P = V. Se afirmam "Pedro não é alto", então P = F.
- **Conjunção Verdadeira (P \land Q = V):** Obriga que **ambas** sejam verdadeiras.
- **Disjunção Inclusiva Falsa (P \lor Q = F):** Obriga que **ambas** sejam falsas (único caso da tabela).
- **Condicional Falsa (P \to Q = F):** Obriga o caso "Vera Fischer", ou seja, P=V e Q=F.

> **Dica Estratégica:** O domínio das tabelas-verdade é pré-requisito absoluto. Se houver ambiguidades (ex: duas possibilidades para uma variável), teste as alternativas ou procure contradições.

⸻

### 2\. Lógica de Argumentação: Conceitos Iniciais

Um **Argumento** é a relação entre premissas (hipóteses) que dão suporte a uma conclusão (tese).

- **Argumentos Dedutivos:** Não produzem conhecimento novo; a conclusão já está implícita nas premissas. É o foco da lógica formal.
- **Premissas:** Proposições consideradas verdadeiras para fins de teste.

### Validade x Veracidade (Item Muito Cobrado)

É crucial distinguir a *forma* do *conteúdo*:

- **Validade:** Propriedade do **Argumento**. Um argumento é válido se, ao assumirmos as premissas como verdadeiras, a conclusão for **necessariamente verdadeira**.
- **Veracidade:** Propriedade das **Proposições**. Sentenças podem ser verdadeiras ou falsas no mundo real.

**Regra de Ouro da Validade:**

> Um argumento é **INVÁLIDO** (falácia) se existe a possibilidade de as **Premissas serem Verdadeiras** e a **Conclusão ser Falsa**.

- Premissas V + Conclusão V \rightarrow Pode ser Válido ou Inválido.
- Premissas F + Conclusão V/F \rightarrow Pode ser Válido ou Inválido.
- **Premissas V + Conclusão F \rightarrow SEMPRE INVÁLIDO.** ⸻

### 3\. Silogismo Categórico

Argumentos formados por proposições categóricas (Todo, Algum, Nenhum).

### Estrutura

- **Termo Maior:** Predicado da conclusão.
- **Termo Menor:** Sujeito da conclusão.
- **Termo Médio:** Aparece nas premissas, mas **nunca** na conclusão (faz a ligação).

### Regras de Validade (Principais)

1. O termo médio deve ser universal (distribuído) pelo menos uma vez.
2. De duas premissas negativas, nada se conclui.
3. De duas premissas particulares, nada se conclui.
4. A conclusão segue sempre a parte **mais fraca** (se houver premissa negativa, conclusão negativa; se houver particular, conclusão particular). ⸻

### 4\. Métodos de Verificação de Validade

Existem cinco métodos principais para testar se um argumento é válido. A escolha depende do formato da questão.

### A. Método dos Diagramas Lógicos

- **Uso:** Argumentos categóricos ("Todo A é B", "Algum B é C").
- **Como fazer:** Desenhe as premissas. Se a conclusão estiver garantida pelo desenho, é válido. Se houver um desenho possível onde as premissas funcionam mas a conclusão falha, é inválido.

### B. Método da Tabela-Verdade

- **Uso:** Argumentos hipotéticos pequenos.
- **Lógica:** O argumento é válido se a condicional (Premissa\_1 \land Premissa\_2 \dots) \to Conclusão for uma **Tautologia**.

### C. Método das Premissas Verdadeiras (Caminho "Para Frente")

- **Uso:** Semelhante às "questões clássicas".
- **Como fazer:** Assuma que todas as premissas são **V**. Descubra os valores lógicos das proposições simples. Verifique se a conclusão é forçada a ser **V**.

### D. Método da Conclusão Falsa (Caminho "Para Trás" - Muito Poderoso)

- **Uso:** Quando a conclusão é uma proposição simples ou condicional. Ideal para provas estilo "Certo/Errado".
- **Como fazer:**1. **Chute que o argumento é inválido:** Assuma Premissas = V e **Conclusão = F**.
    2. Tente encontrar valores lógicos que sustentem essa situação.
    3. Se conseguir (sem contradição), o argumento é de fato **INVÁLIDO**.
    4. Se encontrar uma contradição (ex: uma premissa obrigatória vira F), o argumento é **VÁLIDO**.

### E. Transitividade da Condicional

- **Uso:** Encadeamento de "Se... então".
- **Regra:** A \to B e B \to C \therefore A \to C.
- **Dica:** Use a contrapositiva (A \to B \equiv \sim B \to \sim A) e transforme o "ou" em "se" (A \lor B \equiv \sim A \to B) para encaixar as peças. ⸻

### 5\. Regras de Inferência (Argumentos Válidos Padrão)

São estruturas prontas que são sempre válidas. Decorar estas regras agiliza a resolução.

| Nome                                                                                     | Estrutura Lógica                                                                         | Descrição                                                                                |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Modus Ponens                                                                             | P \\to Q  
P  
\\therefore Q                                                             | Afirma o antecedente \\to Afirma o consequente.                                          |
| Modus Tollens                                                                            | P \\to Q  
\\sim Q  
\\therefore \\sim P                                                 | Nega o consequente \\to Nega o antecedente. (Baseado na contrapositiva).                 |
| Silogismo Hipotético                                                                     | P \\to Q  
Q \\to R  
\\therefore P \\to R                                               | Transitividade (Efeito dominó).                                                          |
| Silogismo Disjuntivo                                                                     | P \\lor Q  
\\sim P  
\\therefore Q                                                      | Se tem que ser um dos dois, e não é um, tem que ser o outro.                             |
| Dilema Construtivo                                                                       | (P \\to Q) \\land (R \\to S)  
P \\lor R  
\\therefore Q \\lor S                         | Se tenho dois caminhos e entro em um ou outro, terei um ou outro resultado.              |
| Dilema Destrutivo                                                                        | (P \\to Q) \\land (R \\to S)  
\\sim Q \\lor \\sim S  
\\therefore \\sim P \\lor \\sim R | Negação dos consequentes em "ou" gera negação dos antecedentes em "ou".                  |

### Destaques para Provas (O que não pode esquecer)

1. **Equivalência da Condicional:** Muitas questões de argumentação se resolvem apenas trocando P \to Q por \sim Q \to \sim P (Contrapositiva) ou \sim P \lor Q (Silogismo Disjuntivo disfarçado).
2. **Falácias Comuns:**- **Afirmação do Consequente:** P \to Q, acontece Q. Logo, P? **ERRADO**. (Ex: Se chove, molha. Está molhado, logo choveu? Não, pode ter sido uma mangueira).
    - **Negação do Antecedente:** P \to Q, não acontece P. Logo, não acontece Q? **ERRADO**.

## Resumo: Raciocínio Lógico e Matemático

Este documento apresenta um resumo estruturado sobre Verdades e Mentiras, Formação de Conceitos e Discriminação de Elementos, focando nas estratégias de resolução e nos padrões mais cobrados pela banca (com ênfase na FCC), ignorando a transcrição literal das questões para focar na teoria e metodologia aplicada.

### 1\. Verdades e Mentiras

Este é o tópico de maior incidência em provas. O cenário padrão envolve um grupo de pessoas onde algumas dizem a verdade e outras mentem, e o candidato deve deduzir a realidade baseada nas declarações.

**Estratégias Fundamentais de Resolução:**

- **Identificação de Contradições (A "Estrela Guia"):**- O passo inicial mais eficiente é procurar duas declarações que **não podem ser verdadeiras simultaneamente**.
    - *Exemplo:* Se "A" diz que hoje é dia 15 e "B" diz que hoje não é dia 15, obrigatoriamente **um dos dois está mentindo**.
    - Isso restringe o universo de busca (reduz a probabilidade de erro de 20% para 50% imediatamente).

- **Método da Suposição (Teste de Hipóteses):**- Quando não há contradições óbvias, ou após identificá-las, deve-se criar uma hipótese: **"Suponha que Fulano é o mentiroso"**.
    - Analise as **implicações** dessa suposição.
    - **Verificação de Coerência:** Se a suposição levar a um cenário impossível (ex: duas pessoas mentindo quando o enunciado diz que apenas uma mente), a suposição estava errada. Se o cenário for coerente, você encontrou a resposta.
    - *Dica:* Não tenha medo de "chutar" uma suposição inicial; se der errado, você elimina aquela possibilidade e está mais perto da resposta.

- **Variação: Dias da Semana (Liar Paradox):**- Em questões onde o personagem "mente às segundas e terças e fala a verdade no resto", a melhor estratégia é **montar uma tabela**.
    - Teste a frase dita (ex: "Menti ontem e mentirei amanhã") dia por dia na tabela para ver onde a lógica se sustenta.

- **Negação Lógica:** Lembre-se que para transformar uma afirmação falsa em verdadeira, basta negá-la. ⸻

### 2\. Formação de Conceitos

Tópico com incidência mais tímida, mas presente na FCC. Exige mais interpretação de texto e vocabulário do que lógica matemática pura. O objetivo é completar lacunas em sentenças baseando-se no contexto semântico.

**Abordagem Recomendada:**

- **Análise de Contexto e Paralelismo:**- Identifique a relação de causa e efeito ou oposição na frase.
    - *Exemplo:* Se o tempo vago leva ao tédio, ocupar o tempo evita a **ociosidade**.

- **Eliminação por Disparidade:**- Descarte alternativas que fogem completamente do campo semântico das palavras-chave da frase (ex: palavras como "pobreza" ou "doença" quando o tema é gestão de tempo).

- **Definições Específicas:**- Algumas questões cobram conhecimento direto de definições (ex: O que é um *neologismo*? Quem guarda o portão de um quartel é uma *sentinela*?). ⸻

### 3\. Discriminação de Elementos

Neste tipo de questão, é apresentado um grupo de elementos e deve-se identificar qual deles **não compartilha** uma característica comum aos demais (o "intruso").

**Padrões Comuns a Serem Observados:**

- **Padrões Numéricos:**- **Resto da Divisão:** Números que deixam o mesmo resto ao serem divididos por um valor específico (ex: todos deixam resto 2 quando divididos por 7, exceto um).
    - **Quadrados Perfeitos:** Pares de números onde ambos são quadrados perfeitos (ex: 36 e 100), exceto o intruso.
    - **Operações Internas:** Relação entre os números dentro de um par (ex: o segundo número é sempre o primeiro somado a 4: y = x + 4).

- **Padrões Alfabéticos e Sequenciais:**- **Intervalos entre Letras:** Analise a "distância" no alfabeto entre as letras de uma sigla (ex: da 1ª para a 2ª letra pula-se 1 casa; da 2ª para a 3ª pulam-se 2 casas). O intruso quebrará essa sequência.
    - **Repetição de Caracteres:** Palavras que possuem letras repetidas *versus* palavras com letras únicas (ex: todas as palavras do grupo têm uma letra dobrada, exceto a resposta).

- **Padrões Visuais e Lógicos:**- **Geometria/Visual:** Figuras que contêm vogais versus figuras sem vogais.
    - **Lógica Proposicional:** Um grupo de frases onde a maioria não são proposições (exclamações, perguntas, ordens) e o "intruso" é a única frase que pode ser valorada como V ou F (uma proposição real). ⸻ **Resumo da Metodologia Geral:** Para ter sucesso nesses tópicos, o aluno deve sair do "piloto automático". Em **Verdades e Mentiras**, busque o conflito lógico. Em **Conceitos**, busque o contexto. Em **Discriminação**, disseque os elementos procurando padrões matemáticos, gramaticais ou sequenciais ocultos.

## Resumo: Raciocínio Sequencial e Progressões

**(Focado nos Padrões Mais Cobrados pela FCC)**  
O Raciocínio Sequencial não depende de uma teoria extensa, mas sim da capacidade de identificar padrões lógicos de sucessão. O conteúdo é dividido entre sequências puramente lógicas (que exigem observação) e progressões matemáticas (que exigem fórmulas).  
⸻

### 1\. Sequências Numéricas Gerais

Uma sequência é uma lista ordenada onde os termos obedecem a uma regra de sucessão.

- **Notação:** Representa-se uma sequência como (a\_1, a\_2, a\_3, ..., a\_n), onde: - a\_1 é o primeiro termo.
    - a\_n é o termo de ordem n (n-ésimo termo).
    - n é a posição do termo na fila (índice).

**Dica de Prova:** Muitas vezes a regra não é uma fórmula matemática complexa, mas sim uma lógica de operações básicas (soma, subtração, multiplicação) aplicada ao termo anterior.

### A Sequência de Fibonacci (Alta Relevância)

É um padrão clássico frequentemente cobrado.

- **Regra:** Começa com dois termos (geralmente 1 e 1). A partir do terceiro, **cada termo é a soma dos dois anteriores**.
- **Padrão:** (1, 1, 2, 3, 5, 8, 13, 21, ...)- Ex: 1+1=2; 1+2=3; 2+3=5. ⸻

### 2\. Progressão Aritmética (P.A.)

É a sequência mais comum em provas. Caracteriza-se pelo crescimento ou decrescimento linear.

- **Definição:** Cada termo subsequente é igual ao anterior somado a uma constante chamada **razão (r)**.
- **Exemplo:** (2, 4, 6, 8...) onde r = 2.

### Fórmulas Essenciais da P.A.

1. **Termo Geral:** Para encontrar qualquer número sem listar todos.
2. a\_n = a\_1 + (n - 1) \cdot r
3. **Soma dos Termos:** Para somar uma quantidade finita de termos (Ex: somar os 100 primeiros números).
4. S\_n = \frac{(a\_1 + a\_n) \cdot n}{2} ⸻

### 3\. Progressão Geométrica (P.G.)

Caracteriza-se pelo crescimento ou decrescimento exponencial (multiplicativo).

- **Definição:** Cada termo subsequente é igual ao anterior multiplicado por uma constante chamada **razão (q)**.
- **Exemplo:** (2, 4, 8, 16...) onde q = 2.

### Fórmulas Essenciais da P.G.

1. **Termo Geral:**
2. a\_n = a\_1 \cdot q^{n-1}
3. **Soma dos Termos (Finita):**
4. S\_n = \frac{a\_1 \cdot (q^n - 1)}{q - 1}
5. **Soma dos Termos (Infinita):**- Muito cobrada quando a razão é uma fração entre -1 e 1 (ex: a sequência vai diminuindo infinitamente: 1, 1/2, 1/4...).
    - S\_\infty = \frac{a\_1}{1 - q} ⸻

### 4\. Sequências de Figuras

Não há teoria formal, mas sim estratégia de resolução.

- **Estratégia Principal:** Converta as figuras em números. Conte os elementos (bolinhas, palitos, lados) de cada figura e monte uma tabela.
- **Análise:** Geralmente, a quantidade de elementos cresce conforme uma P.A. (somando uma constante) ou uma P.A. de segunda ordem (a diferença entre os termos cresce de forma constante).
- **Objetivo:** Tentar derivar uma expressão genérica para a Figura n. ⸻

### 5\. Sequências de Palavras e Ciclos (O Item Mais Cobrado) ⭐

Este é o tópico favorito das bancas para questões de lógica pura ("Qual a milésima letra da palavra SERGIPE escrita repetidamente?").  
**O Método do Resto da Divisão:**  
Para encontrar um termo distante em uma sequência cíclica (que se repete):

1. **Identifique o Ciclo:** Descubra o tamanho do bloco que se repete (Ex: a palavra "BRASIL" tem ciclo de 6 letras).
2. **Realize a Divisão:** Divida a **Posição Desejada** pelo **Tamanho do Ciclo**. - Exemplo: Queremos a 100ª letra de "BRASIL". Dividimos 100 \div 6.

3. **Analise o Resto:** O resto da divisão indica a posição correspondente dentro do ciclo original. - Resto 1 \rightarrow 1ª letra do ciclo.
    - Resto 2 \rightarrow 2ª letra do ciclo.
    - ...
    - **Resto 0** \rightarrow Indica que o ciclo foi completo. Corresponde à **última letra/item** do ciclo.

**Atenção aos Detalhes:**

- **Séries Intercaladas:** Às vezes, existem duas sequências misturadas (uma nos índices ímpares e outra nos pares). Separe-as para analisar.
- **Calendários:** Dias da semana funcionam como ciclos de 7 dias. O resto da divisão do número de dias corridos por 7 indica o avanço na semana.

## Resumo Teórico: Orientação Temporal e Calendários

Este resumo consolida os conceitos fundamentais de Unidades de Tempo e Calendários, com foco nas regras práticas para resolução de questões e nas "pegadinhas" mais comuns (como o erro de contagem por uma unidade).

### 1\. Unidades de Tempo

As conversões básicas são essenciais para resolver problemas que envolvem soma ou subtração de períodos de tempo.

- **Relações Fundamentais:**- 1 minuto = 60 segundos
    - 1 hora = 60 minutos = 3.600 segundos
    - 1 dia = 24 horas = 86.400 segundos
    - 1 semana = 7 dias

**⚠️ Ponto de Atenção (Subtração de Horas):**  
Ao subtrair tempos (ex: 8h 14min − 6h 48min), se os minutos do minuendo forem menores que os do subtraendo, deve-se "pedir emprestado" 1 hora e convertê-la em 60 minutos.  
*Exemplo:* Transformar 8h 14min em **7h 74min** para subtrair 48min.  
  
**⚠️ Ponto de Atenção (Horas Decimais):**  
Não confunda sistema decimal com sexagesimal.

- **Errado:** 3,25 horas = 3h 25min.
- **Certo:** Multiplique a parte decimal por 60. - 0,25 \times 60 = 15 minutos.
    - Logo, 3,25 horas = **3h 15min**. ⸻

### 2\. Introdução ao Calendário e Dias dos Meses

Para calcular intervalos entre datas, é vital saber quantos dias tem cada mês. Utilize o "mnemônico dos ossinhos da mão".

- **31 Dias:** Janeiro, Março, Maio, Julho, Agosto, Outubro, Dezembro.
- **30 Dias:** Abril, Junho, Setembro, Novembro.
- **Fevereiro:** 28 dias (ano normal) ou 29 dias (ano bissexto). ⸻

### 3\. Ano Normal vs. Ano Bissexto

Esta distinção é crucial para determinar o deslocamento dos dias da semana de um ano para o outro.

### Ano Normal (365 dias)

- Fevereiro tem **28 dias**.
- **Regra de Ouro:** O ano começa e termina no **mesmo dia da semana**. - *Ex:* Se 01/jan é terça, 31/dez será terça. O próximo ano começa numa quarta (+1 dia).

### Ano Bissexto (366 dias)

- Fevereiro tem **29 dias**.
- **Regra de Ouro:** O ano termina no **dia da semana seguinte** ao que começou. - *Ex:* Se 01/jan é terça, 31/dez será quarta. O próximo ano começa numa quinta (+2 dias de salto em relação ao início do anterior).

### Como identificar um Ano Bissexto?

Siga o fluxograma lógico:

1. **Regra Geral:** É divisível por 4? (Se não, é normal).
2. **Exceção dos Séculos:** Se termina em 00 (divisível por 100), ele **SÓ** será bissexto se for divisível também por **400**. - *Ex:* 2000 foi bissexto (divisível por 400).
    - *Ex:* 1900 **não** foi bissexto (divisível por 100, mas não por 400). ⸻

### 4\. Anos com Calendários Iguais

Para que dois anos tenham exatamente o mesmo calendário (datas caindo nos mesmos dias da semana):

1. Devem começar no mesmo dia da semana.
2. Devem ser do mesmo tipo (ambos normais ou ambos bissextos). ⸻

### 5\. Teoria dos Intervalos (O Segredo para não errar)

O maior erro dos alunos é esquecer de contar o primeiro dia ou contar dias a mais. Para evitar isso, utiliza-se a distinção entre Intervalo Inclusive e Exclusive.

### A. Intervalo Inclusive

É o número total de dias envolvidos, contando o dia inicial e o final (ex: dias de trabalho, dias tomando remédio).

- **Fórmula (mesmo mês):** (\text{Dia Final} - \text{Dia Inicial}) + 1
- **Múltiplos meses:** Soma-se a quantidade de dias de cada mês envolvido.

### B. Intervalo Exclusive

É o número de dias que se deve **somar** à data inicial para chegar à final. É usado para cálculos de deslocamento de dias da semana.

- **Fórmula:** \text{Intervalo Inclusive} - 1 ⸻

### 6\. Resolvendo Problemas de Dias da Semana (Item Mais Cobrado)

Quando a banca dá o dia da semana de uma data e pede o dia da semana de outra data, siga este algoritmo infalível:  
**Passo 1: Calcular o Intervalo Inclusive**  
Some todos os dias entre as datas (considere dias dos meses, anos normais como 365 e bissextos como 366).  
  
**Passo 2: Obter o Intervalo Exclusive**  
Subtraia 1 do valor encontrado no passo anterior (\text{Total de dias} - 1).  
  
**Passo 3: Dividir por 7**  
Divida o Intervalo Exclusive por 7 e observe o **RESTO**.

**Passo 4: Deslocar o Dia da Semana**

- **Se a data final for no futuro:** Dia Inicial + Resto.
- **Se a data pedida for no passado:** Dia Final - Resto.
- *Obs:* Se o Resto for 0, o dia da semana é o mesmo.

### Exemplo Prático Resumido

- *Dado:* 10/jan é Terça. Que dia será 25/jan?
- *Inclusive:* (25 - 10) + 1 = 16 dias.
- *Exclusive:* 16 - 1 = 15 dias.
- *Divisão:* 15 \div 7 dá resto **1**.
- *Resultado:* Terça + 1 dia = **Quarta-feira**. ⸻

### 7\. Dicas Rápidas e Casos Especiais

- **Meses com 5 fins de semana:** Para um mês de 31 dias ter 5 sábados, 5 domingos e 5 segundas-feiras, ele deve necessariamente começar num **Sábado**.
- **Soma de datas:** Ao somar múltiplos de 7 a uma data (7, 14, 21, 28), cai-se sempre no mesmo dia da semana.
- **Avanço Rápido de Anos:**- Avançar 1 ano normal: soma-se **1 dia** na semana.
    - Avançar 1 ano bissexto (se passar por 29/fev): soma-se **2 dias** na semana.

## Resumo: Orientação Espacial e Raciocínio Lógico

Este resumo abrange os principais conceitos e padrões de raciocínio lógico voltados para **Orientação Espacial**. O conteúdo é eminentemente prático, exigindo pouca teoria formal e muita interpretação de cenários visuais e posicionais.

### 1\. Conceitos Fundamentais

Ainda que a matéria não possua uma "teoria" extensa, dois pilares conceituais são apresentados como base para a resolução de problemas:

### A. Pontos Cardeais e Colaterais

O domínio das direções geográficas é essencial para questões de deslocamento.

- **Pontos Cardeais:** Norte (N), Sul (S), Leste (L ou E - *East*) e Oeste (O ou W - *West*). - **Leste:** Aponta para a **direita**.
    - **Oeste:** Aponta para a **esquerda**.

- **Pontos Colaterais:** Situam-se entre os cardeais: Nordeste (NE), Sudeste (SE), Noroeste (NO) e Sudoeste (SO).
- **Ângulos Importantes:**- Entre dois pontos cardeais consecutivos (ex: Norte e Leste): **90°**.
    - Entre um ponto cardeal e um colateral vizinho (ex: Norte e Nordeste): **45°**.
    - Volta completa: **360°**.

### B. Vistas de um Sólido

Trata-se da projeção de um objeto tridimensional em um plano bidimensional, dependendo da posição do observador.

- **Vista Frontal:** O objeto visto de frente.
- **Vista Superior:** O objeto visto de cima (planta baixa).
- **Vista Lateral:** O objeto visto pelos lados (esquerda ou direita).
- *Dica:* Um mesmo objeto (como um cilindro) pode parecer um retângulo na vista lateral e um círculo na vista superior. ⸻

### 2\. Padrões Mais Cobrados (Foco Prático)

A maior parte do conteúdo é aprendida através da tipologia das questões. Abaixo estão os modelos de raciocínio lógico espacial mais frequentes em provas da banca FCC e similares:

### ➤ Ordenação Linear e Circular

- **Filas e Sequências:** Problemas que exigem ordenar pessoas ou objetos com base em dicas relativas (ex: "A está à esquerda de B", "C está entre D e E"). - *Estratégia:* Criar um esquema visual preenchendo primeiro as informações fixas/certeiras e depois testando as possibilidades para os espaços vazios.

- **Mesas Circulares/Hexagonais:** Pessoas sentadas ao redor de uma mesa. - *Dica de Ouro:* Escolha um lugar qualquer para a primeira pessoa (o referencial é indiferente) e posicione os demais em relação a ela. Atenção aos conceitos de "frente a frente" e "imediata direita/esquerda".

### ➤ Deslocamento e Rotas (Vetores)

Questões que narram o trajeto de um veículo ou pessoa (ex: "andou 10km ao Norte, virou à direita, andou 5km").

- **Método de Resolução:**1. Desenhar o trajeto passo a passo.
    2. Ou separar os movimentos em eixos: - **Eixo N-S:** (Norte é positivo, Sul é negativo).
        - **Eixo L-O:** (Leste é positivo, Oeste é negativo).

    3. O deslocamento final é o saldo líquido de cada eixo. Se houver deslocamento em ambos os eixos, a distância final pode formar um triângulo retângulo (Pitágoras).

### ➤ Cubos e Dados (Geometria Espacial Lógica)

Este é um dos tópicos mais recorrentes e com "regras" específicas:

- **Dado Padrão:** A soma das faces opostas é sempre **7** (1 oposto a 6, 2 oposto a 5, 3 oposto a 4).
- **Cubos Pintados:** Problemas onde um cubo grande (formado por cubinhos menores) é pintado externamente. - **3 faces pintadas:** Cubinhos nos vértices (cantos).
    - **2 faces pintadas:** Cubinhos nas arestas (meio das linhas).
    - **1 face pintada:** Cubinhos no centro das faces.
    - **0 faces pintadas:** Cubinhos no núcleo interno do cubo maior.

- **Planificação (Desmontagem):** Identificar qual figura plana forma um cubo específico. - *Técnica:* "Montar" mentalmente o cubo ou usar a regra de que faces opostas nunca se tocam e estão separadas por um quadrado no plano.

### ➤ Lógica em Mapas e Grades

- **Caminhos Mínimos:** Encontrar a menor rota em uma grade (ruas/quarteirões). Geralmente, deve-se evitar passar duas vezes pelo mesmo ponto ou fazer movimentos que afastem do objetivo.
- **Rotatórias e Ângulos:** Comandos de direção. - 1ª saída = 90° (direita).
    - 2ª saída = 180° (reto/frente).
    - 3ª saída = 270° (esquerda).
    - 4ª saída = 360° (retorno).

### ➤ Padrões de Figuras e Rotação

Identificar qual figura completa uma sequência ou qual é a vista de um objeto após ser rotacionado.

- Atenção ao sentido: **Horário** (ponteiros do relógio) vs. **Anti-horário**.
- Verificar detalhes (como uma pintinha ou cor diferente) para rastrear o movimento da peça.

## Resumo: Princípio da Casa dos Pombos

Este resumo aborda os conceitos fundamentais do **Princípio da Casa dos Pombos** (também conhecido como **Princípio das Gavetas de Dirichlet**), focando na teoria essencial e nas estratégias de resolução mais cobradas em provas, especialmente pela banca FCC.  
O conceito é teoricamente simples, mas a complexidade reside na interpretação dos enunciados para identificar quem são os "pombos" e quem são as "casas".  
⸻

### 1\. Conceito Fundamental

A premissa básica do princípio trata da **garantia** (certeza) de que um evento ocorreu dada uma distribuição de objetos em recipientes.

### O Princípio Tradicional

A regra clássica estabelece que:

> Se tivermos **n pombos** para serem distribuídos em **n – 1 casas**, pelo menos uma casa deverá abrigar **no mínimo 2 pombos**.

- **Lógica:** Se tentarmos distribuir os pombos de forma mais uniforme possível (1 em cada casa), sobrará 1 pombo. Esse pombo restante terá que entrar em uma casa já ocupada, resultando em uma casa com 2 pombos. ⸻

### 2\. O Princípio Generalizado

Em concursos, raramente o número de pombos é apenas uma unidade maior que o número de casas. Para quantidades maiores, utiliza-se a generalização:

> Se tivermos **n pombos** para serem distribuídos em **k casas**, pelo menos uma casa deverá abrigar no mínimo **o teto da divisão n/k**.

**Fórmula Prática:**  
\text{Resultado} = \lceil \frac{n}{k} \rceil

- **Onde:**- n = número de itens (pombos/clientes/processos).
    - k = número de categorias (casas/consultores/juízes).
    - \lceil \dots \rceil = **Arredondamento para cima** (para o primeiro inteiro maior).

**Exemplo Prático:**  
Se temos 22 processos (n) para 9 juízes (k):  
22 / 9 = 2,44.  
O próximo inteiro é **3**.  
**Conclusão:** Pelo menos um juiz receberá, no mínimo, 3 processos.  
⸻

### 3\. O "Princípio do Azarado" (Caso Limite)

Esta é a **técnica mais importante para a resolução de questões complexas**, especialmente aquelas que fogem da aplicação direta da fórmula. Muitas questões perguntam: *"Qual o número mínimo de elementos para garantir que..."*.

Para resolver, devemos sempre trabalhar com a **pior hipótese possível** (o caso azarado).

**Metodologia:**

1. Imagine que você tem o maior "azar" do mundo.
2. Tente distribuir os itens de forma a **NÃO** cumprir o que o enunciado pede (evitar a repetição ou o evento desejado ao máximo).
3. Quando não for mais possível evitar (chegar ao limite), o próximo item garantirá o resultado.

### Cenários Clássicos de Aplicação (Itens Mais Cobrados):

- **Aniversários:**- Para garantir que 2 pessoas façam aniversário no mesmo dia do ano (365 dias): O "azar" é escolher 365 pessoas com datas diferentes. A 366ª pessoa garante a repetição.
    - Para garantir que alguém faça aniversário no mesmo **mês**: O "azar" é ter 1 pessoa em cada um dos 12 meses. A 13ª garante a repetição.

- **Urnas e Cores (Muito cobrado pela FCC):**- *Situação:* Uma urna tem 10 bolas vermelhas, 8 azuis e 5 brancas. Quantas retirar para garantir uma branca?
    - *Estratégia do Azarado:* Assuma que você retira **todas** as que não são brancas primeiro.
    - *Cálculo:* Retira 10 vermelhas + 8 azuis = 18 bolas. A próxima (19ª) obrigatoriamente será branca.

- **Garantia de Múltiplas Condições:**- Quando a questão exige garantir simultaneamente itens de tipos diferentes (ex: 1 livro de Direito, 1 de Economia e 1 de Administração), o "caso azarado" ocorre quando esgotamos completamente os tipos com maior quantidade de itens antes de tirar o primeiro item do tipo mais escasso. ⸻

### 4\. Dicas Estratégicas para Prova

1. **Identificação:** Se a questão usa palavras como "certeza", "garantir", "necessariamente", "pelo menos", associadas a quantidades e grupos, trata-se de Princípio da Casa dos Pombos.
2. **Pombos vs. Casas:**- **Pombos (n):** O que está sendo distribuído (pessoas, cartas, processos, dias de inscrição).
    - **Casas (k):** As categorias onde os pombos entram (meses do ano, naipes do baralho, tipos de cargo, dias da semana).

3. **Cuidado com o "Resto":** Na divisão tradicional, se o resultado não for exato, sempre arredonde para **cima**. - Ex: 12,01 \rightarrow garante 13.

4. **Assimetria:** Em problemas de urnas com quantidades diferentes de cores, para garantir "duas bolas da mesma cor", somamos 1 bola de cada cor possível (pior cenário) e adicionamos +1. Para garantir "uma bola de uma cor específica", somamos todas as bolas das *outras* cores e adicionamos +1.

**Resumo Visual das Tipologias**

| Tipo de Problema                             | Estratégia Principal                         | Exemplo Mental                               |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| Distribuição Simples                         | Fórmula \\lceil n/k \\rceil                  | Pessoas em meses do ano.                     |
| Retirada de Itens (Urnas)                    | Somar o "pior caso" + 1                      | Tirar todas as bolas erradas antes da certa. |
| Soma de Pontos/Valores                       | Minimizar valores até o limite               | Dados somando X.                             |
| Conjuntos                                    | Maximizar a não-interseção                   | Torcedores do Vasco vs. Capixabas.           |

**Conclusão:** A teoria é curta, mas a aprovação depende de praticar o raciocínio do "pior cenário" (caso limite) para não cair em pegadinhas de probabilidade ou intuição otimista.

## Resumo: Associação Lógica (Foco FCC)

Este documento aborda o tema **Associação Lógica**, um dos tópicos mais recorrentes em provas de Raciocínio Lógico, especificamente com foco na banca FCC (Fundação Carlos Chagas). O material não apresenta uma teoria formalizada complexa, baseando-se fundamentalmente na capacidade de organizar informações dispersas para deduzir correlações verdadeiras.

### 1\. Conceito e Abordagem Geral

O cerne da Associação Lógica é resolver problemas que fornecem uma série de afirmações sobre um grupo de sujeitos (pessoas, objetos, lugares) e seus predicados (características, profissões, cores, hobbies, etc.).

- **O Desafio:** O enunciado fornece muitas informações misturadas, fragmentadas e, às vezes, negativas (o que "não é"). Tentar resolver tudo "de cabeça" é propenso a erros e perda de tempo.
- **A Estratégia Fundamental:** O uso de **Tabelas de Associação**. - A tabela serve para organizar visualmente os dados.
    - Nas linhas e colunas, colocam-se os sujeitos e as características a serem associadas.
    - O objetivo é preencher as células com confirmações (Sim) ou exclusões (Não) até que o cenário esteja completo. ⸻

### 2\. Metodologia de Resolução (Passo a Passo)

Conforme demonstrado nas questões comentadas, o método eficaz segue um roteiro lógico:

1. **Construção da Tabela:** Identifique quantas variáveis existem (Ex: Nome, Cor do Cabelo, Esporte, Altura). Crie uma tabela onde cada linha represente um sujeito.
2. **Preenchimento Direto (Fatos Positivos):** Insira primeiro as informações afirmativas e diretas dadas pelo enunciado (Ex: "Pedro é o mais baixo", "O ônibus é azul").
3. **Processamento de Fatos Negativos:** Utilize as informações de negação para eliminar possibilidades (Ex: "Pedro não pratica natação").
4. **Dedução por Exclusão ("O que sobra"):** Esta é a chave da associação lógica. - Se uma linha já tem um atributo preenchido, as outras opções daquela categoria são eliminadas para aquela pessoa.
    - Se uma característica (ex: "Natação") sobrou apenas para uma linha vazia, ela obrigatoriamente pertence àquela pessoa.
    - *Regra de Ouro:* Se A não é X, e B não é X, e só sobrou C, então C é X.

5. **Cruzamento de Dados:** Associe informações indiretas. Se o enunciado diz "O ruivo pratica natação" e você descobre que "José é ruivo", automaticamente você preenche que José pratica natação. ⸻

### 3\. Tipos de Problemas e Cenários Mais Cobrados

Com base na análise das questões comentadas da FCC presentes no material, os cenários mais frequentes exigem diferentes nuances da mesma estratégia:

### A. Associação de Múltiplos Atributos (O Clássico)

- **Cenário:** Vários amigos com características distintas (cor do cabelo, esporte, altura, profissão).
- **Tática:** Tabela completa.
- **Exemplo Prático:** Associar (Pedro, José, Antônio) com (Futebol, Natação, Vôlei) e (Ruivo, Loiro, Moreno).
- **Dica:** Preste atenção em termos como "não necessariamente nessa ordem". Use cores ou marcações para diferenciar o que foi dado pelo texto do que foi deduzido por você.

### B. Ordenação e Ranking (Fila e Tempo)

- **Cenário:** Pessoas em uma fila, ordem de chegada em uma corrida, ou ordem de nascimento (idades).
- **Tática:** Tabela enumerada (1º, 2º, 3º, 4º...).
- **Lógica:**- Se "A chegou antes de B", A não pode ser o último e B não pode ser o primeiro.
    - Se "C está entre D e E", C não é ponta.
    - Se "Fulano é mais velho que Ciclano", Fulano nasceu antes.

### C. Lógica Posicional e Espacial

- **Cenário:** Pessoas sentadas em uma mesa circular, vizinhos em uma rua, ou distribuição geográfica (cidades/regiões).
- **Tática:** Desenhos e Esquemas visuais além da tabela. - *Mesa Circular:* Desenhar o círculo e posicionar as pessoas. Lembrar que "estar à frente" ou "ao lado" depende da referência.
    - *Distribuição Geográfica:* Desenhar mapas simples ou grupos (Ex: Região Norte, Sul, Leste, Oeste).

### D. Sistemas Quantitativos

- **Cenário:** Envolve números além da lógica pura. Exemplo: Quantidade de camisetas vendidas de certos tamanhos e cores.
- **Tática:** Tabela Numérica + Equações Simples. - Às vezes é necessário montar um pequeno sistema linear (equações de 1º grau) para descobrir um valor oculto antes de terminar a associação lógica.
    - Exemplo: "A soma das camisetas é 35", "Metade das brancas são azuis".

### E. Verdades e Mentiras (Interpretação de Falas)

- **Cenário:** Personagens fazendo afirmações sobre cores de chapéus ou situações onde não veem a própria cor.
- **Tática:** Análise de Cenários (Testar Hipóteses). - Perguntar-se: "Para essa pessoa saber a cor do próprio chapéu, o que ela precisa estar vendo nos outros?".
    - Analisar as consequências lógicas da informação visual disponível para cada personagem. ⸻

### 4\. Dicas Finais para a Prova

- **Eliminação de Alternativas:** Muitas vezes não é necessário preencher a tabela inteira. À medida que você descobre uma informação sólida (Ex: "Ana é médica"), verifique as alternativas. Se a questão pede a profissão de Ana e Beatriz, elimine imediatamente as opções onde Ana não é médica. Isso economiza tempo precioso.
- **Rascunho é Essencial:** O material enfatiza que as limitações de espaço na prova existem, mas o aluno deve buscar qualquer espaço em branco para rascunhar a tabela. Tentar resolver sem desenhar aumenta drasticamente a chance de erro.
- **Destaque as "Sobras":** Nas resoluções, o material destaca em vermelho as informações deduzidas (o que sobrou). Na prova, circule ou marque essas deduções para diferenciar dos dados originais.

## Resumo Teórico: Teoria dos Conjuntos

Este resumo abrange os conceitos fundamentais da Teoria dos Conjuntos, focando nas definições, operações e no Princípio da Inclusão-Exclusão, essenciais para a resolução de problemas lógicos e matemáticos em concursos públicos.

### 1\. Introdução e Conceitos Básicos

**Definição de Conjunto**  
Um conjunto é uma coleção de objetos, chamados elementos.

- **Representação:** Geralmente por letras maiúsculas (A, B, C).
- **Elementos:** Listados entre chaves { }. Ex: V = {a, e, i, o, u}.
- **Ordem:** A ordem dos elementos não altera o conjunto ({1, 2} = {2, 1}).

**Relação de Pertinência (\in)**  
Relaciona **Elemento** com **Conjunto**.

- x \in A: O elemento x **pertence** ao conjunto A.
- x \notin A: O elemento x **não pertence** ao conjunto A.

**Relação de Inclusão (\subset)**  
Relaciona **Conjunto** com **Conjunto**.

- A \subset B: A **está contido** em B (todo elemento de A também é elemento de B). Diz-se que A é **subconjunto** de B.
- B \supset A: B **contém** A.
- **Atenção:** O símbolo \subset só é usado entre conjuntos.

**Conjuntos Especiais**

- **Conjunto Vazio (\emptyset ou { }):** Não possui elementos. **É subconjunto de qualquer conjunto.**
- **Conjunto Unitário:** Possui apenas um elemento.
- **Conjunto Universo (U):** Conjunto que contém todos os elementos do contexto analisado.

**Igualdade de Conjuntos**  
Dois conjuntos são iguais se, e somente se, possuem exatamente os mesmos elementos.  
⸻

### 2\. Subconjuntos e Conjunto das Partes

**Número de Subconjuntos**  
Se um conjunto A possui n elementos, o número total de subconjuntos de A é dado por:  
N\_{sub} = 2^n  
  
**Conjunto das Partes (\wp(A))**  
É o conjunto formado por **todos os subconjuntos** de A.

- Exemplo: Se A = {1, 2}, então \wp(A) = { \emptyset, {1}, {2}, {1, 2} }.
- Note que os elementos de \wp(A) são, eles próprios, conjuntos.

> **Ponto de Atenção (Pegadinha Comum):** Se um conjunto A = {1, {2}}, então {2} é um *elemento* de A (relação \in), mas { {2} } seria um *subconjunto* de A (relação \subset).

⸻

### 3\. Operações com Conjuntos

A melhor forma de visualizar as operações é através dos **Diagramas de Venn**.  
**1\. União (Reunião) - A \cup B**  
Conjunto formado pelos elementos que pertencem a A **OU** a B (ou a ambos).

- Junta-se tudo, sem repetir elementos comuns.

**2\. Intersecção - A \cap B**  
Conjunto formado pelos elementos que pertencem a A **E** a B simultaneamente.

- Região comum aos conjuntos.
- **Conjuntos Disjuntos:** Quando a intersecção é vazia (A \cap B = \emptyset).

**3\. Diferença - A - B**  
Conjunto formado pelos elementos que pertencem a A, mas **NÃO** pertencem a B.

- Lê-se: "A menos B" ou "Apenas A" ou "Somente A".
- No diagrama, é a região de A excluindo a parte da intersecção.

**4\. Complementar - A^C ou \bar{A}**  
É o que falta para A se tornar o Universo (U).

- Basicamente, é tudo o que está fora de A.
- Fórmula: A^C = U - A. ⸻

### 4\. Princípio da Inclusão-Exclusão (Item Mais Cobrado)

Este princípio é fundamental para resolver problemas que envolvem contagem de elementos em uniões de conjuntos, evitando a contagem duplicada das intersecções.

### Para 2 Conjuntos (A e B)

n(A \cup B) = n(A) + n(B) - n(A \cap B)

- Somos os totais de A e B e subtraímos a intersecção uma vez, pois ela foi contada duas vezes (uma em A e outra em B).

### Para 3 Conjuntos (A, B e C)

n(A \cup B \cup C) = n(A) + n(B) + n(C) - n(A \cap B) - n(A \cap C) - n(B \cap C) + n(A \cap B \cap C)

- Soma-se os individuais.
- Subtrai-se as intersecções duplas (para remover duplicidade).
- Soma-se a intersecção tripla (pois ao remover as duplas, removemos a tripla em excesso, precisando repô-la). ⸻

### 5\. Estratégia de Resolução de Questões (Diagramas)

Para resolver problemas práticos (ex: pesquisas de preferência) sem decorar fórmulas complexas, siga o **Método do Diagrama de Venn**:

1. **Desenhe o Diagrama:** Faça círculos entrelaçados representando os conjuntos dentro de um retângulo (Universo).
2. **Comece pelo Centro:** Preencha primeiro a **intersecção de todos os conjuntos** (ex: quem gosta de A, B e C ao mesmo tempo).
3. **Vá para as Intersecções Duplas:** Ao preencher quem gosta de A e B, lembre-se de **descontar** quem já está na intersecção tripla (já inserida no passo anterior).
4. **Preencha as Partes "Somente":** Ao preencher o total de A, desconte todas as intersecções que já estão dentro do círculo de A. Isso lhe dará o valor de "apenas A".
5. **Não esqueça o "Nenhum":** Elementos que não participam de nenhum grupo ficam fora dos círculos, mas dentro do Universo.
6. **Equação Final:** A soma de todas as regiões exclusivas (pedacinhos do diagrama) + o grupo "nenhum" deve ser igual ao Total (Universo).

> **Dica de Ouro:** Fique atento a termos como "apenas", "somente" e "exclusivamente". Quando o enunciado diz "20 pessoas gostam de A", isso inclui a intersecção. Quando diz "20 pessoas gostam *apenas* de A", isso é a região exclusiva, sem intersecção.

## Resumo: Conjuntos Numéricos e Propriedades

Este resumo aborda a teoria fundamental dos conjuntos numéricos e as propriedades operatórias mais exploradas em provas, focando nas "pegadinhas" e exceções frequentemente cobradas pelas bancas.

### 1\. Conjunto dos Números Naturais (\mathbb{N})

O conjunto mais básico, surgido da necessidade natural de contagem.

- **Definição:** \mathbb{N} = {0, 1, 2, 3, 4, \dots}
- **Símbolo \mathbb{N}^\*:** O asterisco indica a exclusão do zero. \mathbb{N}^\* = {1, 2, 3, \dots}.
- **Sucessor e Antecessor:**- Todo número natural tem um **sucessor** (ex: sucessor de n é n+1).
    - **Ponto de atenção:** O zero (0) é o único número natural que **não possui antecessor natural** (pois o -1 pertence aos inteiros).

- **Subtração em \mathbb{N}:** A diferença entre dois naturais nem sempre é um natural (ex: 3 - 5 = -2, que não é natural).

### 2\. Conjunto dos Números Inteiros (\mathbb{Z})

É uma expansão dos naturais, incluindo os números negativos.

- **Definição:** \mathbb{Z} = {\dots, -3, -2, -1, 0, 1, 2, 3, \dots}
- **Relação:** \mathbb{N} \subset \mathbb{Z} (Todo natural é inteiro).
- **Paridade (Pares e Ímpares):**- **Par:** Terminado em 0, 2, 4, 6, 8. Forma genérica: 2n.
    - **Ímpar:** Terminado em 1, 3, 5, 7, 9. Forma genérica: 2n + 1.

- **Propriedades de Paridade (Muito cobrado):**- Par \pm Par = **Par**
    - Ímpar \pm Ímpar = **Par**
    - Par \pm Ímpar = **Ímpar**
    - Par \times (Qualquer Inteiro) = **Par**
    - Ímpar \times Ímpar = **Ímpar**

### 3\. Conjunto dos Números Racionais (\mathbb{Q})

Engloba todos os números que podem ser escritos na forma de **fração** (a/b, com b \neq 0).

- **Composição:**1. Todos os Inteiros (ex: 5 = 10/2).
    2. Decimais Finitos (ex: 0,5 = 1/2).
    3. **Dízimas Periódicas:** Decimais infinitos com repetição (ex: 0,333\dots = 1/3). **Atenção:** Dízimas periódicas SÃO Racionais.

- **Relação:** \mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q}.

### 4\. Conjunto dos Números Irracionais (\mathbb{I} ou \mathbb{R}-\mathbb{Q})

Números com representação decimal **infinita e não periódica**. Não podem ser escritos como fração de inteiros.

- **Exemplos Clássicos:**- \pi (aproximadamente 3,1415...)
    - e (número de Euler)
    - \phi (número de ouro)
    - Raízes não exatas: \sqrt{2}, \sqrt{3}, \sqrt{5}, \dots

- **Disjunção:** Um número não pode ser Racional e Irracional ao mesmo tempo. \mathbb{Q} \cap \mathbb{I} = \emptyset.

### 5\. Conjunto dos Números Reais (\mathbb{R})

É a união dos Racionais com os Irracionais (\mathbb{R} = \mathbb{Q} \cup \mathbb{I}).

- Representa a reta numérica completa (reta real).
- **Intervalos:** Utilizados para representar subconjuntos contínuos na reta real (ex: [2, 5]).
- **Princípio da Boa Ordenação:** Válido para naturais, mas **não válido** para Reais ou Racionais (não existe o "sucessor imediato" de um número real, pois entre dois reais sempre existem infinitos outros números).

*(Nota: Existe também o conjunto dos Complexos \mathbb{C}, onde z = a + bi, sendo que \mathbb{R} \subset \mathbb{C}).*  
⸻

### Tópicos Avançados e Pegadinhas de Prova (O que mais cai)

As bancas adoram testar se as operações fecham dentro do próprio conjunto. Aqui estão as regras de ouro e os contraexemplos fundamentais:

### 1\. Operações com Irracionais (Cuidado!)

Muitas questões afirmam que "a soma/produto de dois irracionais é sempre irracional". **Isso é FALSO.**

- **Soma:** Dois irracionais podem somar um racional. - *Contraexemplo:* (2 + \sqrt{3}) + (2 - \sqrt{3}) = 4 (Racional).

- **Subtração:** A diferença entre irracionais pode ser racional. - *Contraexemplo:* (\pi + 2) - \pi = 2 (Racional).

- **Produto:** A multiplicação de irracionais pode resultar em racional. - *Contraexemplo:* \sqrt{2} \times \sqrt{8} = \sqrt{16} = 4 (Racional).
    - *Contraexemplo:* \sqrt{5} \times \sqrt{20} = \sqrt{100} = 10 (Racional).

- **Divisão:** A divisão de irracionais pode ser racional. - *Contraexemplo:* \frac{\sqrt{12}}{\sqrt{3}} = \sqrt{4} = 2 (Racional).

### 2\. Operações com Racionais

- Soma, subtração, produto e divisão (exceto por zero) de dois racionais **SEMPRE** resultará em um número Racional.

### 3\. Relação Racional x Irracional

- **Soma:** Racional + Irracional = **Sempre Irracional**.
- **Produto:** Racional (\neq 0) \times Irracional = **Sempre Irracional**.

### 4\. Raízes

- Nem toda raiz é irracional. Se a raiz for exata (ex: \sqrt{4}, \sqrt[3]{64}), o número é Racional (e Natural/Inteiro).

### 5\. Definição de Palíndromo (Lógica)

- Número ou palavra que se lê da mesma forma da esquerda para a direita e vice-versa (ex: 1221, 525, "ARARA"). Em problemas, atente-se para encontrar o "maior" ou "menor" palíndromo fixando as casas das extremidades.

### Resumo Visual das Relações de Pertinência

\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}  
\mathbb{Q} \cap \mathbb{I} = \emptyset

## Resumo: Matemática e Raciocínio Lógico (Operações e Álgebra)

Este resumo aborda os conceitos fundamentais, propriedades e regras essenciais de matemática básica e álgebra, focando nos pontos teóricos necessários para a resolução de problemas em concursos.  
⸻

### 1\. Operações Fundamentais

O domínio das quatro operações básicas é o alicerce para qualquer cálculo complexo.

### Soma (Adição)

- **Conceito:** Combinação de dois ou mais números para formar um único montante.
- **Algoritmo:** Alinhar unidade com unidade, dezena com dezena, vírgula com vírgula.
- **Propriedades:**- **Elemento Neutro:** O zero (0). Somar zero não altera o valor (a + 0 = a).
    - **Comutativa:** A ordem das parcelas não altera a soma (a + b = b + a).
    - **Associativa:** A ordem de agrupamento em somas de mais de dois termos não altera o resultado.

### Subtração

- **Conceito:** Retirar uma quantidade de outra. É o oposto da soma.
- **Termos:** Minuendo (valor original) \- Subtraendo (valor a retirar) = Resto ou Diferença.
- **Regra Prática:** Deve-se respeitar a posição dos algarismos. Quando o algarismo de cima é menor que o de baixo, "pega-se emprestado" do vizinho à esquerda.
- **Atenção:** Não possui propriedade comutativa nem associativa.

### Multiplicação

- **Conceito:** Soma repetida de um mesmo número.
- **Algoritmo:** Multiplica-se cada algarismo. Em números decimais, multiplica-se ignorando a vírgula inicialmente; no resultado final, a quantidade de casas decimais deve ser igual à soma das casas decimais dos fatores multiplicados.
- **Propriedades:**- **Elemento Neutro:** O um (1).
    - **Comutativa:** A ordem dos fatores não altera o produto (a \times b = b \times a).
    - **Distributiva ("Chuveirinho"):** Essencial para álgebra (a \times (b + c) = a \times b + a \times c).

### Divisão

- **Conceito:** Repartir uma quantidade em partes iguais.
- **Relação Fundamental da Divisão:**
- Dividendo = (Divisor \times Quociente) + Resto
- D = d \times q + r
- **Resto:** O resto deve ser sempre menor que o divisor (r < d). Se r = 0, a divisão é exata. ⸻

### 2\. Potenciação e Radiciação

### Potenciação

Representação simplificada de multiplicações repetidas.

- **Estrutura:** Base^{Expoente} = Potência.
- **Definições Importantes:**- a^0 = 1 (todo número elevado a zero é 1).
    - a^1 = a.

- **Propriedades (Altamente Cobradas):**1. **Produto de mesma base:** Mantém a base e **soma** os expoentes (a^m \cdot a^n = a^{m+n}).
    2. **Divisão de mesma base:** Mantém a base e **subtrai** os expoentes (a^m / a^n = a^{m-n}).
    3. **Potência de potência:** Mantém a base e **multiplica** os expoentes ((a^m)^n = a^{m \cdot n}).
    4. **Expoente Negativo:** Inverte-se a base e o expoente torna-se positivo (a^{-n} = \frac{1}{a^n}).

### Radiciação

Operação inversa da potenciação.

- **Conversão Raiz-Potência:** Toda raiz pode ser escrita como potência de expoente fracionário.
- \sqrt[n]{a^m} = a^{\frac{m}{n}}
- *Mnemônico: "Quem está por dentro (sol), está por cima. Quem está por fora (sombra), está por baixo."*
- **Operações com Raízes:**- Multiplicação/Divisão: Só é possível direta se os índices forem iguais. Conserva-se o índice e opera-se os radicandos.
    - Soma/Subtração: Só é possível se o índice **e** o radicando forem idênticos (ex: 2\sqrt{2} + 3\sqrt{2} = 5\sqrt{2}). Não se pode somar \sqrt{2} + \sqrt{3}.

- **Racionalização:** Processo de eliminar a raiz do denominador de uma fração, multiplicando numerador e denominador pelo mesmo radical (ou pelo conjugado). ⸻

### 3\. Expressões Numéricas

Regras de precedência para resolver "contas em cadeia".

**Ordem de Resolução (Hierarquia):**

1. **Símbolos de associação:**- 1º: Parênteses ( )
    - 2º: Colchetes [ ]
    - 3º: Chaves { }

2. **Operações:**- 1º: Potenciação ou Radiciação.
    - 2º: Multiplicação ou Divisão (na ordem em que aparecem).
    - 3º: Adição ou Subtração.

**Regra de Sinais (Multiplicação/Divisão):**

- Sinais iguais (\+ com \+ ou \- com \-) \rightarrow Resultado **Positivo**.
- Sinais diferentes (\+ com \-) \rightarrow Resultado **Negativo**.
- *Dica:* Base negativa elevada a expoente **par** fica positiva. Base negativa elevada a expoente **ímpar** continua negativa. ⸻

### 4\. Expressões Algébricas

Introdução de variáveis (letras) junto aos números.

- **Termos Semelhantes:** São termos que possuem a mesma **parte literal** (as mesmas letras com os mesmos expoentes). - *Exemplo:* 3x^2 e 5x^2 são semelhantes. 3x^2 e 3x **não** são.
    - **Regra:** Apenas termos semelhantes podem ser somados ou subtraídos.

- **Fatoração (Colocar em Evidência):**
- Processo inverso da propriedade distributiva. Identifica-se um fator comum a todos os termos e isola-se ele multiplicando o restante. - *Exemplo:* 2x + 2y = 2(x+y).

### Produtos Notáveis (Itens Mais Cobrados)

São padrões de multiplicação que economizam tempo e são vitais para simplificações:

1. **Quadrado da Soma:**
2. (a + b)^2 = a^2 + 2ab + b^2
3. **Quadrado da Diferença:**
4. (a - b)^2 = a^2 - 2ab + b^2
5. **Produto da Soma pela Diferença (Diferença de Quadrados):**
6. (a + b)(a - b) = a^2 - b^2 ⸻

### 💡 Destaques e Pontos de Atenção (Para a Prova)

- **Vírgula na Soma/Subtração:** Erro comum é não alinhar as vírgulas.
- **Relação Fundamental da Divisão:** Muitas questões de "problemas numéricos" são resolvidas apenas montando a equação D = d \times q + r.
- **Expoente Fracionário:** Saber transformar \sqrt[n]{a^m} em a^{m/n} é crucial para simplificar expressões complexas.
- **Erro Clássico em Raízes:** Lembrar que \sqrt{a + b} \neq \sqrt{a} + \sqrt{b}. A raiz não se distribui na soma/subtração.
- **Produtos Notáveis:** Identificar (a^2 - b^2) em uma questão e saber transformar em (a+b)(a-b) é frequentemente o "pulo do gato" para cortar termos em frações algébricas.

## Resumo: Matemática e Raciocínio Lógico - Potências de Dez e Unidades de Medida

Este resumo abrange os conceitos fundamentais de manipulação numérica e sistemas de medidas, focando nos pontos de maior incidência em provas, como conversões, notação científica e equivalências de volume.

### 1\. Potências de Dez

As potências de base 10 são fundamentais para simplificar a escrita de números muito grandes ou muito pequenos.

- **Expoentes Positivos:** Representam números inteiros. O expoente indica o **número de zeros**. - Ex: 10^4 = 10.000 (quatro zeros).

- **Expoentes Negativos:** Representam números decimais. O expoente indica o **número de casas após a vírgula**. - Ex: 10^{-4} = 0,0001 (quatro casas decimais, sendo três zeros e o dígito 1).

### Notação Científica

Formato padrão para expressar números: **A \times 10^N**

- **Regra Fundamental:** O coeficiente **A** deve ser um número tal que **1 \leq A < 10**.
- **N** é um número inteiro.
- **Método Prático:**- Ao mover a vírgula para a **esquerda**, o expoente **aumenta** (soma-se).
    - Ao mover a vírgula para a **direita**, o expoente **diminui** (subtrai-se).

### Ordem de Grandeza

É a potência de 10 mais próxima do valor real do número. Para determiná-la, primeiro coloca-se o número em notação científica (A \times 10^N) e compara-se A com \sqrt{10} (aprox. **3,16**).

- Se **A < 3,16**: A ordem de grandeza é **10^N**.
- Se **A \geq 3,16**: A ordem de grandeza é **10^{N+1}**. ⸻

### 2\. Unidades de Medida

### Unidades de Tempo

Base sexagesimal (base 60) para minutos e segundos.

- 1 minuto = 60 segundos
- 1 hora = 60 minutos = 3.600 segundos
- 1 dia = 24 horas = 1.440 minutos = 86.400 segundos

**⚠️ Ponto de Atenção (Operações):**

- **Subtração:** Se precisar subtrair minutos e o minuendo for menor que o subtraendo, deve-se "pedir emprestado" para as horas (1h vira 60min).
- **Conversão Decimal:** 5,1 horas **não** é 5h 10min. Deve-se multiplicar a parte decimal por 60. - 5,1h = 5h + (0,1 \times 60)min = 5h \ 6min.

### Sistema Métrico Decimal (Comprimento, Massa e Capacidade)

Utiliza-se prefixos padrões para múltiplos e submúltiplos. A conversão é feita multiplicando ou dividindo por 10 a cada "pulo" na tabela.

| Prefixo   | Símbolo   | Fator     |
| --------- | --------- | --------- |
| Quilo     | k         | 10^3      |
| Hecto     | h         | 10^2      |
| Deca      | da        | 10^1      |
| BASE      | m / g / l | 10^0      |
| Deci      | d         | 10^{-1}   |
| Centi     | c         | 10^{-2}   |
| Mili      | m         | 10^{-3}   |

**Regra de Conversão:**

- Deslocar para a **direita**: Multiplicar por 10 (ou andar a vírgula para direita).
- Deslocar para a **esquerda**: Dividir por 10 (ou andar a vírgula para esquerda).

**Prefixos Especiais (Avançados):**

- **Giga (G):** 10^9
- **Mega (M):** 10^6
- **Micro (\mu):** 10^{-6}
- **Nano (n):** 10^{-9}

**Conversões Importantes de Massa:**

- **1 Tonelada (ton)** = 1.000 kg.
- **1 Arroba (@)** \approx 15 kg.

### Unidades de Área (m^2) e Agrárias

Na conversão de área, cada "pulo" na tabela equivale a multiplicar ou dividir por **100** (10^2).

**Equivalências Agrárias (Muito Cobrado):**

- **1 Hectare (ha)** = 1 \ hm^2 = 10.000 \ m^2.
- **1 Are (a)** = 1 \ dam^2 = 100 \ m^2.

### Unidades de Volume (m^3)

Na conversão de volume cúbico, cada "pulo" na tabela equivale a multiplicar ou dividir por **1\.000** (10^3).  
⸻

### 3\. Equivalência entre Volume (Capacidade) e Volume Cúbico

Este é o tópico mais recorrente em provas que envolvem geometria e medidas. É essencial memorizar as pontes entre o sistema de litros e o sistema de metros cúbicos.

- **1 \ m^3 = 1.000 \ \text{litros}**
- **1 \ dm^3 = 1 \ \text{litro}** (Fundamental)
- **1 \ cm^3 = 1 \ \text{mililitro (mL)}**

### Relação Massa x Volume (Densidade)

A densidade (d) é a relação entre massa (M) e volume (V): d = \frac{M}{V}.

**Para a ÁGUA pura:**

- 1 \ \text{Litro} = 1 \ kg
- 1 \ mL = 1 \ g

## Resumo Teórico: Matemática e Raciocínio Lógico (Múltiplos, Divisores, MMC e MDC)

Este resumo condensa os principais conceitos teóricos, regras e "bizus" para resolução de questões da banca FCC e similares, focando nos tópicos de alta incidência em provas.

### 1\. Múltiplos e Divisores

### Conceitos Fundamentais

- **Múltiplo:** Um número inteiro A é múltiplo de B quando A pode ser escrito como A = B \times k (onde k é inteiro).
- **Divisor:** Se a divisão de A por B deixa **resto zero**, dizemos que: - B é divisor de A.
    - A é divisível por B.

- **Relação:** Se B é divisor de A, então A é múltiplo de B.

### Regras de Divisibilidade (Ferramentas de Agilidade)

Para ganhar tempo, é essencial memorizar as regras abaixo:

- **Por 2:** O número deve ser **par** (terminar em 0, 2, 4, 6 ou 8).
- **Por 3:** A **soma dos algarismos** deve ser divisível por 3.
- **Por 4:** Os **dois últimos algarismos** formam um número divisível por 4 (ou terminam em 00).
- **Por 5:** O número termina em **0 ou 5**.
- **Por 6:** Deve ser divisível por **2 e por 3** simultaneamente.
- **Por 8:** Os **três últimos algarismos** formam um número divisível por 8 (ou 000).
- **Por 9:** A **soma dos algarismos** deve ser divisível por 9.
- **Por 10:** Termina em 0.
- **Por 11:** A soma dos algarismos de ordem **par** menos a soma dos algarismos de ordem **ímpar** resulta em um número divisível por 11 (incluindo 0). - *Exemplo 5016:* (1+5) - (6+0) = 6 - 6 = 0 (Divisível).

- **Por 12:** Deve ser divisível por **3 e por 4** simultaneamente.
- **Por 15:** Deve ser divisível por **3 e por 5** simultaneamente. ⸻

### 2\. Números Primos e Fatoração

### Números Primos

São números naturais maiores que 1 que possuem apenas dois divisores: o 1 e ele mesmo.

- **Importante decorar os primeiros 15:** 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47.
- **Verificação de primalidade:** Divide-se o número sucessivamente pelos primos (2, 3, 5...) até que o quociente seja **menor ou igual** ao divisor. Se nenhuma divisão for exata até esse ponto, o número é primo.

### Decomposição em Fatores Primos

Todo número composto pode ser escrito como um produto de números primos.

- *Exemplo:* 60 = 2 \times 2 \times 3 \times 5 = 2^2 \times 3^1 \times 5^1.

### Quantidade de Divisores

Para saber *quantos* divisores um número tem sem listá-los:

1. Faça a fatoração em primos.
2. Pegue os expoentes de cada fator primo.
3. Some 1 a cada expoente e multiplique os resultados. - *Exemplo (60):* 2^2 \times 3^1 \times 5^1 \rightarrow (2+1) \times (1+1) \times (1+1) = 3 \times 2 \times 2 = 12 divisores.

- **Nota:** A quantidade de divisores **inteiros** (positivos e negativos) é o dobro da quantidade de divisores naturais. ⸻

### 3\. Mínimo Múltiplo Comum (MMC)

O MMC é o **menor** número que é múltiplo comum a todos os números dados.

### Como Calcular

1. **Método da Fatoração:** Decompor em fatores primos. O MMC é o produto de **todos** os fatores (comuns e não comuns) elevados aos seus **maiores expoentes**.
2. **Decomposição Simultânea (Mais prático):** Divide-se todos os números ao mesmo tempo. Quando um número não for divisível, repete-se ele. Multiplica-se todos os fatores obtidos.

### Quando usar MMC? (Palavras-Chave)

Use MMC quando a questão envolver:

- **Tempo:** "Daqui a quanto tempo acontecerá de novo?", "Próximo encontro".
- **Ciclos:** Pessoas correndo em círculos, luzes piscando em intervalos diferentes.
- **Coincidência:** Quando eventos periódicos vão ocorrer simultaneamente.
- **Dica:** O resultado procurado geralmente é **MAIOR** que os números dados no problema. ⸻

### 4\. Máximo Divisor Comum (MDC)

O MDC é o **maior** número que divide todos os números dados sem deixar resto.

### Como Calcular

1. **Método da Fatoração:** Decompor em fatores primos. O MDC é o produto apenas dos fatores primos **comuns** elevados aos seus **menores expoentes**.
2. **Eliminação:** Se um número é divisor do outro, o MDC é o menor deles. (Ex: MDC de 10 e 30 é 10).

### Quando usar MDC? (Palavras-Chave)

Use MDC quando a questão envolver:

- **Divisão em partes iguais:** Dividir grupos, fitas, terrenos.
- **Máximo/Maior possível:** "O maior tamanho de pedaço possível", "O maior número de grupos".
- **Sem sobras:** "Não pode sobrar nada", "Sem desperdício".
- **Dica:** O resultado procurado geralmente é **MENOR** que os números dados no problema. ⸻

### 5\. Resumo Comparativo: MMC vs MDC

Para não errar na hora da prova, faça a pergunta: **"Preciso de um valor maior ou menor que os dados?"**

| Característica                                    | MMC (Mínimo Múltiplo Comum)                       | MDC (Máximo Divisor Comum)                        |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| Conceito                                          | Múltiplo comum                                    | Divisor comum                                     |
| Resultado esperado                                | Maior que os números originais                    | Menor que os números originais                    |
| Contexto típico                                   | Encontros futuros, ciclos temporais, repetições.  | Divisão de objetos, cortes, agrupamentos máximos. |
| Fatores Primos                                    | Todos os fatores com maiores expoentes.           | Apenas fatores comuns com menores expoentes.      |

### Propriedade Importante

Para dois números A e B:  
MMC(A, B) \times MDC(A, B) = A \times B

### 6\. Itens Mais Cobrados (Destaques)

1. **Problemas de Encontro (MMC):** Questões clássicas de relógios despertando, corredores em pista circular ou escalas de plantão. Calcular o MMC dos tempos e somar ao horário inicial.
2. **Problemas de Corte/Divisão (MDC):** Questões sobre cortar fitas, madeiras ou dividir funcionários em grupos iguais com o maior tamanho possível.
3. **Cálculo de Quantidade de Divisores:** Frequentemente cobrado isoladamente ou como passo intermediário.
4. **Primalidade e Restos:** Questões que pedem o resto de uma divisão após operações, ou identificação de números primos em intervalos.

Aqui está um resumo rico e estruturado em Markdown, focado na teoria e nos pontos de maior incidência em provas (itens mais cobrados), ignorando a resolução passo a passo das questões, mas extraindo o aprendizado delas.

## Resumo: Frações, Razão, Proporção e Proporcionalidade

### 1\. Frações e Operações Básicas

As frações são a base para entender razão, proporção e porcentagem. O domínio das operações básicas é pré-requisito fundamental.

### Conceitos Fundamentais

- **Definição:** Uma fração \frac{a}{b} representa uma divisão, onde **a** é o Numerador (parte) e **b** é o Denominador (todo).
- **Fração Irredutível:** Quando a e b são **primos entre si** (não possuem divisores em comum além de 1). Ex: \frac{2}{5}.
- **Mínimo Múltiplo Comum (MMC):** Essencial para soma e subtração de frações. - *Dica:* Se um número é múltiplo do outro, o MMC é o maior deles. Ex: MMC(5, 10) = 10.

**Operações com Frações**

| Operação                                                                             | Método                                                                               | Exemplo                                                                              |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Soma/Subtração                                                                       | Igualar denominadores via MMC. Somar/subtrair numeradores.                           | \\frac{1}{3} + \\frac{1}{5} = \\frac{5+3}{15} = \\frac{8}{15}                        |
| Multiplicação                                                                        | Multiplica numerador com numerador e denominador com denominador.                    | \\frac{2}{3} \\times \\frac{5}{7} = \\frac{10}{21}                                   |
| Divisão                                                                              | Mantém a primeira fração e multiplica pelo inverso da segunda.                       | \\frac{2}{3} \\div \\frac{5}{7} = \\frac{2}{3} \\times \\frac{7}{5} = \\frac{14}{15} |

### 💡 Pontos Mais Cobrados (Dicas de Prova)

1. **A palavra "DE" e "DO":** Em problemas matemáticos, essas preposições indicam **multiplicação**. - *Exemplo:* \frac{1}{3} **de** 600 = \frac{1}{3} \times 600 = 200.

2. **Fração Complementar:** Se consumimos \frac{2}{5} de algo, o que sobra é o complemento para o inteiro: 1 - \frac{2}{5} = \frac{3}{5}. - *Problema Clássico:* "Gastou 1/3 do salário, depois gastou 1/4 do **restante**".
    - *Cálculo:* Restou \frac{2}{3}. O segundo gasto é \frac{1}{4} \times \frac{2}{3}.

3. **Achar o Todo a partir da Parte:** Se \frac{2}{3} de um valor equivalem a 120, para achar o total, usa-se o recurso "Inverte e Multiplica": - Total = 120 \times \frac{3}{2} = 180.

### Dízimas Periódicas

Para converter dízimas em frações (fração geratriz):

- **Simples:** O período vai para o numerador; para cada algarismo do período, coloca-se um 9 no denominador. - 0,444... = \frac{4}{9}
    - 0,1212... = \frac{12}{99} ⸻

### 2\. Razão e Proporção

### Razão

É a comparação entre duas grandezas através da divisão. A razão entre A e B é \frac{A}{B} (lê-se "A está para B").

- **Cuidado:** A ordem importa. A razão de homens para mulheres é diferente da razão de mulheres para homens.
- **Escala:** É um tipo especial de razão muito cobrada.
- Escala = \frac{\text{Medida no Desenho}}{\text{Medida Real}}- *Atenção:* Sempre converta as unidades para ficarem iguais (geralmente cm com cm) antes de calcular.

### Proporção

É a igualdade entre duas razões: \frac{A}{B} = \frac{C}{D}.

- **Propriedade Fundamental (Multiplicação Cruzada):** O produto dos extremos é igual ao produto dos meios.
- A \times D = B \times C

### 💡 Propriedades Poderosas (Atalhos)

Para resolver problemas complexos onde se conhece a **soma** ou a **diferença** dos termos:

1. **Propriedade da Soma:**
2. Se \frac{a}{b} = \frac{c}{d}, então:
3. \frac{a}{b} = \frac{c}{d} = \frac{a+c}{b+d}- *Uso:* Quando o problema dá a proporção entre duas partes e o valor total (soma).

4. **Propriedade da Subtração:**
5. Se \frac{a}{b} = \frac{c}{d}, então:
6. \frac{a}{b} = \frac{c}{d} = \frac{a-c}{b-d}- *Uso:* Quando o problema dá a proporção e a diferença entre as partes (ex: "A tem 200 a mais que B"). ⸻

### 3\. Proporcionalidade

Identificar se a relação é direta ou inversa é o passo crucial para resolver as questões.

### Grandezas Diretamente Proporcionais (GDP)

- **Conceito:** Se uma grandeza aumenta, a outra aumenta na mesma proporção.
- **Fórmula:** A razão é constante.
- \frac{A}{B} = k \quad \text{(Constante)}
- **Gráfico:** É uma reta que passa pela origem.
- **Divisão em Partes Diretas:**- Para dividir um número N em partes proporcionais a a, b, c:
    - Partes: k \cdot a, \quad k \cdot b, \quad k \cdot c.
    - k \cdot a + k \cdot b + k \cdot c = N (Ache k e substitua).

### Grandezas Inversamente Proporcionais (GIP)

- **Conceito:** Se uma grandeza aumenta, a outra diminui na mesma proporção (se uma dobra, a outra cai pela metade).
- **Fórmula:** O produto é constante.
- A \times B = k \quad \text{(Constante)}
- **Gráfico:** É uma curva (hipérbole).
- **Divisão em Partes Inversas:**- Dividir em partes inversamente proporcionais a a, b, c é o mesmo que dividir diretamente proporcional a \frac{1}{a}, \frac{1}{b}, \frac{1}{c}.
    - Partes: \frac{k}{a}, \quad \frac{k}{b}, \quad \frac{k}{c}.

### Regra de Sociedade (Divisão de Lucros/Prejuízos)

É uma aplicação clássica de proporcionalidade composta. O lucro (ou prejuízo) deve ser dividido proporcionalmente ao **Capital Investido** e ao **Tempo** de investimento.

- O lucro de cada sócio é diretamente proporcional ao produto: (\text{Capital} \times \text{Tempo}).
- \frac{\text{Lucro A}}{C\_A \cdot T\_A} = \frac{\text{Lucro B}}{C\_B \cdot T\_B} = k

### 💡 Resumo Prático para Provas

1. **Diretamente:** Divide-se pelo número (\frac{A}{2} = \frac{B}{3} = k).
2. **Inversamente:** Multiplica-se pelo número (2A = 3B = k).
3. **Misto:** Se A é direto a B e inverso a C:
4. \frac{A \cdot C}{B} = k

## Resumo: Regra de Três - Matemática e Raciocínio Lógico

Este resumo abrange os conceitos fundamentais, métodos de resolução e as principais armadilhas ("pegadinhas") sobre Regra de Três Simples e Composta, com foco na banca FCC e em concursos públicos.  
⸻

### 1\. Introdução e Conceito Base

A **Regra de Três** é uma ferramenta prática para resolução de problemas que envolvem **proporcionalidade**. O segredo não é apenas decorar o cruzamento de números, mas entender a relação entre as grandezas.

- **Regra de Três Simples:** Relaciona **duas** grandezas.
- **Regra de Três Composta:** Relaciona **três ou mais** grandezas. ⸻

### 2\. Regra de Três Simples

O procedimento padrão consiste em identificar as grandezas, montar uma tabela e analisar a proporcionalidade.

### Passo a Passo para Resolução:

1. **Identificação:** Coloque as grandezas de mesma espécie na mesma coluna.
2. **Análise de Proporcionalidade (O passo mais importante):**- **Grandezas Diretamente Proporcionais:** Quando uma aumenta, a outra também aumenta (e vice-versa). - *Exemplo:* Quantidade de tinta e área pintada. Quanto mais tinta, maior a área.
        - **Cálculo:** Multiplica-se **cruzado** (em "X").

    - **Grandezas Inversamente Proporcionais:** Quando uma aumenta, a outra diminui. - *Exemplo:* Número de operários e tempo de obra. Quanto mais operários, *menor* o tempo.
        - **Cálculo:** Multiplica-se **em linha** (direto) ou inverte-se uma das colunas antes de cruzar.

### Exemplo Prático (Inversa):

- 4 operários -> 45 minutos
- 3 operários -> x minutos
- *Cálculo:* 4 \cdot 45 = 3 \cdot x \rightarrow 180 = 3x \rightarrow x = 60 minutos.

> **💡 Dica de Ouro:** Jamais multiplique cruzado automaticamente sem antes perguntar: "Se eu aumento isso, o outro aumenta ou diminui?". Se diminuir, a multiplicação é em linha.

⸻

### 3\. Regra de Três Composta

Utilizada quando há mais de duas variáveis influenciando o resultado. A organização é fundamental para não errar.

### O Método das Setas (Tabela):

1. **Coluna de Referência:** Isole a grandeza que possui a incógnita (x). Esta é a sua referência. Coloque uma seta (ex: para baixo) nela para padronizar.
2. **Análise Individual:** Compare cada uma das outras grandezas **exclusivamente** com a grandeza de referência, esquecendo as demais momentaneamente. - Se for **Direta**: Coloque a seta no mesmo sentido da referência.
    - Se for **Inversa**: Coloque a seta no sentido oposto.

### Montagem da Equação:

A razão da grandeza de referência fica isolada de um lado da igualdade. Do outro lado, multiplicam-se as razões das outras grandezas.

\frac{\text{Ref}\_1}{\text{Ref}\_2} = \frac{\text{VarA}\_1}{\text{VarA}\_2} \cdot \frac{\text{VarB}\_1}{\text{VarB}\_2} \cdot ...

> **⚠️ Atenção Crítica:** Se a grandeza for **inversamente proporcional**, você deve **inverter a fração** (o número de baixo vai para cima) na hora de montar a equação.

⸻

### 4\. Tópicos Avançados e Itens Mais Cobrados (Baseado nas Questões)

Durante a resolução das questões comentadas, surgiram conceitos específicos que as bancas adoram cobrar para confundir o candidato. Fique atento a estes cenários:

### A. Problemas de "Torneiras" ou Trabalho em Equipe (Soma de Eficiências)

Quando a questão dá o tempo individual de duas pessoas (ou torneiras) e pede o tempo se trabalharem juntas.

- Não se faz regra de três direta com os tempos. Soma-se as **velocidades** (inverso do tempo).
- **Fórmula:** \frac{1}{T\_{total}} = \frac{1}{T\_1} + \frac{1}{T\_2}
- *Exemplo (Questão 2):* Equipe A faz em 4 dias, Equipe B em 6 dias. Juntas: \frac{1}{4} + \frac{1}{6} = \frac{5}{12}. O tempo total é o inverso: \frac{12}{5} = 2,4 dias.

### B. Trabalho Parcial / Tempo Restante

Muitas questões (como a Questão 1 e 7 da lista comentada) colocam uma situação onde o trabalho começa, passa-se um tempo, e depois as condições mudam (mais pessoas chegam ou saem).

- **Estratégia:** Esqueça o que já passou. Monte a Regra de Três considerando apenas o **trabalho que falta** e o **tempo restante**.
- *Exemplo:* Se tinham comida para 60 dias e passaram-se 20 dias, a nova regra de três começa considerando comida para os 40 dias restantes.

### C. Grandezas de Porcentagem e Fração

Se o trabalho é dado em frações (ex: construiu 3/7 da obra), trate essa fração como a grandeza "Obra" ou "Tarefa".

- Quanto **maior** a fração da obra a ser feita, **mais** tempo é necessário (Diretamente Proporcionais).

### D. Ciclos e Voltas (Pistas Circulares)

Em questões de corrida (como a Questão 6), compare o deslocamento de um corredor em relação ao outro para estabelecer a proporção.

- Se Corredor A completa 200m enquanto B completa 185m, essa é a razão constante entre eles para projetar voltas futuras. ⸻

### Resumo Visual do Processo de Decisão

1. Ler o enunciado e identificar as grandezas.
2. Separar a coluna onde está o X.
3. **Perguntar para o X:**- "Quanto mais [Grandeza A], eu preciso de mais ou menos X?"
    - Resposta "Mais" \rightarrow **Direta** (Mantém a fração).
    - Resposta "Menos" \rightarrow **Inversa** (Inverte a fração).

4. Igualar a coluna do X ao produto das outras colunas (já ajustadas/invertidas).
5. Simplificar as frações antes de multiplicar para ganhar tempo.

## Resumo Teórico: Matemática e Raciocínio Lógico (Porcentagem)

Este resumo abrange os conceitos fundamentais, fórmulas e métodos de resolução rápida para problemas de porcentagem, com foco nas abordagens mais cobradas em concursos públicos.  
⸻

### 1\. Conceito e Formas de Representação

O termo **porcentagem** (ou percentagem) deriva do latim *per centum* (por cem). Matematicamente, representa uma **razão cujo denominador é igual a 100**.

Existem três formas principais de representar uma porcentagem, e o trânsito entre elas é essencial para a resolução de questões:

1. **Forma Percentual:** Utiliza o símbolo %. Ex: **15%**
2. **Forma Fracionária:** Uma fração sobre 100. Ex: **\frac{15}{100}**
3. **Forma Unitária (ou Decimal):** O resultado da divisão. Ex: **0,15**

> **Dica de Ouro:** A **Forma Unitária** é a mais importante para cálculos na Matemática Financeira e para montar equações rápidas, pois permite operar diretamente na calculadora ou no papel sem carregar frações. Basta "andar" com a vírgula duas casas para a esquerda.

⸻

### 2\. Cálculo da Porcentagem de um Número

A preposição **"de"** (e suas variações: da, do, dos) em matemática indica uma operação de **MULTIPLICAÇÃO**.

Para calcular k% de um valor V:

1. Converta a porcentagem para fração ou decimal.
2. Multiplique pelo valor.

**Exemplo:** 15% **de** 600  
0,15 \times 600 = 90  
⸻

### 3\. Transformação de Fração em Taxa Percentual

Para converter qualquer fração ordinária (\frac{a}{b}) em porcentagem:

- **Método:** Multiplique a fração por **100**.

**Exemplo:** \frac{4}{5} em porcentagem:  
\frac{4}{5} \times 100 = \frac{400}{5} = 80%  
⸻

### 4\. Aumentos e Descontos Percentuais (Tópico de Alta Incidência)

Este é um dos pontos mais cobrados. Ao invés de calcular a porcentagem e somar/subtrair depois, utilizamos **Fatores de Multiplicação** para chegar ao valor final diretamente.

Seja i a taxa percentual (na forma unitária/decimal):

### 4\.1. Aumento Percentual

Multiplica-se o valor original por **(1 + i)**.

- Aumento de 20% (i=0,2): Fator de multiplicação = **1,2**
- Fórmula: V\_{final} = V\_{inicial} \times (1 + i)

### 4\.2. Desconto Percentual

Multiplica-se o valor original por **(1 - i)**.

- Desconto de 20% (i=0,2): Fator de multiplicação = **0,8**
- Fórmula: V\_{final} = V\_{inicial} \times (1 - i) ⸻

### 5\. Aumentos e Descontos Sucessivos

**Regra Fundamental:** Porcentagens sucessivas **NÃO** se somam. Elas se acumulam sobre o valor atualizado (juros compostos).

Para calcular o valor final após várias operações (aumentos ou descontos), multiplicamos o valor inicial por todos os fatores sucessivamente:

V\_{final} = V\_{inicial} \times (1 \pm i\_1) \times (1 \pm i\_2) \times \dots \times (1 \pm i\_n)

> **Pegadinha Clássica de Prova:**
> 
> "Um produto aumentou 10% e depois teve um desconto de 10%. Ele voltou ao preço original?"
> 
> **NÃO!**
> 
> Cálculo: 100 \times 1,10 \times 0,90 = 99.
> 
> O valor final será **menor** que o inicial. Sempre que houver um aumento e um desconto de mesma taxa (nessa ordem ou inversa), haverá prejuízo/redução em relação ao valor inicial.

⸻

### 6\. Variação Percentual (\Delta%)

Muitas questões pedem quanto variou um valor (a taxa de crescimento ou decrescimento). A fórmula geral é:

\Delta% = \frac{V\_{final} - V\_{inicial}}{V\_{inicial}} \times 100

Basicamente: **(A diferença / O valor inicial) \times 100\.**

> **Estratégia de Resolução:** Se a questão não der o valor inicial (apenas as taxas), **arbitre o valor inicial como 100**. O resultado final da diferença será a própria porcentagem.
> 
> *Exemplo:* Saiu de 100 e foi para 139,2. A variação é 39,2%.

⸻

### 7\. Variação Acumulada

Para descobrir a taxa única que substitui várias taxas sucessivas (sem calcular o valor financeiro), usamos:

(1 + i\_{acumulada}) = (1 \pm i\_1) \times (1 \pm i\_2) \times \dots

1. Multiplique todos os fatores acumulados.
2. Subtraia 1 do resultado.
3. O que sobrar é a taxa acumulada (em decimal).

**Exemplo:** Aumentos sucessivos de 10% e 20%.  
Fator\_{total} = 1,1 \times 1,2 = 1,32  
Taxa = 1,32 - 1 = 0,32 \rightarrow \textbf{32%}  
*(Note que 32% é diferente da soma simples 10+20=30)*.  
⸻  
**Resumo Visual dos Itens Mais Cobrados**

| Situação                              | O que fazer                           | Fator Multiplicativo                  |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| Calcular % de um número               | Multiplicar a decimal pelo número     | 0,xx \\times N                        |
| Aumento de X%                         | Somar a taxa a 1                      | (1 + i)                               |
| Desconto de X%                        | Subtrair a taxa de 1                  | (1 - i)                               |
| Variações Sucessivas                  | Multiplicar os fatores                | F\_1 \\times F\_2 \\times F\_3 \\dots |
| Questão sem valor em R$               | Arbitrar valor inicial                | Usar 100                              |

## Resumo Teórico: Matemática e Raciocínio Lógico (TRT-SC)

Este resumo condensa os principais conceitos voltados para a resolução de Equações de Primeiro e Segundo Grau, bem como Sistemas de Equações. O material enfatiza não apenas a manipulação algébrica, mas a capacidade de transformar problemas de texto (contextualizados) em linguagem matemática.  
⸻

### 1\. Equações de Primeiro Grau

Uma equação é uma relação de igualdade entre duas expressões matemáticas que envolvem pelo menos uma incógnita (geralmente representada por x).

- **Identificação:** O maior expoente da incógnita é 1. - Exemplo: x + 1 = 3x - 4.

- **Conceito da Balança:** A equação deve ser tratada como uma balança em equilíbrio. Tudo o que é feito de um lado (somar, subtrair, multiplicar, dividir) deve ser feito obrigatoriamente do outro lado para manter a igualdade.

**Roteiro de Resolução:**

1. **Isolamento:** O objetivo é deixar a incógnita sozinha em um dos lados da igualdade.
2. **Manipulação:**- Termos somando passam para o outro lado subtraindo (e vice-versa).
    - Termos multiplicando passam dividindo (e vice-versa).
    - *Atenção:* Ao multiplicar ou dividir por um número negativo, a regra de sinais deve ser respeitada.

**Dica de Interpretação de Texto:**  
A maior parte das questões de concurso exige a **modelagem matemática**.

- "Total de processos" \rightarrow x
- "Retirou processos" \rightarrow Subtração (\-)
- "Colocou processos" \rightarrow Adição (\+)
- "Igualdade de quantidades" \rightarrow sinal de igual (=) ⸻

### 2\. Sistemas de Equações

Quando temos mais de uma quantidade desconhecida (incógnita), precisamos de mais informações para encontrar uma solução única.

- **Regra de Ouro:** Se há **duas** incógnitas (x e y), precisamos de **duas** equações distintas para resolver o sistema. Se houver três incógnitas, precisaremos de três equações, e assim por diante.

**Método da Substituição (Mais cobrado):**

1. Escolha uma das equações e isole uma variável (ex: x = 4 - y).
2. Substitua essa expressão na **outra** equação. Isso transformará o problema em uma equação de primeiro grau simples com apenas uma variável.
3. Após encontrar o valor da primeira variável, substitua-o na equação isolada inicialmente para achar a segunda. ⸻

### 3\. Equações de Segundo Grau

São equações onde o expoente máximo da incógnita é 2.

- **Forma Geral:** ax^2 + bx + c = 0, onde a \neq 0.
- **Coeficientes:**- a: Coeficiente dominante (acompanha o x^2).
    - b: Coeficiente secundário (acompanha o x).
    - c: Termo independente (número sozinho).

### Método de Resolução: Fórmula de Bhaskara

Como não é possível isolar o x diretamente como na equação de primeiro grau, utilizamos a fórmula clássica.  
**Passo 1: Calcular o Discriminante (\Delta ou Delta)**  
\Delta = b^2 - 4 \cdot a \cdot c  
  
**Passo 2: Calcular as Raízes**  
x = \frac{-b \pm \sqrt{\Delta}}{2a}

O sinal \pm indica que a equação pode gerar dois resultados: um usando a soma e outro a subtração.

### Análise do Discriminante (\Delta)

O valor do Delta nos diz antecipadamente quantas raízes reais a equação possui. Isso é frequentemente cobrado em questões teóricas:

- **\Delta > 0 (Positivo):** A equação possui **duas raízes reais e distintas**.
- **\Delta = 0 (Nulo):** A equação possui **duas raízes reais e iguais** (ou uma única raiz real dupla).
- **\Delta < 0 (Negativo):** A equação **não possui raízes reais** (solução vazia no conjunto dos Reais). ⸻

### 4\. Técnicas Avançadas e Atalhos

### Forma Fatorada (Produto Nulo)

Algumas equações aparecem na forma de produto, ex: (x - 1) \cdot (x + 5) = 0.

- **Lógica:** Para um produto dar zero, pelo menos um dos fatores deve ser zero.
- **Resolução Rápida:** Iguale cada termo a zero separadamente. - x - 1 = 0 \Rightarrow x = 1
    - x + 5 = 0 \Rightarrow x = -5

### Relações de Girard (Soma e Produto)

Ferramenta poderosa para ganhar tempo ou resolver questões que pedem apenas a soma ou o produto das raízes sem precisar calcular cada uma delas.

Dada a equação ax^2 + bx + c = 0:

- **Soma das Raízes (S):**

- x\_1 + x\_2 = -\frac{b}{a}

- **Produto das Raízes (P):**

- x\_1 \cdot x\_2 = \frac{c}{a}

> **Exemplo Prático:** Se a equação é x^2 - 5x + 6 = 0 (onde a=1):

- A soma das raízes deve ser \-(-5)/1 = 5.
- O produto deve ser 6/1 = 6.
- Quais números somados dão 5 e multiplicados dão 6? Resposta: **2 e 3**. (Resolve-se mentalmente sem Bhaskara).

## Resumo: Introdução à Estatística e Análise de Dados

Este resumo abrange os conceitos fundamentais, tipos de variáveis, séries, distribuição de frequências e representações gráficas, com foco nos tópicos mais recorrentes em provas de concursos.  
⸻

### 1\. Introdução e Divisão da Estatística

A Estatística é a ciência que estuda a coleta, organização, análise e interpretação de dados. Ela é tradicionalmente dividida em três grandes ramos:

- **Estatística Descritiva (Dedutiva):** Responsável pela **coleta, organização e descrição** dos dados. O objetivo é resumir as informações através de tabelas, gráficos e medidas (como média e desvio padrão).
- **Estatística Probabilística:** Estabelece modelos matemáticos para explicar fenômenos aleatórios e prever chances de ocorrência.
- **Estatística Inferencial (Indutiva):** Responsável pela **análise e interpretação**. A partir de uma amostra, tira conclusões (infere) sobre a população total, auxiliando na tomada de decisão. ⸻

### 2\. Conceitos Iniciais (Essencial)

Estes conceitos são a base da disciplina e frequentemente cobrados em questões teóricas:

| Conceito                                                                                                    | Definição                                                                                                   |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| População                                                                                                   | Conjunto de TODOS os elementos (indivíduos ou objetos) que possuem uma característica comum a ser estudada. |
| Amostra                                                                                                     | Um subconjunto representativo extraído da população.                                                        |
| Censo                                                                                                       | Estudo que abrange todos os elementos da população.                                                         |
| Amostragem                                                                                                  | Técnica/processo de seleção dos elementos da amostra.                                                       |
| Parâmetro                                                                                                   | Medida numérica que descreve uma característica da População (ex: média populacional).                      |
| Estatística (Estimador)                                                                                     | Medida numérica obtida a partir da Amostra (ex: média amostral).                                            |

⸻

### 3\. Dados e Variáveis Estatísticas

### Tipos de Dados

- **Dados Brutos:** Dados na forma como foram coletados, sem organização.
- **Rol:** Organização dos dados brutos em ordem crescente ou decrescente. Facilita a identificação de valores máximos, mínimos e a amplitude.

### Classificação das Variáveis (Altíssima Incidência em Provas)

A variável é a característica de interesse que é medida ou contada.

1. **Variáveis Qualitativas (Categóricas):** Expressam qualidades ou atributos. - **Nominal:** Não existe ordenação ou hierarquia. *Ex: Sexo, Cor dos olhos, Estado Civil.*
    - **Ordinal:** Existe uma ordem natural. *Ex: Grau de instrução (fundamental, médio, superior), Patente militar.*

2. **Variáveis Quantitativas (Numéricas):** Expressam quantidades. - **Discreta:** Resultam de **contagem**. Assumem valores inteiros (finitos ou enumeráveis). *Ex: Número de filhos, número de acidentes.*
    - **Contínua:** Resultam de **mensuração**. Assumem valores reais (intervalos), podendo ter casas decimais. *Ex: Peso, Altura, Salário, Tempo.* ⸻

### 4\. Séries Estatísticas

É o conjunto de dados organizado segundo uma característica comum. Os elementos principais são: **Tempo (Época), Espaço (Local) e Espécie (Fato).**

- **Série Temporal (Cronológica):** O tempo varia, o local e o fato são constantes. *Ex: Evolução do dólar em 2023.*
- **Série Geográfica (Territorial):** O local varia, o tempo e o fato são constantes. *Ex: População por Estado em 2010.*
- **Série Específica (Categórica):** O fato (categoria) varia. *Ex: População dividida por sexo.*
- **Séries Mistas:** Tabelas de dupla entrada que combinam fatores (ex: Geográfica-Temporal). ⸻

### 5\. Distribuição de Frequências

É a organização dos dados em tabelas, agrupando valores e contando sua ocorrência. Pode ser **Pontual** (para dados discretos com poucos valores diferentes) ou **Intervalar** (Agrupada em Classes).

### Elementos Importantes (Fórmulas e Definições)

- **Classes (k):** Intervalos nos quais os dados são agrupados. - Número de classes (Sturges): k = 1 + 3,3 \cdot \log n
    - Regra da raiz (para n \le 50): k = \sqrt{n}

- **Limites de Classe:** Limite Inferior (l\_{inf}) e Superior (l\_{sup}).
- **Amplitude do Intervalo (h):** Tamanho da classe. h = l\_{sup} - l\_{inf}.
- **Amplitude Total (AT):** Diferença entre o maior e o menor valor de todo o conjunto de dados.
- **Ponto Médio (PM):** O representante da classe. PM = \frac{l\_{inf} + l\_{sup}}{2}.

### Tipos de Frequência

1. **Frequência Absoluta Simples (f\_i):** Contagem de vezes que o valor/classe aparece. A soma é igual ao número total de dados (n).
2. **Frequência Relativa Simples (F\_i ou f\_r):** Proporção do valor em relação ao total.
3. F\_i = \frac{f\_i}{n}
4. *Pode ser expressa em decimal ou porcentagem. A soma é sempre 1 (ou 100%).*
5. **Frequência Acumulada (f\_{ac} e F\_{ac}):** Soma da frequência da classe atual com as anteriores. Pode ser absoluta ou relativa. Útil para perguntas do tipo "quantos ganham *até* X reais".
6. **Densidade de Frequência (d):** Usada em histogramas com classes de tamanhos diferentes para manter a proporcionalidade da área.
7. d = \frac{\text{Frequência (absoluta ou relativa)}}{\text{Amplitude da classe}} ⸻

### 6\. Representação Gráfica

A escolha do gráfico depende do tipo de variável e do objetivo da análise.

### Gráficos para Distribuição de Frequências

- **Histograma:** Gráfico de retângulos **justapostos** (colados). Usado para **variáveis quantitativas contínuas** (agrupadas em classes). A área do retângulo é proporcional à frequência.
- **Polígono de Frequências:** Gráfico de linha que une os **pontos médios** dos topos dos retângulos do histograma.
- **Ogiva:** Gráfico de linha que representa as **frequências acumuladas**.
- **Gráfico de Hastes (Bastões):** Linhas verticais finas. Usado para variáveis discretas (não agrupadas em classes).

### Outros Gráficos

- **Gráfico de Colunas/Barras:** Retângulos separados. Usado para comparar categorias (**variáveis qualitativas** ou quantitativas discretas). - *Colunas:* Verticais.
    - *Barras:* Horizontais.

- **Gráfico de Setores (Pizza):** Representa partes de um todo. Ótimo para **variáveis qualitativas nominais**. O ângulo é proporcional à frequência relativa (360^\circ \times F\_i).
- **Gráfico de Linhas:** Ideal para **Séries Temporais** (mostrar evolução ao longo do tempo).
- **Gráfico de Dispersão:** Plano cartesiano (XY) para verificar a relação entre duas variáveis quantitativas.
- **Ramos e Folhas (Stem-and-Leaf):** Híbrido entre tabela e gráfico. Mantém os valores numéricos originais ao mesmo tempo que mostra a forma da distribuição. O "ramo" é o dígito principal (ex: dezenas) e a "folha" o secundário (ex: unidades). ⸻

### 🎯 Pontos de Atenção (O que mais cai)

1. **Diferenciar Variáveis:** Saber distinguir se é qualitativa (nominal/ordinal) ou quantitativa (discreta/contínua) é questão garantida.
2. **Interpretar Histogramas:** Lembrar que no histograma as barras são coladas e a base representa o intervalo de classe. Diferenciar do gráfico de colunas (barras separadas, categórico).
3. **Cálculo de Frequências:** Saber converter frequência absoluta em relativa (dividir pelo total) e calcular a acumulada (somar linha a linha).
4. **População vs. Amostra:** Entender que parâmetro refere-se à população e estatística à amostra.

## Resumo: Médias e Medidas de Posição

Este resumo abrange os conceitos fundamentais de Estatística Descritiva focados em **Medidas de Posição** e, especificamente, no cálculo e propriedades das **Médias**. O conteúdo é estruturado para destacar os pontos teóricos mais cobrados em provas de concursos.  
⸻

### 1\. Introdução e Medidas de Posição

A **média** é um valor que resume as características de um grupo, atuando como um representante do conjunto de dados. Ela faz parte de um grupo maior chamado **Medidas de Posição**.

As medidas de posição indicam a tendência de concentração dos dados e dividem-se em dois grupos principais:

- **Medidas de Tendência Central:** Indicam o ponto central ou valor típico. - **Média Aritmética:** Valor obtido pela divisão da soma dos elementos pela quantidade de elementos.
    - **Mediana:** Valor central de uma série ordenada (crescente ou decrescente). É também uma medida separatriz (divide a série em duas partes iguais).
    - **Moda:** Valor que aparece com maior frequência.

- **Medidas Separatrizes:** Dividem a série ordenada em partes com igual quantidade de elementos. - **Mediana:** 2 partes.
    - **Quartis:** 4 partes.
    - **Decis:** 10 partes.
    - **Percentis:** 100 partes. ⸻

### 2\. Notação de Somatório (\Sigma)

Fundamental para entender as fórmulas de média. O símbolo Sigma (\Sigma) representa a soma de uma sequência de termos.  
**Definição Geral:**  
\sum\_{i=1}^{n} x\_i = x\_1 + x\_2 + x\_3 + \dots + x\_n

**Diferenciações Importantes (Pegadinhas de Prova):**

- **Soma dos Produtos \neq Produto das Somas:**
- \sum (x\_i \cdot y\_i) \neq (\sum x\_i) \cdot (\sum y\_i)
- **Quadrado da Soma \neq Soma dos Quadrados:**
- (\sum x\_i)^2 \neq \sum (x\_i^2)

**Propriedades do Somatório:**

1. **Somatório de uma Constante (k):** É o produto do número de termos pela constante.
2. \sum\_{i=1}^{n} k = n \cdot k
3. **Propriedade Distributiva (Constante \times Variável):** A constante sai do somatório.
4. \sum (k \cdot x\_i) = k \cdot \sum x\_i
5. **Somatório de Soma/Subtração:** Pode-se separar em dois somatórios.
6. \sum (x\_i \pm y\_i) = \sum x\_i \pm \sum y\_i ⸻

### 3\. Média Aritmética Simples

É a medida de posição mais utilizada. Ocorre quando todos os elementos têm a mesma importância (peso).  
**Fórmula:**  
\bar{x} = \frac{x\_1 + x\_2 + \dots + x\_n}{n} = \frac{\sum x\_i}{n}

**Conceito Chave:** A média aritmética **preserva a soma**. Se substituirmos todos os valores da lista pela média, a soma total permanece a mesma (Soma = n \cdot \bar{x}).

### Propriedades da Média (Alta Incidência em Provas)

1. **Existência e Unicidade:** Para qualquer conjunto com n \ge 1, a média existe e é única.
2. **Intervalo de Validade:** A média sempre estará entre o valor mínimo e o valor máximo do conjunto (Mínimo \le \bar{x} \le Máximo).
3. **Linearidade (Soma/Subtração):** Se somarmos (ou subtrairmos) uma constante c a **todos** os valores da variável, a média aumentará (ou diminuirá) no valor de c. - Nova Média = Média Antiga \pm c

4. **Linearidade (Multiplicação/Divisão):** Se multiplicarmos (ou dividirmos) **todos** os valores por uma constante c, a média será multiplicada (ou dividida) por c. - Nova Média = Média Antiga \times c

5. **Soma dos Desvios:** A soma algébrica dos desvios (diferenças) de cada elemento em relação à média é **sempre NULA (zero)**.
6. \sum (x\_i - \bar{x}) = 0
7. **Soma dos Quadrados dos Desvios:** A soma dos quadrados dos desvios é **mínima** quando calculada em relação à média aritmética. Se calculada em relação a qualquer outro valor, o resultado será maior. ⸻

### 4\. Média Ponderada

Utilizada quando os elementos do conjunto possuem relevâncias (**pesos**) diferentes ou quando dados são apresentados em tabelas de frequência (onde a frequência atua como peso).  
**Cálculo:**  
Multiplica-se cada valor pelo seu peso correspondente, somam-se os resultados e divide-se pela **soma dos pesos**.  
  
**Fórmula:**  
\bar{x}\_p = \frac{\sum (x\_i \cdot p\_i)}{\sum p\_i} = \frac{x\_1 \cdot p\_1 + x\_2 \cdot p\_2 + \dots}{p\_1 + p\_2 + \dots}

**Resumo do Processo:**

1. Multiplicar valores (x) pelos pesos (p).
2. Somar os produtos obtidos.
3. Dividir o resultado pela soma total dos pesos. ⸻

### Destaques "Despenca na Prova"

- **Alteração da Média:** Entenda como a entrada ou saída de um membro altera a média do grupo. Frequentemente usa-se a fórmula da soma (Soma = Média \times n) para resolver essas questões (calcula-se a soma antiga, ajusta-se o valor, e divide-se pelo novo n).
- **Média de Misturas:** Ao juntar dois grupos com médias diferentes (ex: média de homens e média de mulheres), a média global é uma **média ponderada** das médias parciais, usando as quantidades de pessoas como pesos.
- **Propriedade dos Desvios:** Lembrar que \sum (x\_i - \bar{x}) = 0 pode salvar muito tempo de cálculo em questões teóricas.

## Resumo Teórico: Mediana e Medidas Separatrizes

Este resumo abrange os conceitos fundamentais de estatística descritiva focados em medidas de posição, especificamente as medidas separatrizes e, com maior profundidade, a Mediana.  
⸻

### 1\. Medidas Separatrizes

As separatrizes são medidas que dividem uma série **ordenada** em partes contendo a mesma quantidade de elementos. As principais são:

- **Mediana (M\_d):** Divide a série em **duas** partes iguais (50% dos dados para cada lado).
- **Quartis:** Dividem em **quatro** partes iguais (25% cada).
- **Quintis:** Dividem em **cinco** partes iguais (20% cada).
- **Decis:** Dividem em **dez** partes iguais (10% cada).
- **Percentis:** Dividem em **cem** partes iguais (1% cada).

> **Atenção:** A Mediana é, simultaneamente, uma medida de **Posição**, de **Tendência Central** e uma **Separatriz**.

⸻

### 2\. Mediana para Dados Não Agrupados (Dados Brutos)

O cálculo da mediana depende fundamentalmente da ordenação dos dados.

**Passo Fundamental:** Organizar os dados em um **ROL** (ordem crescente ou decrescente).

### A. Série com número ÍMPAR de elementos

A mediana coincide exatamente com o **elemento central** da série.

- **Posição da Mediana:** \frac{n+1}{2}
- **Valor:** M\_d = x\_{\frac{n+1}{2}}

### B. Série com número PAR de elementos

Não há um único elemento central. A mediana é a **média aritmética** dos dois termos centrais.

- **Posições Centrais:** \frac{n}{2} e \frac{n}{2} + 1
- **Cálculo:** M\_d = \frac{x\_{\frac{n}{2}} + x\_{\frac{n}{2}+1}}{2}

> **Diferença Importante:** A mediana é uma medida **robusta**, ou seja, ela **não é influenciada por valores extremos** (discrepantes/outliers), ao contrário da média aritmética, que é altamente sensível a eles.

⸻

### 3\. Mediana para Dados Agrupados sem Intervalos de Classe

Quando os dados estão em uma tabela de frequência simples (pontual):

1. Calcula-se a **Frequência Acumulada (f\_{ac})**.
2. Identifica-se a posição central (\frac{n+1}{2} para ímpar ou os termos \frac{n}{2} e \frac{n}{2}+1 para par).
3. Busca-se na coluna da f\_{ac} o primeiro valor que seja **igual ou superior** à posição desejada. O valor da variável correspondente a essa linha será a mediana. ⸻

### 4\. Mediana para Dados Agrupados EM Classes (Item Mais Cobrado)

Quando os dados estão agrupados em faixas de valores (ex: 10 \vdash 20), utilizamos o **Método da Interpolação Linear**. Este método assume que os dados estão distribuídos uniformemente dentro da classe.

### Passo a Passo:

1. **Encontrar a Classe Mediana:** Calcular \frac{\sum f\_i}{2} (metade da frequência total). A classe mediana é a primeira cuja frequência acumulada (f\_{ac}) supera esse valor.
2. **Aplicar a Fórmula da Mediana:**

M\_d = l\_{inf} + \left[ \frac{\frac{\sum f\_i}{2} - f\_{ac,ant}}{f\_i} \right] \times h

### Onde:

- **l\_{inf}**: Limite **inferior** da classe mediana.
- **\sum f\_i**: Somatório das frequências (Total de elementos n).
- **f\_{ac,ant}**: Frequência acumulada da classe **anterior** à classe mediana.
- **f\_i**: Frequência simples (absoluta) da **própria** classe mediana.
- **h**: Amplitude do intervalo da classe mediana (Limite superior - Limite inferior).

> **Dica de Memorização:** A fórmula representa o quanto precisamos "andar" dentro da classe mediana para atingir a metade da distribuição.

⸻

### 5\. Propriedades da Mediana

As propriedades são frequentemente cobradas em questões teóricas:

1. **Soma/Subtração de Constante:**- Somando-se (ou subtraindo) uma constante c a todos os valores da variável, a mediana fica **aumentada (ou diminuída)** dessa constante.
    - Nova\ Mediana = Mediana\ Original \pm c

2. **Multiplicação/Divisão por Constante:**- Multiplicando-se (ou dividindo) todos os valores por uma constante c, a mediana fica **multiplicada (ou dividida)** por essa constante.
    - Nova\ Mediana = Mediana\ Original \times c

3. **Propriedade dos Desvios Absolutos (Mínima):**- A soma dos desvios absolutos (módulo das diferenças) de uma sequência em relação a um número a é **mínima** quando a é a **Mediana**.
    - \sum \|x\_i - M\_d\| é o valor mínimo possível para essa soma.
    - *Nota:* A média aritmética minimiza a soma dos quadrados dos desvios, enquanto a mediana minimiza a soma dos desvios absolutos.

## Resumo Teórico: Moda Estatística

A Moda (M\_o) é uma medida de **posição** e de **tendência central** que descreve o valor mais frequente de um conjunto de observações. Diferente da média e da mediana, a moda pode ser aplicada inclusive a variáveis qualitativas nominais (não numéricas).

### 1\. Classificação quanto ao número de Modas

Um conjunto de dados pode ter uma, várias ou nenhuma moda:

- **Amodal:** Não possui moda (todos os elementos têm a mesma frequência). Ex: {1, 2, 3, 4}.
- **Unimodal:** Possui apenas uma moda (um valor se destaca). Ex: {1, \mathbf{2}, \mathbf{2}, 3}.
- **Bimodal:** Possui duas modas com a mesma frequência máxima.
- **Multimodal (ou Plurimodal):** Possui três ou mais modas. ⸻

### 2\. Cálculo da Moda

O método de cálculo varia conforme a apresentação dos dados:

### A) Dados Não-Agrupados (Rol)

Basta identificar visualmente o elemento (ou elementos) que aparece com maior frequência na sequência.

### B) Dados Agrupados sem Intervalos de Classe

Em uma tabela de frequência pontual, a moda corresponde à variável (X\_i) que possui a **maior frequência absoluta** (f\_i).

### C) Dados Agrupados em Classes (Intervalos)

Quando os dados estão em faixas (ex: 10 \vdash 20), a moda estará dentro da **Classe Modal** (a classe com maior frequência). Existem diferentes métodos para estimar esse valor:  
**1\. Moda Bruta**  
É a estimativa mais simples. Assume-se que a moda é o **ponto médio** da classe modal.  
M\_o = \frac{l\_{inf} + l\_{sup}}{2}  
*Onde l\_{inf} e l\_{sup} são os limites inferior e superior da classe modal.*  
  
**2\. Moda de Pearson (Relação Empírica)**  
Utilizada quando a distribuição é moderadamente assimétrica e conhecemos a Média (\bar{x}) e a Mediana (M\_d).  
M\_o \approx 3 \cdot M\_d - 2 \cdot \bar{x}  
  
**3\. Moda de Czuber (O mais cobrado/preciso)**  
Considera que a moda está mais próxima da classe adjacente que tiver maior frequência. Utiliza as diferenças entre a frequência da classe modal e as vizinhas.

M\_o = l\_{inf} + h \cdot \left[ \frac{\Delta\_1}{\Delta\_1 + \Delta\_2} \right]

- l\_{inf}: Limite inferior da classe modal.
- h: Amplitude da classe.
- \Delta\_1 = f\_{Mo} - f\_{ant} (Diferença entre a freq. da classe modal e a anterior).
- \Delta\_2 = f\_{Mo} - f\_{post} (Diferença entre a freq. da classe modal e a posterior).

> **Atenção:** Se a classe modal for a primeira ou a última, considere a frequência da classe "inexistente" (anterior ou posterior) como **0**.

**4\. Moda de King**  
Considera apenas as frequências das classes adjacentes (anterior e posterior) para posicionar a moda dentro do intervalo.  
  
M\_o = l\_{inf} + h \cdot \left[ \frac{f\_{post}}{f\_{ant} + f\_{post}} \right]  
⸻

### 3\. Classes com Amplitudes Diferentes

Os métodos de Czuber e King pressupõem classes de mesma amplitude. Se as classes tiverem tamanhos diferentes, **não** se deve olhar apenas para a frequência absoluta.

1. Calcula-se a **Densidade de Frequência** (d) para cada classe:
2. d = \frac{\text{Frequência } (f)}{\text{Amplitude } (h)}
3. A **Classe Modal** será a que tiver a **maior densidade**.
4. Nos cálculos de Czuber/King, substituem-se as frequências absolutas (f) pelas densidades calculadas (d). ⸻

### 4\. Propriedades da Moda

A moda obedece às transformações lineares (semelhante à média e mediana):

1. **Soma/Subtração:** Ao somar uma constante k a todos os dados, a nova moda será M\_o + k.
2. **Multiplicação/Divisão:** Ao multiplicar todos os dados por uma constante k, a nova moda será M\_o \times k.

## Resumo de Estatística: Moda

A **Moda (M\_o)** é uma medida de posição e tendência central. Diferente da média e da mediana, ela foca na frequência de ocorrência. Conceitualmente, é o **valor que ocorre com maior frequência** em um conjunto de dados.

### 1\. Conceitos Fundamentais e Classificação

A moda é utilizada para descrever o valor mais "popular" ou típico. É a única medida de tendência central que pode ser utilizada para **variáveis qualitativas nominais** (ex: a cor de carro mais vendida).

Quanto à quantidade de modas, um conjunto pode ser classificado como:

- **Amodal:** Quando não há moda (todos os elementos têm a mesma frequência).
- **Unimodal:** Possui apenas uma moda (um valor se destaca).
- **Bimodal:** Possui duas modas (dois valores têm a mesma frequência máxima).
- **Multimodal (ou Plurimodal):** Possui três ou mais modas. ⸻

### 2\. Cálculo da Moda

O método de cálculo varia conforme a organização dos dados:

### A. Dados Não-Agrupados (Rol de dados)

Basta observar a lista de valores e identificar aquele(s) que aparece(m) mais vezes.

- *Exemplo:* Em {2, 2, 5, 7}, a moda é 2.

### B. Dados Agrupados sem Intervalos de Classe (Discretos)

A moda é o valor da variável (x\_i) associado à **maior frequência absoluta (f\_i)**.

- Graficamente, corresponde à barra mais alta do gráfico de colunas.

### C. Dados Agrupados em Intervalos de Classe (Contínuos)

Este é o tópico **mais cobrado** em provas mais complexas. Primeiro, identifica-se a **Classe Modal** (a classe com a maior frequência). O valor exato da moda estará dentro deste intervalo e pode ser estimado por diferentes métodos:  
**1\. Moda Bruta**  
É o método mais simples (e menos preciso). Toma-se apenas o ponto médio da classe modal.  
M\_o = \frac{l\_{inf} + l\_{sup}}{2}

- *Onde:* l\_{inf} e l\_{sup} são os limites inferior e superior da classe modal.

**2\. Moda de Pearson (Relação Empírica)**  
Utilizada quando se conhece a Média (\bar{x}) e a Mediana (M\_d) de uma distribuição moderadamente assimétrica.  
M\_o \approx 3 \cdot M\_d - 2 \cdot \bar{x}

- *Fique Atento:* Esta relação é muito útil em questões que fornecem média e mediana mas não fornecem a tabela de dados completa.

**3\. Moda de Czuber (O MAIS IMPORTANTE)**  
É o método mais preciso e o mais cobrado em concursos de alto nível. Considera a influência das classes adjacentes (anterior e posterior) e da própria classe modal. Baseia-se na premissa de que a moda está mais próxima da classe vizinha que tiver maior frequência.  
  
**Fórmula:**  
M\_o = l\_{inf} + \left[ \frac{\Delta\_1}{\Delta\_1 + \Delta\_2} \right] \cdot h

- **l\_{inf}:** Limite inferior da classe modal.
- **h:** Amplitude da classe modal.
- **\Delta\_1 = f\_{Mo} - f\_{ant}:** Diferença entre a frequência da classe modal e a anterior.
- **\Delta\_2 = f\_{Mo} - f\_{post}:** Diferença entre a frequência da classe modal e a posterior. - *Nota:* Se a classe modal for a primeira, f\_{ant} = 0. Se for a última, f\_{post} = 0.

**4\. Moda de King**  
Considera que a moda divide o intervalo da classe modal em partes inversamente proporcionais às frequências das classes adjacentes. Não usa a frequência da própria classe modal no cálculo da proporção, apenas as vizinhas.  
  
**Fórmula:**  
M\_o = l\_{inf} + \left[ \frac{f\_{post}}{f\_{ant} + f\_{post}} \right] \cdot h  
⸻

### 3\. Ponto de Atenção: Amplitudes de Classe Diferentes

Se a tabela de frequências apresentar classes com **tamanhos (amplitudes) diferentes**, você **NÃO** pode olhar apenas para a frequência absoluta (f\_i) para achar a classe modal.

1. Você deve calcular a **Densidade de Frequência (d\_i)**:
2. d\_i = \frac{\text{Frequência da Classe}}{\text{Amplitude da Classe}} = \frac{f\_i}{h\_i}
3. A **Classe Modal** será aquela com a **maior densidade**.
4. Para aplicar as fórmulas de Czuber ou King, substitua as frequências (f) pelas densidades (d). ⸻

### 4\. Propriedades da Moda

A moda segue as mesmas propriedades lineares da média e da mediana:

1. **Soma/Subtração:** Se somarmos uma constante k a todos os valores da variável, a nova moda será a moda original somada de k. (M\_{new} = M\_{old} + k).
2. **Produto/Divisão:** Se multiplicarmos todos os valores por uma constante k, a nova moda será a moda original multiplicada por k. (M\_{new} = M\_{old} \times k). ⸻ **Resumo Visual das Fórmulas para Intervalos**

| Método                                                                                         | Característica                                                                                 | Fórmula Simplificada                                                                           |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Bruta                                                                                          | Ponto Médio                                                                                    | \\frac{l\_{inf} + l\_{sup}}{2}                                                                 |
| Pearson                                                                                        | Relação Média/Mediana                                                                          | 3M\_d - 2\\bar{x}                                                                              |
| Czuber                                                                                         | Usa \\Delta (diferenças)                                                                       | l\_{inf} + \\frac{(f\_{mo} - f\_{ant})}{(f\_{mo} - f\_{ant}) + (f\_{mo} - f\_{post})} \\cdot h |
| King                                                                                           | Usa vizinhos (inverso)                                                                         | l\_{inf} + \\frac{f\_{post}}{f\_{ant} + f\_{post}} \\cdot h                                    |

## Resumo: Medidas de Dispersão (Variabilidade)

As medidas de dispersão complementam as medidas de tendência central (média, mediana e moda). Enquanto as medidas centrais indicam onde os dados se concentram, as **medidas de dispersão indicam o grau de variação** ou heterogeneidade dos dados.

### Classificação das Medidas

- **Medidas de dispersão absoluta:** Amplitude total, amplitude interquartílica, desvio médio, variância e desvio-padrão.
- **Medidas de dispersão relativa:** Coeficiente de variação (de Pearson) e variância relativa. ⸻

### 1\. Amplitude Total (A\_T)

É a medida mais simples e instável, pois considera apenas os valores extremos, ignorando os valores intermediários.

- **Fórmula (Dados não agrupados):**
- A\_T = x\_{máx} - x\_{min}
- **Dados Agrupados em Classes:**- Método 1: Limite superior da última classe menos Limite inferior da primeira classe (L\_{sup} - l\_{inf}).
    - Método 2: Ponto médio da última classe menos Ponto médio da primeira classe.

**Propriedades:**

1. **Soma/Subtração:** Somar ou subtrair uma constante a todos os dados **não altera** a amplitude.
2. **Multiplicação/Divisão:** Multiplicar ou dividir os dados por uma constante **multiplica ou divide** a amplitude pela mesma constante. ⸻

### 2\. Amplitude Interquartílica (A\_{IQ})

Baseia-se nos quartis, que dividem a distribuição em quatro partes iguais (25% cada). É mais estável que a amplitude total pois descarta os 25% menores e os 25% maiores valores.

- **Quartis:**- Q\_1: Separa os primeiros 25%.
    - Q\_2: Mediana (50%).
    - Q\_3: Separa os primeiros 75%.

- **Fórmula:**
- A\_{IQ} = Q\_3 - Q\_1
- **Amplitude Semi-interquartílica (Desvio Quartílico):**
- D\_Q = \frac{Q\_3 - Q\_1}{2}

**Propriedades:** Segue as mesmas regras da Amplitude Total (invariante à soma, sensível à multiplicação).  
⸻

### 3\. Desvios

O desvio é a distância entre uma observação e uma medida descritiva (geralmente média ou mediana).  
d\_i = x\_i - \text{medida}

**Propriedades Fundamentais (Muito Cobradas):**

1. A soma algébrica dos desvios em relação à **Média Aritmética** é sempre **ZERO**.
2. A soma dos **quadrados** dos desvios é **MÍNIMA** quando calculada em relação à **Média Aritmética**.
3. A soma dos **módulos (valores absolutos)** dos desvios é **MÍNIMA** quando calculada em relação à **Mediana**. ⸻

### 4\. Desvio Absoluto Médio (D\_m)

Para evitar que a soma dos desvios dê zero, utiliza-se o módulo. Representa a média das distâncias de cada dado até a média aritmética.

- **Fórmula:**
- D\_m = \frac{\sum \|x\_i - \bar{x}\|}{n}
- *(Para dados agrupados, multiplica-se o módulo pela frequência f\_i)*.

**Propriedades:**

- Soma de constante: Não altera o D\_m.
- Multiplicação por constante: O D\_m é multiplicado pela constante. ⸻

### 5\. Variância (\sigma^2 ou s^2)

É a média dos quadrados dos desvios. Elevar ao quadrado elimina os sinais negativos e penaliza desvios maiores.

**Atenção à diferença entre População e Amostra:**

- **Variância Populacional (\sigma^2):** O divisor é o tamanho total da população (n).
- \sigma^2 = \frac{\sum(x\_i - \mu)^2}{n}
- **Variância Amostral (s^2):** O divisor é o tamanho da amostra menos um (n-1). Isso é feito para corrigir o viés do estimador.
- s^2 = \frac{\sum(x\_i - \bar{x})^2}{n - 1}

**Fórmula Prática (Macetosa para cálculos):**  
A variância é igual à "Média dos Quadrados menos o Quadrado da Média".  
\sigma^2 = \overline{x^2} - (\bar{x})^2

**Propriedades Importantes:**

1. A variância é sempre \ge 0. Se todos os dados são iguais, a variância é 0.
2. **Soma:** Somar uma constante aos dados **não altera** a variância.
3. **Multiplicação:** Multiplicar os dados por uma constante k faz a variância ficar multiplicada por **k^2** (o quadrado da constante).
4. **Unidade:** A unidade da variância é a unidade dos dados ao quadrado (ex: kg^2). ⸻

### 6\. Desvio-Padrão (\sigma ou s)

É a medida mais utilizada, pois retorna a variabilidade para a mesma unidade de medida dos dados originais. É a raiz quadrada da variância.

- **Fórmula:**
- \text{Desvio Padrão} = \sqrt{\text{Variância}}

**Propriedades:**

1. Sempre \ge 0.
2. **Soma:** Somar uma constante aos dados **não altera** o desvio-padrão.
3. **Multiplicação:** Multiplicar os dados por uma constante k faz o desvio-padrão ficar multiplicado por **k**. ⸻

### Tabela Resumo de Propriedades (Foco em Provas)

| Operação nos Dados (x\_i)                | Média / Mediana                          | Amplitude / Desvio Médio / Desvio Padrão | Variância                                |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Somar constante (\+k)                    | Soma k                                   | Não altera                               | Não altera                               |
| Multiplicar por constante (\\times k)    | Multiplica por k                         | Multiplica por k                         | Multiplica por k^2                       |

