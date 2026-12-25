# Anexo documental — v1.0

Registro histórico extraído da v0.3, commit 263cf91091f63dcfd6f38b9ed10a0156cfc43695. As referências de linha e estados abaixo são históricos, não declarações atuais. A quarta rodada confirmou W-01, W-02 e W-07; W-04 parcial. X-01 a X-04 receberam ajustes na edição final, sujeitos à conferência de diferenças. Demais pendências mantidas conforme parecer da rodada 4.

### 10.5. Regressão lógica dos oito casos da terceira rodada

Aplicação a casos fictícios com os demais atributos mantidos como no relatório; não constitui teste com avaliadores independentes.

| Caso | Resultado v0.3 | Regra acionada |
|---|---|---|
| 1 | Insuficiente | A4 I; nenhum par admissível |
| 2 (agora 2b) | Limitada | A6 I; seleção material |
| 3a | Moderada | Unidade única |
| 3b | Robusta | Dois conjuntos independentes; requisitos positivos satisfeitos |
| 3b com R em discriminação | Moderada | Ressalva residual não material, como pressuposto do caso original; se material, limitada |
| 3a com A7 I | Limitada | Estabilidade não demonstrada |
| 3a com A5 I | Limitada | Incerteza não estimada |
| Dois laboratórios admissíveis com resultados opostos sem explicação | Limitada, direção mista | Conflito relevante não explicado |

O caso 2a adicional resulta insuficiente. Os cinco resultados anteriores são preservados sob as condições explicitadas; a ressalva de discriminação exige distinguir materialidade, não presumir que todo R seja inócuo. A classificação é determinística dadas as entradas e a decisão de materialidade, cuja concordância entre avaliadores ainda não foi demonstrada.


### 13.2. Reclassificação integral de R1–R15

Data da verificação nesta rodada: 25/12/2026. A primeira candidata descreveu todas estas fontes como efetivamente consultadas; não há trilha de consulta suficiente para confirmar todas as alegações anteriores. Esta tabela substitui aquela descrição, com base exclusivamente nas consultas observáveis nesta rodada. “Excerto indexado” significa texto retornado pelo buscador, não abertura/leitura da obra; “resumo editorial” significa acesso apenas ao resumo, não ao livro. Para fonte secundária, a consulta direta refere-se ao verbete, não à obra nele discutida. URLs de páginas vivas podem mudar; a data, seção e edição delimitam o que foi observado. Nenhuma obra inteira além dos dois documentos Git identificados em R1 foi lida nesta rodada.

| ID e referência identificável | Estatuto atual / localização efetivamente examinada | Afirmação sustentada e limites |
|---|---|---|
| R1 — [Fundador original](https://github.com/thiagoba2004/do-achado-a-evidencia/blob/6221b0ad1fecb4a43a7388f609340c73c3548f2f/fundamentos/Do_Achado_a_Evidencia.md) e [candidata anterior](https://github.com/thiagoba2004/do-achado-a-evidencia/blob/051a5d91cb6b58cc1cd30bc52b780adfd7c02d28/fundamentos/candidata/Do_Achado_a_Evidencia.md). | Consulta direta integral aos arquivos Git, fundador linhas 1–74 e candidata 1–301; blobs identificados no cabeçalho e na base de comparação. | Formulações históricas e conteúdo revisado; proveniência do original declarada no §14.2 com base no relatório da terceira rodada, não em consulta direta ao PDF. |
| R2 — Stanford Encyclopedia of Philosophy, [Underdetermination of Scientific Theory](https://plato.stanford.edu/entries/scientific-underdetermination/), revisão de 04/04/2023. | Fonte secundária, consulta direta parcial: introdução, §3.1 e sumário das distinções holista/contrastiva; discussão de Laudan a aprofundar. | §3.2 e §11: subdeterminação; não leitura de Duhem/Quine. |
| R3 — Stanford Encyclopedia of Philosophy, [Scientific Realism](https://plato.stanford.edu/entries/scientific-realism/), revisão 12/06/2017. | Fonte secundária, consulta parcial à introdução, §3.3 e excerto de §2.3 sobre realismo de entidades. | §§3.2, 11: realismo seletivo e objeção histórica de Laudan; obras originais não consultadas. |
| R4 — Nickerson, R. S. [Neyman–Pearson Inference](https://onlinelibrary.wiley.com/doi/abs/10.1002/9781118445112.stat06344), Wiley StatsRef, 2014 (original 2005). | Não consultada diretamente; resumo indexado da página editorial. Autoria informada pela Auditoria, a confirmar na página completa. | §3.3: diferenças do procedimento decisório; não fundamenta Bayes. |
| R5 — Wasserstein, R. L.; Lazar, N. A. The ASA Statement on p-Values: Context, Process, and Purpose, The American Statistician 70(2), 129–133 (2016), [DOI](https://doi.org/10.1080/00031305.2016.1154108). | Não consultada diretamente: DOI inacessível; metadados em [registro universitário](https://pure.psu.edu/en/publications/the-asas-statement-on-p-values-context-process-and-purpose/) e comunicado S9. | §§3.3, 5.1: limites do p-valor sustentados indiretamente por S9 e S8; não afirmar leitura do artigo. |
| R6 — Cartwright, N. [How the Laws of Physics Lie](https://academic.oup.com/book/27605), OUP, 1983, DOI 10.1093/0198247044.001.0001. | Livro não consultado diretamente; resumo editorial indexado (Abstract). | §3.3: leis fundamentais não descrevem literalmente a realidade; interpretação de detalhe pendente. |
| R7 — Cartwright, N. [Nature's Capacities and Their Measurement](https://academic.oup.com/book/27760), original 1989; página OUP da edição de 1994. | Livro não consultado diretamente; resumo editorial indexado (Abstract). | §3.3: capacidades e condições de medição; não confundir com tese de 1983. |
| R8 — JCGM 200:2012, VIM, 3ª ed., [DOI](https://doi.org/10.59161/JCGM200-2012). | Documento integral não consultado diretamente; excerto indexado do [verbete 2.41](https://jcgm.bipm.org/vim/en/2.41.html), notas sobre rastreabilidade. | §4.1: cadeia de calibração e incerteza; catálogo R9 confirma edição. Demais verbetes exigem conferência direta. |
| R9 — JCGM/BIPM, [JCGM Publications: Guides in Metrology](https://www.bipm.org/en/committees/jc/jcgm/publications). | Consulta direta parcial ao catálogo, seções GUM e VIM, listagem em 25/12/2026. | §4.1 e §13.4: VIM3 listado; GUMsuite:2026 e documentos de 2026 também listados. Catálogo não equivale a leitura dos guias. |
| R10 — Hernán, M. A.; Robins, J. M. Causal Inference: What If (2020), [página dos autores](https://miguelhernan.org/whatifbook). | Livro não consultado diretamente; página autoral aberta, descrição das três partes e aviso de revisões online. | §5.2: identificação bibliográfica e escopo; pressupostos causais sintetizados requerem leitura direta. |
| R11 — National Academies of Sciences, Engineering, and Medicine, [Reproducibility and Replicability in Science](https://www.nationalacademies.org/read/25303/chapter/2), 2019, DOI 10.17226/25303. | Consulta direta parcial, Executive Summary, pp. 1–2, definições. | §6: reprodutibilidade computacional, replicabilidade e generalização. |
| R12 — Munafò, M. R. et al., [A manifesto for reproducible science](https://www.nature.com/articles/s41562-016-0021), Nature Human Behaviour 1, 0021 (2017). | Artigo não consultado diretamente; abstract e excertos indexados sobre práticas e incentivos. | §§6 e 8: metaciência e ameaças à confiabilidade; não prova eficácia de cada intervenção. |
| R13 — Vincenti, W. G., [What Engineers Know and How They Know It](https://press.jhu.edu/books/title/3022/what-engineers-know-and-how-they-know-it), Johns Hopkins UP, original 1990. | Livro não consultado diretamente; apresentação editorial indexada; ver S11. | §7: especificidade do conhecimento de projeto; não atribuir taxonomia de evidências ao autor. |
| R14 — Petroski, H., [To Engineer Is Human](https://www.penguinrandomhouse.com/books/130247/to-engineer-is-human-by-henry-petroski/), original 1985; edição editorial de 1992. | Livro não consultado diretamente; apresentação editorial indexada. | §7: casos de falha e sucesso de engenharia; sem alegação de tratamento de software. |
| R15 — NIST, AI RMF 1.0 (2023), [DOI](https://doi.org/10.6028/NIST.AI.100-1), [página institucional](https://www.nist.gov/itl/ai-risk-management-framework). | Framework integral não consultado diretamente; excerto indexado de “Valid and Reliable”, §3.1; página institucional aberta, notícia de 09/12/2026. | §§7, 9 e 13.4: validação e confiabilidade em IA; status de minuta SI RMF 2.0. Não aplicar a minuta como norma final. |


### 14.4. Quadro histórico de respostas para a terceira rodada (referências à v0.2)

As referências de linha abaixo referem-se exclusivamente à v0.2 no commit 56ead2a40dd9fb32306f79298a2141f26b3dd0e8, não à presente versão. Todos os IDs permanecem abertos até avaliação independente e deliberação cabível.

| ID | Tema | Linhas de referência | Resposta / pendência |
|---|---|---|---|
| V-01 | Tese e mudanças declaradas | L18, L399 | Tratada; preservação literal e revisão explicitada. |
| V-02 | Definição única e qualificação | L53, L228 | Tratada; relação, par qualificado e reprovação. |
| V-03 | Regra para os quatro graus | L214, L260 | Tratada como proposta; validação empírica pendente. |
| V-04 | Fontes e suporte | L317, L389 | Parcial; reclassificação completa, leitura direta pendente. |
| V-05 | Realismo e objeções | L275, L291 | Tratada em nível conceitual; verificação primária pendente. |
| V-06 | Protocolos e precedência | L208, L423 | Tratada na candidata; harmonização normativa pendente de aprovação. |
| V-07 | Versão e governança | L4, L423 | Tratada como proposta; ato de aprovação não emitido. |
| V-08 | Atualizações | L389, L393 | Tratada pontualmente; atualização exaustiva não alegada. |
| V-09 | Condições de revisão | L291, L305 | Tratada como critérios propostos; testes não realizados. |
| C-04 | Referências e versão | L317, L389 | Parcial; páginas e edições de obras não consultadas não verificadas. |
| C-07 | Duhem, Quine e subdeterminação | L76, L283 | Tratada conceitualmente; fonte primária e crítica de Laudan a aprofundar. |
| C-10 | Confronto entre posições | L275, L291 | Tratada conceitualmente; não certificação filológica. |
| C-12 | Cartwright 1983 e 1989 | L91, L353 | Tratada por resumos; leitura das obras pendente. |
| P-1 | Tese sem acréscimos silenciosos | L20, L399 | Tratada. |
| P-2 | Verdade e verdade tecnológica | L55, L57 | Tratada; distinções e objeção. |
| P-3 | Examinar não é aprovar | L53, L228 | Tratada. |
| P-4 | Dois níveis, dimensões e tetos | L214, L260 | Tratada; escala não validada. |
| P-5 | Reclassificar R1–R15 | L341, L361 | Tratada; não confundir excerto com leitura. |

P-1 a P-5 identificam, para rastreabilidade local, os cinco requisitos complementares do parecer autorizado pelo titular. R1-01 a R1-13 do repositório não são declaradas resolvidas. O quadro não é relatório de auditoria nem aprovação.


### 14.5. Respostas propostas para a quarta rodada

| ID | Intervenção | Estatuto |
|---|---|---|
| W-01 | §1.1, §2 e §14.1: tese relacional e exceção histórica | Correção proposta |
| W-02 | §§10.1–10.2 e 10.5: materialidade, precedência e oito casos | Correção proposta; validação empírica pendente |
| W-04 | §10.4: casos 2a e 2b com avaliações distintas | Correção proposta |
| W-07 | Cabeçalho, §13.2, §14.2 e índice: origem Gemini | Correção proposta; PDF não consultado diretamente |

W-03, W-05, W-06, C-04, V-04 e demais pendências permanecem abertas. A harmonização das Instruções exige ato futuro. Nenhuma constatação é encerrada por este texto. Autorização do titular: elaboração e publicação da candidata, sem aprovação nem vigência.


## Conferência lógica adicional

Caso 3a sem indício concreto de erro: moderada; com indício material não resolvido: limitada. Caso 2b, previsão de casos novos no mesmo contexto: limitada por seleção/sobreajuste não resolvido. Descrição do cálculo interno é outra afirmação. Os demais casos conservam as condições e resultados do registro anterior. Não houve teste independente nem leitura adicional das obras.
