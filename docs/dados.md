# Modelo de dados e regras

Banco de documentos do artefato. Regras de acesso: leitura para nível `admin` ou acima, escrita só para o dono.

## Coleções

### `subjects/<id>`
| Campo | Tipo | Notas |
|---|---|---|
| name | string | |
| order | number? | posição do assunto na barra lateral e na página Assuntos (dentro da pasta); sem ele, ordem alfabética |
| folder | string? | id da pasta (`folders/<id>`); vazio = sem pasta |
| icon | string? | ícone geral da lista `ICONS` (ex.: `database`) ou logo de tecnologia com prefixo `si:` (ex.: `si:docker`, lista `TECH`); vazio = ponto colorido |
| goal | string | objetivo descrito pelo usuário |
| level | string | iniciante, básico, intermediário, avançado |
| created | YYYY-MM-DD | |
| analysis | objeto? | `{date, resumo, fortes[], fracos[], proximo_passo}` |
| focus | string? | "Objetivo ou anotações" opcional informado ao criar o assunto a partir de fontes |
| prefs | string? | preferências de exercício do aluno para o assunto (usadas na geração, na correção e no roadmap) |
| exatas | boolean? | assunto de exatas (problemas com resposta conferida); vazio = decide pelo nome e objetivo |
| source | objeto? | primeira fonte de origem: `{kind pdf\|epub\|site\|docx\|pptx\|html\|md\|texto…, unit p\|sec\|s, title, file, url?, pages, fp, sections:[{i,title,p0,p1}], imported:[i]}`; `fp` identifica a fonte ao adicionar mais partes dela depois |
| sources | array? | as outras fontes de origem, no mesmo formato de `source` (assunto criado ou completado com várias fontes) |
| thumbs | objeto? | capas das fontes por nome (`book`): `{"<nome>": "data:image/jpeg;base64,…"}`, JPEG de até 180 px de largura (alguns KB), gerado ao importar ou escolhido em "Trocar capa…" |
| toc | array? | partes importadas, sem o texto: `[{id, n, title, p0, p1, unit, book, src?, role?, url?}]`; `role: ref` = referência (livro ou site); `src` = tipo da fonte (`pdf`, `epub`, `site`, `docx`, `pptx`, `html`, `md`, `texto`…); `url` só nos sites; fora PDF e EPUB, `unit` é `s` (partes pelos títulos) |
| import | objeto? | `{state salvando\|resumindo\|montando\|pronto, mode new\|add\|ref, kind?, notes?, newIds[], done, total, added, error}`; `kind: site` quando todas as fontes importadas são páginas da web; `notes` = anotações do aluno para a IA naquela importação |

### `items/<subjectId>--<slug>`
| Campo | Tipo | Notas |
|---|---|---|
| subject | string | id do assunto |
| module | string | agrupamento no roadmap |
| name, description | string | |
| kind | `base` \| `combo` | combo junta outros itens (`prereqs` = componentes) |
| prereqs | string[] | ids de itens |
| order | number | ordem no roadmap |
| status | `novo` \| `aprendendo` \| `revisao` | |
| mastery | 0–100 | domínio estimado na fase de aprendizado |
| interval | dias | revisão: dias até a próxima revisão |
| stability, difficulty | number? | FSRS: estabilidade em dias (tempo até a chance de lembrar cair a 90%) e dificuldade de 1 a 10. Ausentes (ou `null`) em itens antigos e em itens que voltaram a aprender: o agendador deriva de `interval` e `ease` |
| ease | 1.3–3.2 | legado do SM-2; só é lido para converter itens antigos ao FSRS |
| lapses | number | vezes que errou na revisão |
| due | YYYY-MM-DD | próxima revisão |
| lastReview, lastGrade, lastNote | | lastNote = ponto fraco apontado pela IA |
| history | array (máx. 40) | `{date, grade, ai?, mode, secs, perceived, conf?, apoio?, exercise}`; `apoio` = `exemplo` \| `completar` quando o exercício teve exemplo resolvido; `conf` é a segurança marcada antes da correção |
| sources | string[]? | ids de `chunks` de onde o item vem (livros) |
| refs | string[]? | ids de `chunks` de livros de referência que apoiam o item (até 4) |
| relearn | objeto? | fixar no mesmo dia: `{date, attempts, state, from}`; state `pendente` \| `ok` \| `parou` \| `adiado`; `attempts` = variações já feitas; `from` = exercício em que errou |
| origin, why | string? | `origin: ref` = item sugerido por um livro de referência; `origin: ia` = item acrescentado pelo "Expandir com IA"; `why` = motivo |
| added | YYYY-MM-DD? | quando o item foi acrescentado pelo "Expandir com IA" |
| concepts | string[]? | ids de `concepts` ligados ao item (explicações salvas); `origin: entender` = item criado a partir de uma explicação |
| noExample | boolean? | o aluno pediu exercícios de aprendizado sem exemplo resolvido neste item |

### `exercises/e<timestamp ms>`
| Campo | Tipo | Notas |
|---|---|---|
| subject, mode | string | mode `learn` \| `review` \| `relearn` (variação curta para fixar no mesmo dia; tem `relearnOf` = id do item e `attempt` = número da tentativa, 2 ou 3) \| `pretest` (pré-teste sem nota antes de estudar um item novo) |
| items | string[] | |
| titulo, enunciado | string | |
| photos | string[]? | ids de assets das fotos da resolução feita à mão (até 4); exibidas em `/_blob/<id>` e enviadas à correção |
| resposta_final | objeto? | só em problemas de exatas: `{expr, tipo: numero\|expressao\|lista, variavel, tolerancia, unidade}`; expr em sintaxe math.js, já conferida contra `calculo` |
| calculo | string? | expressão math.js independente que a IA usou para conferir a resposta |
| final | string? | resposta final digitada pelo aluno |
| check | objeto? | `{ok: true\|false\|null, s, r, msg}`: conferência por cálculo da resposta final (s = valor do aluno, r = referência) |
| schema_sql | string | só em exercícios de SQL (SQLite); senão vazio |
| resposta_referencia, criterios[] | | |
| minutos_esperados | number | |
| status | `pending` \| `submitted` \| `graded` \| `discarded` \| `pretest_done` | só um aberto por vez; `pretest_done` = pré-teste respondido ou pulado (fica fora do Histórico e das médias) |
| perguntas, respostas, skipped | | só no pré-teste: `perguntas: [{q, r, why}]` (pergunta, resposta esperada, porquê), `respostas: string[]` (palpites do aluno), `skipped: true` se pulou |
| ptEval | array? | só no pré-teste: correção da IA de cada palpite, `[{st, c}]` com `st` = `certo` \| `parcial` \| `errado` \| `branco` (sem IA) \| `''` (não avaliado) e `c` = comentário curto. Sem nota e sem efeito no domínio; vai para o prompt da explicação do item |
| partes | array? | exercício em partes (aprendizado com domínio abaixo de 70): `[{p, r, h}]` = pedido de uma parte, resposta esperada e dica sugerida. Com partes, `enunciado` traz só o contexto comum |
| partState | array? | progresso das partes: `[{a, tries, st, fb, done}]` = resposta, tentativas de conferência, `ok` \| `parcial` \| `errado` \| `revelado`, último comentário da IA e se a parte foi concluída. Rascunho também em `localStorage` (`estpt-<id>`) |
| partMode | `'partes'`? | gravado no envio quando o exercício foi respondido em partes; a correção e a tela de resultado usam |
| prova | boolean? | exercício de prova de domínio ("Já sei: fazer a prova do item"): com nota 4+ sem dica, sem solução revelada e sem a IA escrever, o item é promovido para revisão |
| itemSnap | object? | gravado na correção: `{itemId: estado do item antes da correção}` (sem o id), para refazer o efeito da nota se ela for contestada |
| breakdown | object? | conta da nota por item: `{itemId: {p: [{c, w, g, t, y}], d, l, sum, tot, nota}}` = critério, peso, ganho, tipo (`conceito` \| `forma`), porquê; desconto e lista de deslizes; soma, total e nota arredondada. Só existe quando a IA devolveu uma conta que fecha em 5 pontos; atualizado na reavaliação |
| dispute | object? | contestação: `{lines, arg, resposta, mudou, before, at}` (`lines` = linhas da conta contestadas) = argumento do aluno, resposta da IA, se a nota mudou, notas finais antes e quando |
| aiNotas / aiFinal | object? | notas da IA originais (`aiNotas`) e notas finais da IA depois da reavaliação (`aiFinal`), guardadas quando a nota é contestada |
| selfGraded, selfAt | boolean?, string? | a nota final foi definida pelo aluno; no histórico do item, a entrada fica com `self: true` e `ai` = nota da IA |
| source | `pagina` \| `chat` | |
| elapsed | segundos | tempo ativo acumulado |
| draft | string | rascunho salvo ao sair |
| solution, perceived, conf, secs | | perceived `facil` \| `ok` \| `dificil`; conf 1 = chutei, 2 = inseguro, 3 = razoável, 4 = certeza (marcada antes de enviar; exercícios antigos não têm) |
| notas, finalGrades, changes | objetos por item | |
| correta, feedback, resposta_sugerida, gradedAt | | |
| material | string? | trechos de livro usados (até 20 mil caracteres), marcados como FONTE ou APOIO; enviados também na correção |
| fonte | string? | rótulo "livro: capítulo · p. x–y" |
| instructions | string? | pedido do aluno só para este exercício (via assistente) |
| formato, linguagem | string? | formato principal sugerido pela IA (`texto`, `codigo`, `diagrama`) e linguagem do código |
| answer | objeto? | resposta em partes: `{text, code, lang, diagram:{nodes:[{id,kind,label,x,y}], edges:[{id,from,to,label,dashed}]}}`; `solution` guarda a versão em texto de tudo junto |
| draftAnswer | objeto? | rascunho em partes, salvo ao sair do exercício |
| hints | string[]? | dicas dadas pela IA do exercício |
| chat | array? | conversa com a IA do exercício: `[{role, content}]` (até 30) |
| rewrites | string[]? | motivos das reescritas do enunciado |
| revealed | boolean? | o aluno viu a solução de referência |
| aiEdits | string[]? | edições feitas pela IA na resposta, a pedido do aluno |
| qa | array? | dúvidas sobre a correção: `[{q, a}]` (até 12) |
| tipo | string? | `explicacao` = exercício de revisão que pede para explicar, prever ou comparar (a cada 4 revisões do item) |
| selfExp | objeto? | autoexplicação opcional depois de acertar no aprendizado: `{text, comentario, completa, lacunas[], date}` |
| apoio, exemplo, fills | | modo aprendizado: `apoio` `exemplo` \| `completar` \| `nenhum`; `exemplo: {titulo, problema, passos:[{texto, oculto}]}` (o texto de um passo oculto é a resposta esperada); `fills: string[]` = o que o aluno escreveu nos passos ocultos, por índice |

### `chunks/<subjectId>--c<n>`
Partes de um livro ou site importado, com até ~80 mil caracteres cada (um ou mais capítulos; capítulo grande vira "parte 1, 2…").

| Campo | Tipo | Notas |
|---|---|---|
| subject, n, title, book | | `book` = título do livro de origem |
| secs | number[] | índices dos capítulos (`source.sections`) contidos nesta parte |
| p0, p1, unit | | páginas (`p`), seções do EPUB (`sec`) ou seções de uma página da web (`s`) |
| src, role, url | | `src` = tipo da fonte; `role: ref` nas referências; `url` = endereço da página, nos sites. Fontes com `unit: s` ficam em partes de até ~14 mil caracteres |
| text | string | texto extraído |
| resumo, conceitos | | gerados pela IA na importação |

Não assine `chunks` com `onSnapshot`: são documentos grandes. Leia sob demanda.

### `resources/<id>`
Materiais recomendados. `id` = hash do assunto com a URL (ou com o título, se não houver URL).

| Campo | Tipo | Notas |
|---|---|---|
| subject | string | |
| url | string | vazio em sugestões sem busca |
| title, author, domain | string | |
| type | `documentacao` \| `artigo` \| `video` \| `livro` \| `curso` \| `pratica` \| `outro` | |
| level | string | iniciante, intermediário, avançado |
| why | string | por que vale a pena |
| items | string[] | itens do roadmap que o material ajuda |
| verified | boolean | `true` = a URL veio de uma busca real |
| search | string | termos para links de pesquisa (sugestões sem busca) |
| status | `novo` \| `salvo` \| `visto` \| `descartado` | |
| created | ISO | |

### `projects/<id>`
Projetos práticos de um assunto ou globais (integradores). `id` = hash do assunto (ou `_global`) com o título.

| Campo | Tipo | Notas |
|---|---|---|
| subject, title, summary, why | string | |
| level, hours | | nível e estimativa de horas |
| items | string[] | itens do roadmap que o projeto pratica |
| deliverables, stack, criteria, stretch | string[] | entregáveis, stack, critérios de qualidade, desafios extras |
| milestones | array | `[{t, done}]` em ordem |
| status | `sugerido` \| `andamento` \| `concluido` \| `descartado` | |
| focus | string | pedido do aluno ao gerar |
| reviews | array (até 10) | `[{date, input, feedback, next[]}]` |
| created, started, finished | ISO | |
| scope | `global` | só em projetos integradores; nesses, `subject` = `_global` |
| subjects | string[] | assuntos que o projeto integrador junta |
| targets | array | `[{id, how}]`: pontos fracos que o projeto fortalece e o que exige de cada um |
| base | string[] | itens fortes usados como apoio |
| priorities, limits | string | prioridades e limitações do aluno no momento da sugestão |

### `concepts/c<base36>`
Explicações da sessão "Entender um conceito".

| Campo | Tipo | Notas |
|---|---|---|
| question, stuck | string | o que o aluno quer entender e onde travou |
| source | objeto | `{kind, excerpt, url?, chunk?, image?}`; url = link buscado pelo Exa; chunk = capítulo de livro importado; image = veio de uma foto (excerpt = texto transcrito pela IA); kind `livro` \| `doc` \| `video` \| `artigo` \| `aula` \| `outro`; excerpt = trecho colado (até 4.000 caracteres guardados) |
| subject, item | string? | assunto e item relacionados (de onde veio ou onde foi guardado) |
| title | string | nome curto do conceito, dado pela IA |
| pretest | string? | tentativa do aluno antes de ler (pré-teste) |
| parent | string? | id do conceito do qual este é uma lacuna |
| exp | objeto | `{attempt, core, bridge, analogy, example, pitfalls[], diagram}`; attempt = comentário da IA sobre o pré-teste; textos em markdown, diagram em Mermaid |
| check | objeto | `{q, expected, criteria[]}`: pergunta de checagem |
| attempts | array (máx. 10) | `{date, answer, grade, feedback, gaps[]}` |
| grade | 0–5? | última nota da checagem |
| thread | array (máx. 12) | `{q, a}`: aprofundamentos (mais simples, técnico, outro exemplo, por quê, perguntas) |
| links | array | `{item, subject}`: onde o conceito foi guardado |
| fromItem | boolean? | explicação criada pelo Estudar de um item (já nasce ligada a ele; `pretest` guarda os palpites do pré-teste do item) |
| notion | objeto? | `{id, url, title, synced, dir: out}`: página criada no Notion por "Enviar para o Notion" |
| guided | objeto? | só em conceitos criados na sessão guiada: `{v, tipo, porque, porque_resposta, passos[{md, pausa, pausa_resposta}], contraste, equivocos[{parece, por_que_parece, na_real}], perguntas[{tipo, pergunta, resposta_modelo, criterios[]}]}`; tipo `comparacao` \| `processo` \| `mecanismo` \| `definicao`; perguntas são 3 (explicar, aplicar, borda). `exp` e `check` continuam preenchidos (usados na revisão em Hoje); conceitos antigos ganham `guided` quando abertos pela primeira vez |
| session | objeto? | progresso da sessão guiada: `{step, why: {answer, at}, conf (1–5), answers[{answer, grade, feedback, faltou[], lacuna, at}], summary, apply: {text, due, status?, snooze?}}`; apply.status `used` \| `dropped`; snooze conta os adiamentos; a nota de cada resposta também vai para `grade` |
| fb | objeto? | `{tags, text, at}`: feedback do aluno sobre a explicação (tags: claro, longa, curta, tecnica, raso, exok, exfalta, anok, anruim, diag) |
| revisit, interval | YYYY-MM-DD?, dias | só para conceitos avulsos: quando volta em Hoje; nota 4+ multiplica o intervalo por 2,5 (mínimo 3), senão volta em 1 dia |
| created, updated | ISO | |

### `notes/n<base36>`
Anotações do aluno.

| Campo | Tipo | Notas |
|---|---|---|
| title | string? | título da página (aba Páginas); sem ele, a primeira linha do texto vira o título |
| text | string | markdown, até 60.000 caracteres. Além do markdown comum, usa `- [ ]`/`- [x]` (checklist), `![](img:<asset>)` (imagem no meio do texto) e `[[pg:<id>]]` (link para subpágina), cada um numa linha; cor no meio do texto como `{{cor|fundo|trecho}}` (cores: gray, brown, orange, yellow, green, blue, purple, pink, red; um dos dois pode ficar vazio) |
| parent | string? | página de cima: id de outra nota; `""`, ausente ou `ninbox` (valor antigo da Caixa de entrada, que não existe mais) = primeiro nível. Pai inexistente também cai no primeiro nível |
| order | number? | posição entre as irmãs na árvore; nota nova (pelo botão Anotar ou não) entra no fim |
| fav | bool? | aparece em Favoritos |
| icon | string? | ícone da página, no mesmo formato de `subjects.icon` (nome de ícone geral ou `si:<marca>`) |
| icoColor | string? | cor do ícone: gray, brown, orange, yellow, green, blue, purple, pink ou red; vazio = automática. O mesmo campo existe em `subjects` e `folders` |
| subject, item, concept, exercise | string | vínculos (vazio = sem vínculo); `item` ligado faz a nota entrar nos prompts de gerar e corrigir exercícios desse item |
| items | string[] | itens do exercício em que a nota foi escrita |
| images | `{id}`[]? | imagens da nota (na aba Páginas, as que aparecem no texto); `id` é o asset do artefato, exibido em `/_blob/<id>`. Nota pode ter só imagens (texto vazio) |
| notion | objeto? | `{id, url, title, synced, dir}`; `dir: in` = importada do Notion ("Atualizar do Notion" troca o texto); `dir: out` = enviada ao Notion ("Atualizar no Notion" substitui a página) |
| review | objeto? | `{date, verdict: ok \| ajustar, points: [{tipo: certo \| impreciso \| faltou, texto}], stale?}`; `stale` = a nota (texto ou imagens) foi editada depois da revisão |
| created, updated | ISO | |

### `folders/<id>`
Pastas que agrupam assuntos. `id` = `f-` + nome em slug.

| Campo | Tipo | Notas |
|---|---|---|
| name | string | nome da pasta |
| icon | string? | mesmo formato do ícone de assunto (`ICONS` ou `si:` + logo); vazio = ícone de pasta |
| order | number | ordem na lista |
| created | AAAA-MM-DD | |

### `settings/profile`
Perfil global do aluno para os projetos integradores.

| Campo | Tipo | Notas |
|---|---|---|
| priorities | string | o que é prioridade agora |
| limits | string | limitações e contexto (tempo, máquina, custo) |
| diag | objeto | `{text, date}`: última leitura da IA sobre o mapa de habilidades |
| lang | `pt` \| `en` | idioma da interface e da IA (também em `localStorage` na chave `praxis-lang`) |
| retention | 0.8–0.95? | meta de lembrança do agendador (padrão 0.9) |

### `settings/explain`
Preferências de explicação do Entender.

| Campo | Tipo | Notas |
|---|---|---|
| log | array | últimos 40 feedbacks `{cid, tags, text, at}` (um por conceito; editar substitui). Os 20 mais recentes, com peso 0,85^idade, viram as diretrizes enviadas à IA |
| manual | string | preferências escritas pelo aluno, enviadas em toda explicação |

### `settings/integrations`
Preferências das integrações.

| Campo | Tipo | Notas |
|---|---|---|
| notion.parent | objeto? | `{id, title, url}`: página do Notion onde "Enviar para o Notion" cria as páginas; vazio = rascunho privado |
| cal | objeto | `{on, start, end, news}`: `on` = já planejou na agenda (liga o resumo do dia no Hoje); `start`/`end` = janela de estudo `HH:MM`; `news` = itens novos por dia no planejamento (0–3) |

Os eventos da agenda não ficam no banco: o praxis reconhece os seus pelo título começando com "📚 praxis" ou pela marca `[praxis]` na descrição.

### `labs/<id>`
Laboratórios gravados na pasta playground do computador do aluno.

| Campo | Tipo | Notas |
|---|---|---|
| subject, items | | assunto e itens praticados |
| title, type, summary, stack | string | type: `experimento` \| `miniprojeto` \| `legado` \| `livre` |
| dir | string | caminho absoluto da pasta do laboratório |
| files | array | `[{path, role, desc}]`; role: pronto, implementar, teste, doc, config, legado |
| commands | objeto | `{preparar, rodar, testar}` |
| objectives, criteria | string[] | |
| minutes | number | tempo estimado |
| guide | string | conteúdo do LAB.md |
| reference | string | solução de referência dos arquivos a implementar (só para a revisão) |
| request | string | pedido do aluno |
| status | `pronto` \| `entregue` | |
| exerciseId, notes, submittedAt | | entrega: vira um exercício `source: lab` corrigido pela IA |

### `meta/sobre`
Resumo destas regras para o Claude seguir quando o pedido vem pelo chat.

## Algoritmo

**Aprendizado.** Item novo começa com um pré-teste sem nota. A dificuldade segue o domínio: abaixo de 30% o exercício é introdutório, de 30% a 70% intermediário, e acima de 70% desafiador. O apoio também: abaixo de 25% vem um exemplo resolvido e um problema gêmeo; de 25% a 50%, um exemplo com 1 ou 2 passos em branco; acima, sem apoio (ou sempre sem, com `noExample`). Exercício com exemplo nunca promove o item. O item vira `revisao` (intervalo 1, facilidade 2.5, revisão amanhã) quando a IA marca `dominado` com nota ≥ 4.

**Nota final da revisão** (a partir da nota da IA, `q`):
- `q ≥ 4` e achou difícil: −1
- `q ≥ 4`, levou mais que o dobro do tempo esperado e a nota ainda está ≥ 4: −1
- `q = 4`, achou fácil e terminou dentro do tempo: vira 5
- `q ≥ 4`, marcou que chutou e a nota ainda está ≥ 4: −1
- `q ≥ 4`, usou dica e a nota ainda está ≥ 4: −1
- `q ≥ 4`, a IA escreveu na resposta e a nota ainda está ≥ 4: −1
- viu a solução: nota final no máximo 2
- se `q ≥ 3`, a nota final nunca fica abaixo de 3

**Agendamento: FSRS-5** (parâmetros padrão do py-fsrs; código em `schedule`, `fsState`, `fsR`, `fsIv`):
- A nota final vira a avaliação do FSRS: `g ≤ 2` = Again, `3` = Hard, `4` = Good, `5` = Easy.
- Estado do item: estabilidade `S` e dificuldade `D`. Item antigo sem eles: `S = max(intervalo, 1)` e `D = 5,28 − (facilidade − 2,5) × 3,92`, limitado a 1–10.
- Chance de lembrar: `R = (1 + F·t/S)^−0,5`, com `F = 19/81` e `t` = dias desde `lastReview` (sem ele, desde `due − intervalo`).
- Acerto: `S' = S · (1 + e^w8 · (11 − D) · S^−w9 · (e^(w10·(1−R)) − 1) · penalidade Hard · bônus Easy)`; erro: `S' = min(w11 · D^−w12 · ((S+1)^w13 − 1) · e^(w14·(1−R)), S / e^(w17·w18))`.
- Dificuldade: `D' = w7 · D0(Easy) + (1 − w7) · (D + (10 − D) · (−w6 · (G − 3)) / 9)`.
- Próximo intervalo: `S'/F · (meta^(1/−0,5) − 1)`, arredondado, entre 1 e 3650 dias; com erro, 1 dia. Meta = `settings/profile.retention` (padrão 0,9).
- Item que entra em revisão (dominado ou "Já sei"): `S = 3,17`, `D = 5,28` (um primeiro "Good") e revisão amanhã. Item que volta a aprender: `S` e `D` apagados.
- `changes[id].late` = dias de atraso numa revisão com nota 4+ (só para o aviso no resultado).
