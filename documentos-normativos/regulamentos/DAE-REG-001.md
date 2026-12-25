# DAE-REG-001 — Regulamento de governança documental
- Versão: 0.1.0
- Status: MINUTA — não aprovada
- Data: 2026-12-25

## Papéis
O responsável pelo Projeto decide aprovação, vigência, substituição e revogação. A IA pode preparar e verificar minutas, sem assumir autoridade normativa.

## Estados
`MINUTA`, `EM_REVISAO`, `APROVADO`, `VIGENTE`, `SUBSTITUIDO`, `REVOGADO`. Apenas ato expresso autoriza transição para APROVADO; vigência requer data ou condição definida no ato.

## Identificação
Cada instrumento tem identificador imutável, versão, classe, título, data, responsável, origem, referências, status e histórico. Alterações substanciais exigem nova versão e revisão.

## Controle
O registro JSON indexa os instrumentos. O arquivo JSONL é trilha de eventos append-only por convenção; alterações em Git devem preservar commits e não reescrever histórico. A aprovação deve citar o identificador, versão e hash/commit pertinente.

## Conflitos
Não inferir aprovação por merge, commit ou ausência de objeções. Divergências e lacunas devem ser submetidas ao responsável.
