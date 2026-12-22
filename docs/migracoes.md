# Migrações de dados

Registre aqui toda mudança na estrutura do banco: o que mudou, por quê e como os dados antigos foram convertidos. Sempre faça um backup em `backups/` antes.

## Não lançado: agendador FSRS
- Itens ganharam `stability` e `difficulty` (FSRS); `settings/profile` ganhou `retention`.
- **Conversão sob demanda, sem reescrever o banco:** item sem `stability` é lido como `S = max(interval, 1)` e `D = 5,28 − (ease − 2,5) × 3,92` (limitado a 1–10). Na primeira revisão depois da atualização, o agendador grava `stability` e `difficulty` e o item passa a usar o FSRS. Até lá, `interval`, `ease` e `due` continuam como estavam, então as datas de revisão marcadas não mudam.
- Nada é apagado; `ease` fica no documento só como origem da conversão. Por isso não há backup específico desta mudança (nenhum dado existente é alterado de uma vez).
- Itens que voltam a aprender (recomeçar, "voltar a aprender") recebem `stability: null` e `difficulty: null`; ao entrar de novo em revisão, começam em `S = 3,17`, `D = 5,28`.

## Não lançado: notas em páginas
- Notas ganharam `title`, `parent`, `order` e `fav`. Notas antigas não têm `parent` e aparecem como páginas no primeiro nível (antes iam para a Caixa de entrada, que saiu; `parent: "ninbox"` também conta como primeiro nível); nada é convertido. O texto continua em markdown, então a aba Lista segue lendo as mesmas notas.

## 1.2.0: assistente e preferências
- Conceitos ganharam `guided` (roteiro da sessão guiada) e `session` (progresso). Conceitos antigos são convertidos sob demanda: ao abrir, a IA gera `guided` a partir de `exp`; nada é apagado nem alterado.
- Nova coleção `projects`.
- Nova coleção `folders`; assuntos ganharam `folder` e `order`. Assuntos sem pasta continuam funcionando. Nada a converter.
- `settings/profile` ganhou `lang` (idioma). Nada a converter.
- Assuntos ganharam `icon` (opcional; sem ele, o ponto colorido de sempre). Nada a converter.
- Itens ganharam `relearn`; exercícios ganharam `mode: relearn`, `relearnOf` e `attempt` (fixar no mesmo dia). Nada a converter.
- Projetos ganharam `scope: global`, `subjects`, `targets`, `base`, `priorities`, `limits` (projetos integradores). Nova coleção `settings` com o doc `profile`. Nada a converter.
- Itens ganharam `origin: ia` e `added` (Expandir com IA). Nada a converter.
- Nova coleção `labs`. Exercícios ganharam `source: lab` e `labId`.
- Novos campos opcionais: `subjects.prefs`, `exercises.instructions`, `exercises.hints`, `exercises.qa`, `exercises.answer`, `exercises.draftAnswer`, `exercises.formato`, `exercises.linguagem`, `exercises.chat`, `exercises.rewrites`, `exercises.revealed`, `exercises.aiEdits`. Nada a converter.

## 1.1.0: livros
- Nova coleção `chunks`. Campos opcionais novos em `subjects` (`focus`, `source` com `sections`/`imported`/`fp`, `toc`, `import`), `items` (`sources`) e `exercises` (`material`, `fonte`).
- Livros de referência: `items.refs`, `items.origin`, `items.why`, `toc[].role` e `chunks.role`.
- Nova coleção `resources` (materiais recomendados).
- Só adiciona campos: dados existentes continuam válidos sem conversão.

## 1.0.0 (2026-12-04): cronômetro de tempo ativo
- Novo campo `exercises.elapsed` (segundos de tempo ativo) e `exercises.draft`.
- `startedAt` deixou de ser usado. Exercícios antigos sem `elapsed` começam do zero.

## 0.2.0 (2026-12-04): de tópicos de SQL para assuntos genéricos
- Coleção `topics` substituída por `subjects` + `items`.
- Os 9 tópicos viraram `items/sql--<id>` com `status: revisao`, mantendo as datas de revisão.
- Criado o assunto `sql`, com roadmap de 31 itens.
- Exercício aberto convertido: `topics` → `items`, `solucao_referencia` → `resposta_referencia`, com `mode: review`.
