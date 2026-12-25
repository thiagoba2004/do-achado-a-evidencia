## Tese central

As verdades científicas e tecnológicas não se sustentam por autoridade, coerência interna isolada ou retórica persuasiva, mas pela **mediação disciplinada entre achados e evidências**. Contudo, "real e concreto" não significa ingênuo nem transparente: o achado é o evento ou registro empírico bruto que irrompe numa investigação, enquanto a evidência é o **achado qualificado, contextualizado e submetido a critérios de prova** dentro de um quadro teórico, metodológico e instrumental.

Na tecnologia, esse alicerce ganha um teste adicional de dureza: o **critério de funcionamento sob restrições**. Uma hipótese pode sobreviver por algum tempo a debates abstratos, mas um artefato, protocolo ou modelo preditivo falha de modo imediato e mensurável quando confrontado com materiais, cargas, ruído, escala e tempo real.

## 1. Anatomia conceitual: dado, achado, evidência e verdade

Na prática científica e de engenharia, esses termos costumam ser tratados como sinônimos, o que obscurece onde a justificação realmente ocorre:

| Categoria                            | Estatuto epistemológico                               | Papel na construção da verdade                       | Fragilidade típica                                  |
|--------------------------------------|-------------------------------------------------------|------------------------------------------------------|-----------------------------------------------------|
| **Dado**                             | Registro primário (medição, log, amostra, espectro)   | Matéria-prima observável ou instrumentada            | Ruído, erro sistemático, ausência de contexto       |
| **Achado**                           | Padrão, anomalia ou resultado identificado na análise | Gatilho de descoberta, refutação ou ajuste           | Viés de seleção, *apophenia*, artefato de medição   |
| **Evidência**                        | Achado articulado a hipóteses, controles e modelos    | Suporte racional e verificável para crenças/decisões | Subdeterminação teórica, reprodutibilidade limitada |
| **Verdade científica / tecnológica** | Consenso provisório, robusto e corrigível             | Síntese explicativa ou capacidade de intervenção     | Dogmatismo, extrapolação indevida de domínio        |

A concretude da evidência reside na **resistência à refutação** e na **transferibilidade controlada**: ela obriga o pesquisador ou engenheiro a responder não apenas *o que* ocorreu, mas *em que condições*, *com qual margem de incerteza* e *por que alternativas rivais foram descartadas*.

## 2. Fundamentação teórica e diálogos fundamentais

### 2.1. Empirismo, falibilismo e demarcação

- **Francis Bacon** (*Novum Organum*): Rompe com a especulação silogística ao exigir observação metódica, tabulação de instâncias e controle de ídolos cognitivos. Ainda que o indutivismo ingênuo tenha sido superado, seu legado persiste na exigência de confrontar o intelecto com o mundo.

- **Karl Popper** (*A Lógica da Pesquisa Científica*): Desloca o foco da "verificação definitiva" para a **testabilidade e falseabilidade**. Evidências não tornam uma teoria absoluta; elas demarcam o que ela proíbe e acumulam corroboramento enquanto resistem a testes severos.

- **Imre Lakatos** (*A Metodologia dos Programas de Pesquisa Científica*): Mostra que evidências isoladas raramente derrubam um núcleo teórico de imediato; o que define a vitalidade científica é se o cinturão protetor e os ajustes produzem **achados novos e preditivos** (heurística progressiva) ou apenas remendos *ad hoc*.

### 2.2. Carga teórica, instrumentos e construção social do fato

- **Thomas Kuhn** (*A Estrutura das Revoluções Científicas*): Evidências nunca falam num vácuo paradigmático. Anomalias ganham estatuto de crise quando o paradigma vigente deixa de absorvê-las sem perda de coerência — explicando por que achados idênticos podem ser ignorados num período e decisivos noutro.

- **Willard Van Orman Quine** (*Dois Dogmas do Empirismo*): Formula a **tese da subdeterminação** (e holismo): a evidência empírica constrange fortemente nossas redes de crença, mas um conjunto finito de dados pode ser compatível com mais de uma reconstrução teórica, exigindo critérios adicionais (simplicidade, escopo, economia).

- **Ian Hacking** (*Representing and Intervening*): Oferece uma das defesas mais fortes do "real e concreto" na ciência e na tecnologia. Para Hacking, o realismo se consolida menos pela contemplação passiva e mais pela **intervenção causal** — quando usamos um fenômeno ou instrumento (como feixes de elétrons) para manipular outros estados da matéria.

- **Bruno Latour e Steve Woolgar** (*A Vida de Laboratório*): Evidenciam como fatos e evidências dependem de cadeias de inscrição, calibração, retórica e infraestrutura institucional — sem reduzir a verdade a mero capricho social, mas alertando contra o fetiche do "dado puro".

### 2.3. Estatística, inferência e epistemologia da evidência

- **Ronald A. Fisher, Jerzy Neyman e Egon Pearson**: Estruturam a passagem do achado ruidoso para a decisão controlada sob incerteza (significância, erro tipo I/II, poder estatístico), tornando explícito que evidência é quantitativa e probabilística.

- **Thomas Bayes / Epistemologia Bayesiana**: Trata a evidência como **atualização racional de credibilidade** (razão de verossimilhança entre hipóteses rivais), combatendo a ilusão de que um único *p-valor* ou experimento encerra o debate.

- **Nancy Cartwright** (*How the Laws of Physics Lie*): Argumenta que leis universais puras são frequentemente idealizações; o que ancora a ação tecnológica são **capacidades causais** e modelos locais validados em contextos específicos.

### 2.4. Especificidade da verdade tecnológica

Enquanto a ciência busca sobretudo explicação, modelagem e previsibilidade, a tecnologia opera sob **otimização sob restrições** (custo, segurança, latência, energia, confiabilidade, regulação):

- **Walter Vincenti** (*What Engineers Know and How They Know It*): Demonstra que o conhecimento tecnológico possui categorias próprias de evidência — parâmetros operacionais, tabelas de projeto, testes em escala, falhas de campo — que não são meros subprodutos tardios da ciência básica.

- **Henry Petroski** (*To Engineer Is Human*): Mostra que **achados de falha** são evidências epistemológicas de primeira grandeza: desastres estruturais ou de software revelam premissas ocultas e redefinem os limites do seguro.

## 3. Limites e patologias da evidência

Ancorar-se em achados e evidências não imuniza contra o erro. Na teoria e na prática, quatro distorções exigem vigilância permanente:

1.  **Viés de publicação e arquivo de gaveta**: Apenas achados positivos ou chamativos circulam, inflando a aparência de evidência favorável.

2.  **Especificação excessiva e *overfitting***: Em ciência de dados e IA, um modelo pode ajustar-se perfeitamente a evidências históricas e falhar catastroficamente fora da distribuição.

3.  **Confusão entre correlação, previsão e causalidade**: Um sinal preditivo forte pode ser um achado valioso para alerta, mas uma evidência insuficiente — ou perigosa — para intervenção causal.

4.  **Replicabilidade e validade externa**: Um achado válido em bancada controlada pode não se sustentar em populações heterogêneas, ambientes ruidosos ou escalas industriais.

## 4. Síntese: o alicerce concreto sem ingenuidade

Tratar achados e evidências como alicerce real e concreto das verdades científicas e tecnológicas exige sustentar um equilíbrio duplo:

- **Realismo crítico e intervencionista**: Reconhecer que o mundo impõe limites reais aos nossos modelos e artefatos — e que a capacidade de prever, controlar e construir valida o contato com o real.

- **Humildade metodológica**: Exigir rastreabilidade (protocolos, incertezas, réplicas, limites de escopo) para que a evidência continue sendo um instrumento de autocorreção, e não um escudo retórico.
