# Contexto completo: praxis, plataforma de estudos com repetição espaçada e IA

Documento para entregar a uma IA que vai ajudar a evoluir, manter ou usar esta plataforma. Atualizado em 7 de dezembro de 2026, com a versão 1.2.0 ainda em desenvolvimento.

---

## 1. O que é

Uma **plataforma pessoal de estudo de programação e matemática** (o foco é esse; a ideia de servir a qualquer área foi descartada em 21/12/2026, ver `docs/proposta-multidisciplinar.md`). Ela junta repetição espaçada (estilo Anki) com uma IA que monta o plano de estudo, gera os exercícios, corrige e acompanha o domínio de cada assunto.

O fluxo básico:

1. O aluno cria um **assunto** (ex.: Docker, SQL, Orientação a objetos, Arquitetura de software) descrevendo um objetivo concreto. Também pode criar a partir de um **livro** em PDF ou EPUB.
2. A IA monta um **roadmap**: módulos com **itens** (conceitos ou habilidades), pré-requisitos entre eles e **combinações** (itens que juntam outros).
3. Cada item passa por duas fases:
   - **Aprendendo:** exercícios progressivos, do introdutório ao desafiador, até a IA julgar que o aluno domina o item.
   - **Em revisão:** repetição espaçada. O item volta em intervalos crescentes conforme as notas.
4. A IA **gera cada exercício** sob medida (código, conceito, design de sistemas, cenário real, SQL executável). Depois **corrige** com nota de 0 a 5, feedback e o ponto fraco do aluno, e o algoritmo agenda a próxima revisão.

O dono é Lucas, desenvolvedor brasileiro, usuário de Windows. A interface e todo o conteúdo são em **português do Brasil**.

**Restrição central do projeto:** não usar API paga. A IA é o próprio Claude, chamado de dentro da página pelo plano do usuário (ver a seção 3).

O nome da plataforma é **praxis** (do grego *práxis*, a prática), escrito sempre em minúsculas.

---

## 2. Onde ela roda e onde está o código

- **Formato:** um **artefato do Claude** (claude.ai). É uma única página HTML (`index.html`, cerca de 230 KB, com HTML, CSS e JS juntos), publicada e servida pelo claude.ai. Não há servidor próprio.
- **Repositório:** GitHub `LucasNoliveira/ai-learning-anki`. Pasta local: `C:\projects\personal\ai-learning-app`.
- **Ambientes** (cada artefato tem o **próprio banco**; publicar código não mexe nos dados):

| Ambiente | Slug do artefato | Link | Versão |
|---|---|---|---|
| Produção | `230d1b97-6f2b-44e6-aead-053855330cfc` | https://claude.ai/artifact/5L3JnVe8ZFdALcyKaA9tyq | v1.1.0 |
| Teste | `56658a29-9423-413d-be3a-a0aa89542f42` | https://claude.ai/artifact/BfnFqHnPvw67HcSrVC5kfB | 1.2.0 em desenvolvimento (rc11) |

- **Mockup do redesign:** um canvas de design separado em https://claude.ai/artifact/K8g9fsL4YRuUc4ZPBgDDJx. O redesign já foi aplicado no ambiente de teste.

### Arquivos do repositório

```
index.html          a página inteira (HTML, CSS e JS)
README.md           visão geral e fluxo de trabalho
CHANGELOG.md        o que mudou em cada versão (Keep a Changelog, SemVer)
BACKLOG.md          ideias e pedidos ainda não feitos
ENVIRONMENTS.md     ids, links e capacidades declaradas de cada artefato
docs/dados.md       modelo de dados completo e regras do algoritmo
docs/migracoes.md   registro de mudanças na estrutura dos dados
docs/contexto-para-ia.md  este documento
backups/            exportações do banco de produção (JSON)
.gitattributes      força LF (* text=auto eol=lf)
```

`index.html` é a **fonte da verdade**: qualquer mudança é feita direto nele.

---

## 3. Capacidades do artefato (como a página faz o que faz)

A página roda dentro do claude.ai e acessa recursos por `await claude.use(nome)`. O resultado é `null` quando o recurso não está disponível, e a página precisa funcionar com essa ausência.

| Capacidade | Uso na plataforma |
|---|---|
| `db` | Banco de documentos do artefato (estilo Firestore, até 256 KB por documento, `onSnapshot` para tempo real). Regras: leitura para nível `admin`, escrita só para o dono. |
| `sample` | Chamar o Claude a partir da página, **usando o plano do usuário** (sem chave de API). Tem `sample.json(prompt, {modelTier})` para respostas em JSON e chamadas com `tools` para o assistente e a IA do exercício. Entrada limitada a cerca de 256 KB. |
| `mcp` | Conectores do usuário: **Exa** (`web_search_exa`, que exige `query` e `objective`) para buscar materiais, e **`host:playground`**, um servidor MCP local no Claude Desktop, para os laboratórios. |

Declaração atual (teste):

```json
{"db":{"rules":[{"path":"","read":"admin","write":"owner"}]},"sample":{},"mcp":{"servers":[{"server":"Exa","tools":["web_search_exa"]},{"server":"host:playground","tools":["list_allowed_directories","create_directory","write_file","directory_tree","read_multiple_files"]}]}}
```

A produção ainda não tem `host:playground`. Ele entra no lançamento da 1.2.0. Para adicionar uma capacidade, primeiro se declara e depois se publica o código que a usa.

### Restrições de ambiente (CSP)

- Scripts externos só de `cdn.jsdelivr.net` e `cdnjs.cloudflare.com`. Fontes vêm do Google Fonts. Imagens remotas e `fetch` para outros domínios são bloqueados.
- Bibliotecas usadas: **sql.js 1.10.3** (SQLite no navegador, build `sql-asm`), **pdf.js 3.11.174** (worker falso na thread principal via `globalThis.pdfjsWorker`), **JSZip 3.10.1** (EPUB), **mermaid 10.9.1** (`securityLevel: strict`) e **CodeMirror 5.65.16** (addons closebrackets, matchbrackets e simple mode para Rust e Dockerfile; tema material-darker).
- Fontes: Space Grotesk (títulos), Inter (texto) e JetBrains Mono (código).

---

## 4. Funcionalidades (estado atual no ambiente de teste)

### Telas
- **Hoje:** saudação, cartão "Sessão de hoje" com anel de progresso do dia (feitos / feitos + vencendo) e botão que começa pelo assunto com mais revisões. Também tem a caixa do assistente, a "Fila de hoje" (revisões por assunto e próximos itens para aprender), a previsão de revisões dos próximos 7 dias, o progresso por assunto e os projetos em andamento.
- **Barra lateral:** no computador, recolhível para uma coluna de ícones (botão ao lado do logo ou Ctrl+\\; salvo em `localStorage` na chave `praxis-side`). No celular vira a barra de baixo.
- **Projetos (global):** formulário "Projeto integrador" (assuntos, prioridades, limitações, pedido, tamanho), "Seu mapa" com domínio, nível, pontos fortes e fracos de cada assunto e a última leitura da IA, e a lista de todos os projetos (globais e por assunto) com filtro de status.
- **Pastas:** agrupam assuntos (`folders/<id>`, campo `folder` no assunto). Aparecem na página Assuntos (seções, arrastar e soltar, menu ··· da pasta) e na barra lateral (abrem e fecham).
- **Assuntos:** cartões com objetivo, barra de progresso e revisões vencendo.
- **Página do assunto:** objetivo, preferências de exercício, barra "Peça algo à IA sobre…", números (dominados, aprendendo, a começar) e abas **Roadmap**, **Materiais**, **Projetos**, **Laboratórios** e **Livros de referência**. O roadmap mostra cartões por módulo, com status, histórico de notas e próxima revisão. O menu "···" de cada item tem: Já sei, Criar laboratório, Materiais sobre o item e Remover.
- **Exercício (modo foco):** tela cheia sem navegação, com "Sair" (salva o rascunho e pausa o cronômetro), título, cronômetro de tempo ativo e menu para descartar. O enunciado e a resposta ficam na coluna principal e a IA do exercício fica à direita. No rodapé: "Como foi?" (fácil, ok, difícil) e "Enviar para correção".
- **Resultado:** nota por item, explicação do ajuste da nota, feedback, resposta sugerida, "Dúvida sobre a correção" e próximos passos.
- **Histórico:** exercícios corrigidos, com filtro por assunto.
- **Navegação:** barra lateral com Hoje, Assuntos, Histórico, Assistente (Ctrl+K) e a lista de assuntos com as revisões do dia. No celular ela vira uma barra embaixo.

### Criação de assunto
- **Por objetivo:** nome, objetivo, nível e preferências opcionais. A IA gera o roadmap.
- **Por livro (PDF ou EPUB):** a leitura acontece no navegador. O livro é dividido pelo sumário (ou em blocos de 20 páginas) e o aluno escolhe os capítulos. A IA resume cada parte e monta o roadmap ligado a capítulos e páginas. A importação pode ser retomada. Dá para "Adicionar capítulos" depois.
- **Livro de referência** num assunto existente: o livro vira material de apoio. Cada item é ligado a até 2 trechos, e a IA pode sugerir até 8 itens novos que o livro cobre (marcados como "sugerido pelo livro", com o motivo).

### Exercícios
- Gerados conforme a fase e o domínio do item: introdutório abaixo de 30%, intermediário entre 30% e 70%, desafiador acima de 70%. Seguem as **preferências do assunto** e, quando houver, os trechos do livro (FONTE e APOIO).
- **Formatos de resposta em abas**, combináveis:
  - **Texto.**
  - **Código:** CodeMirror com 17 linguagens. Em exercícios de SQL, "Executar query" (Ctrl+Enter) roda nas tabelas do exercício.
  - **Diagrama:** editor visual com blocos de serviço, banco, fila, cache, usuário, sistema externo e nota, setas com rótulo e seta tracejada para comunicação assíncrona.
  - Blocos ```mermaid no texto viram desenho ao vivo.
- **IA do exercício:** um chat que enxerga o rascunho e tem ferramentas: dar dica, revelar a solução, reescrever o enunciado, trocar por outro exercício, escrever na resposta (texto ou código), desenhar o diagrama, ler o material do livro e rodar query. Tudo fica registrado e afeta a nota.
- Rascunho salvo ao sair. Só um exercício aberto por vez.

### Assistente (Ctrl+K, caixa em Hoje e página `#assistente`)
A mesma conversa aparece em três lugares: a caixa em Hoje, a janela do Ctrl+K e a página inteira `#assistente`, aberta pelo botão "Página inteira" no cabeçalho do assistente. A página mostra a conversa toda (a janela e a caixa mostram as últimas 8 mensagens), com o campo fixo no pé; lá, Ctrl+K só põe o cursor no campo.

O assistente usa ferramentas da plataforma: listar e detalhar assuntos, criar assunto com roadmap, ajustar objetivo e preferências, acrescentar e editar itens, reagendar revisões, ver o histórico, ler o trecho do livro, ver o que vence hoje, iniciar exercício (com pedidos pontuais como "estilo entrevista"), buscar materiais, analisar o progresso, sugerir e listar projetos, criar laboratório, abrir páginas e pedir um livro.

Ele mostra os passos ao vivo e tem botão Parar. Ações que mexem no progresso (remover, marcar como sabido, recomeçar) chegam como **proposta com "Confirmar"**. O assistente nunca apaga nada sozinho.

### Materiais recomendados
A página busca no **Exa** (documentação oficial, artigos, vídeos, livros, cursos e prática) e a IA escolhe e explica cada material. Só entram links que vieram da busca. Sem o Exa, a IA dá sugestões sem link, marcadas como tal. Cada material pode ser salvo, marcado como visto ou descartado.

### Conceitos (antes "Entender")
No menu, a página se chama **Conceitos**; no código e no endereço continua `entender` (`#entender`, `ent*`, coleção `concepts`). Os botões usam o verbo: "+ Entender um conceito" e, no assistente, "Entender a fundo: …".

Página `#entender`: abre na lista de conceitos ("Para rever hoje" no topo, depois busca e filtros), com o botão "+ Novo conceito" que leva ao formulário em `#entender/novo` (sem nenhum conceito ainda, `#entender` já mostra o formulário). `#entender/<id>` abre um conceito salvo; o antigo `#entender/conceitos` volta para `#entender`. O aluno traz uma dúvida de algo que leu, assistiu ou estudou, com trecho opcional. A IA (`sample.json`, nível default) devolve a explicação em camadas e uma pergunta de checagem; a página guarda tudo em `concepts`. Aprofundamentos usam `sample()` e ficam em `thread`. A checagem é corrigida de 0 a 5. Depois, uma segunda chamada recebe os assuntos e itens do aluno e propõe até 3 destinos (`item_existente`, `novo_item`, `novo_assunto`, `avulso`), validados contra o banco antes de aparecer; o aluno confirma cada um. Ligar a um item põe o item em "aprendendo" (se era novo) e registra o conceito em `items.concepts`. Conceitos avulsos têm `revisit` e aparecem na fila de Hoje no modo "responda de memória". O assistente abre a página com `open_page` (`page: entender`, `conceito`, `travou`, `trecho`, `item_id`), porque o limite de 16 ferramentas já estava cheio.

### Notas
Coleção `notes`. Um botão flutuante "Anotar" (Alt+N) abre um painel que liga a nota ao contexto da rota (`noteCtx`). As notas aparecem no conceito, no card e no menu do item, na aba Notas do assunto, na biblioteca da tela Entender, num painel recolhido do exercício e no resultado da correção. `notesBlock(ids)` junta as notas dos itens (até 3.500 caracteres) e entra nos prompts de `entExplain`, `generate` e `grade`. "Revisar com IA" usa `sample.json` (default) e grava `review`.

### Fixar no mesmo dia
Com nota final 0–2 numa revisão, o item ganha `relearn` (pendente hoje) e volta no fim da fila de Hoje como uma variação curta (modo `relearn`), até acertar uma vez (nota 4+) ou completar 3 tentativas contando a original. A variação não chama `schedule`: a nota da primeira tentativa já registrou a falha e o intervalo de 1 dia; o acerto só confirma (volta amanhã). Na 3ª falha, oferece voltar o item ao modo aprendizado. Com nota 3, é opcional ("Reforçar hoje").

### Projetos
A IA recomenda 3 projetos (pequeno, médio e de portfólio) a partir do objetivo, do roadmap, do domínio, dos pontos fracos, das preferências e dos livros. Cada projeto tem entregáveis, etapas, stack, critérios e desafios extras. O status vai de sugerido a andamento, concluído ou descartado. A "revisão da IA" recebe o que o aluno fez e devolve feedback.

**Projetos integradores (página Projetos):** a plataforma calcula um mapa de habilidades de todos os assuntos (função `skillMap`: domínio, nota média recente, falhas e facilidade de cada item → pontos fortes, fracos e nível do assunto). A IA recebe o mapa, as prioridades e as limitações do aluno e propõe projetos que unem assuntos, atacam de 2 a 4 pontos fracos e usam os fortes como base, com etapas mais guiadas onde o aluno é fraco.

### Laboratórios (funcionalidade mais recente)
A IA monta um **projeto real na máquina do aluno**, em `C:\projects\personal\playground`, para usar ferramentas de verdade (Docker, IDE, testes). Os tipos são:
- **Experimento:** viver o problema que o conceito resolve, lado a lado com a solução.
- **Mini-projeto:** o aluno implementa arquivos marcados com TODO, e os testes dizem quando terminou.
- **Legado:** refatoração com testes de caracterização.
- **Livre.**

Cada laboratório tem um `LAB.md` (roteiro), comandos para preparar, rodar e testar, e a lista de arquivos com o papel de cada um.

Em "Entregar para revisão", a IA lê os arquivos da pasta (até 40, ignorando node_modules, .git e afins) mais as anotações do aluno e corrige como um exercício.

A gravação usa o servidor MCP local `playground` (`@modelcontextprotocol/server-filesystem` 2.4.2) configurado no Claude Desktop. Detalhes e problemas conhecidos estão na seção 8.

---

## 5. Modelo de dados (banco do artefato)

O detalhe completo está em `docs/dados.md`. Resumo das coleções:

- `subjects/<id>`: name, goal, level, created, prefs, analysis, focus, source (livro), toc (partes importadas), import (estado da importação).
- `items/<subjectId>--<slug>`: subject, module, name, description, kind (`base` | `combo`), prereqs, order, status (`novo` | `aprendendo` | `revisao`), mastery (0–100), interval, ease (1.3–3.2), lapses, due (AAAA-MM-DD), lastReview, lastGrade, lastNote (ponto fraco), history (até 40 registros `{date, grade, ai, mode, secs, perceived, exercise}`), sources, refs, origin, why.
- `exercises/e<timestamp>`: subject, mode (`learn` | `review`), items, titulo, enunciado, schema_sql, resposta_referencia, criterios, minutos_esperados, status (`pending` | `submitted` | `graded` | `discarded`), source (`pagina` | `chat` | `lab`), elapsed, draft, answer `{text, code, lang, diagram}`, draftAnswer, solution, perceived, notas, finalGrades, changes, correta, feedback, resposta_sugerida, material, fonte, instructions, formato, linguagem, hints, chat, rewrites, revealed, aiEdits, qa, labId.
- `chunks/<subjectId>--c<n>`: trechos de livro (até ~80 mil caracteres) com text, resumo e conceitos. São grandes: nunca assinar com `onSnapshot`.
- `resources/<id>`: materiais recomendados (url, título, tipo, nível, por quê, itens, verified, status).
- `projects/<id>`: projetos (milestones, status, reviews…). Os integradores têm `scope: global`, `subject: _global`, subjects, targets e base.
- `settings/profile`: prioridades, limitações e a última leitura da IA (projetos integradores).
- `labs/<id>`: laboratórios (dir, files, commands, guide, reference, status `gravando` | `pronto` | `entregue`, pending com o conteúdo dos arquivos ainda não gravados, written com os já gravados, exerciseId).
- `meta/sobre`: resumo das regras para o Claude seguir quando o pedido vem pelo chat.

Toda mudança de estrutura é registrada em `docs/migracoes.md`, com backup antes. Até agora as mudanças só **adicionaram** campos opcionais.

---

## 6. Algoritmo de repetição espaçada (em código, não na IA)

**Aprendizado:** o item vira `revisao` (intervalo 1, facilidade 2.5, revisão amanhã) quando a IA marca `dominado` com nota ≥ 4. Ver a solução ou ter a resposta escrita pela IA impede marcar como dominado naquele exercício.

**Nota final da revisão** (a partir da nota `q` da IA):
- `q ≥ 4` e o aluno achou difícil: −1.
- `q ≥ 4` e levou mais que o dobro do tempo esperado: −1.
- `q = 4`, achou fácil e terminou no tempo: vira 5.
- Usou dica: −1 (se ainda estiver ≥ 4).
- A IA escreveu na resposta: −1 (se ainda estiver ≥ 4).
- Viu a solução: nota máxima 2.
- Com `q ≥ 3`, a nota final nunca fica abaixo de 3, exceto quando o aluno viu a solução.

**Agendamento** (nota final `g`):
- `g < 3`: intervalo 1, facilidade −0.2 (mínimo 1.3), lapses +1.
- `g = 3`: intervalo × 1.2 (arredondado para cima).
- `g ≥ 4`: intervalo = max(intervalo + 1, ⌈max(intervalo, 1) × facilidade⌉).
- `g = 5`: facilidade +0.1 (máximo 3.2).

---

## 7. Organização do código (`index.html`)

O script principal fica no fim do arquivo, dividido em seções com comentários `/* ---------- nome ---------- */`, nesta ordem:

SQL no navegador · agendamento · consultas · roteamento · páginas (`pgHome`, `pgSubjects`, `pgSubject`, `pgHist`, `pgMaterials`, `pgProjects`, `pgLabs`) · exercício em modo foco (`renderEx`, `renderResult`, `shell`) · cronômetro · livros (PDF e EPUB) · importação · materiais · diagramas Mermaid · preferências · criar assunto · assistente · IA no assunto · dicas · dúvidas sobre a correção · projetos · IA do exercício · resposta em texto, código e diagrama · editor de diagrama · laboratórios · IA: roadmap · IA: exercício · IA: correção · IA: análise · eventos (delegação de cliques por atributos `data-*`) · boot.

Padrões:
- **Renderização** por strings HTML em `render()`, que escolhe a página pela rota (hash `#inicio`, `#assuntos`, `#a-<id>`, `#novo`, `#historico`, `#exercicio`). `soft()` re-renderiza sem perder o foco de campos.
- **Eventos** por delegação: botões com `data-rev`, `data-learn`, `data-prac`, `data-nav`, `data-asst`, `data-lretry` e outros.
- **Tudo que vem de fora** (IA, banco, conectores) passa por `esc()` antes de virar HTML.
- **CSS** com variáveis (`--bg`, `--card`, `--ink`, `--mut`, `--line`, `--soft`, `--acc`, `--due`…) e `light-dark()` para os temas claro e escuro. O bloco "v2" no fim do CSS é o redesign.
- **Escritas parciais no banco** com `db.doc(...).update({...})`. Assinaturas com `onSnapshot` nas coleções pequenas.

---

## 8. Problemas conhecidos e decisões importantes

- **Laboratórios e o servidor `playground`:**
  - O Claude Desktop pede **uma confirmação por gravação**: cada `create_directory` e cada `write_file` gera um aviso. Mais ou menos uma em cada três volta "cancelada", sem motivo claro, mesmo quando o aluno aprova.
  - Mitigação atual: a página tenta de novo sozinha (até 3 vezes por chamada, com intervalo de 2,5 s), retoma de onde parou ("Continuar gravando", sem regravar o que já existe) e cria só as pastas que faltam.
  - Correção definitiva sugerida: um **servidor MCP próprio** com uma ferramenta que grava todos os arquivos de uma vez (uma confirmação por laboratório) e trava a pasta raiz.
- **Raiz do servidor trocada:** o `server-filesystem` aceita "roots" do cliente, e o Claude Desktop repassa as pastas da conversa ativa. Isso substitui a pasta da configuração; já aconteceu de apontar para `C:\projects\viva-corp`, a pasta de trabalho do Lucas. Por isso a página usa um caminho fixo (`C:\projects\personal\playground`) e confere `list_allowed_directories` antes de gravar ou ler. Ela **nunca grava fora da playground**.
- O `host:playground` só funciona com a página aberta no **Claude Desktop**, e só para o dono do artefato.
- Sem `sample`, por exemplo numa visualização fora do claude.ai, as funções de IA ficam desativadas com aviso. O aluno também pode pedir pelo chat ("gera minhas revisões de hoje"), usando o mesmo banco.
- O redesign deixou de fora o painel lateral de detalhes do item e a barra de progresso de "sessão" no exercício. A plataforma ainda não tem sessão com várias questões em sequência.

---

## 9. Fluxo de trabalho e preferências do dono

- **Tudo direto na `main`, sem branches**: o Lucas pediu explicitamente.
- A IA faz o commit localmente, com mensagens em português no estilo `feat:` / `fix:`. **O Lucas faz o `git push`.**
- Toda mudança atualiza o `CHANGELOG.md` em "Não lançado".
- Primeiro se publica no artefato de **teste**. A produção só recebe a versão no lançamento: o changelog vira a versão, cria-se a tag `vX.Y.Z`, faz-se backup de produção em `backups/` e atualiza-se o `ENVIRONMENTS.md`.
- Mudanças são verificadas com simulações (jsdom com o banco, a IA e o MCP simulados) e checagem visual no navegador antes de publicar.
- Antes de mudanças grandes, o Lucas prefere ver um **mockup** primeiro.
- Comunicação em português, direta.

---

## 10. Próximos passos sugeridos (em ordem)

1. Servidor MCP próprio para os laboratórios (uma confirmação por laboratório e pasta travada).
2. Levar os testes de simulação para o repositório (`npm test`) e dividir o `index.html` em alguns arquivos (o artefato aceita vários).
3. Lançar a 1.2.0 em produção com um botão de exportar e importar backup.
4. Controle de carga diária (limite de revisões e de itens novos, recuperação depois de dias parado).
5. Revisões rápidas (perguntas curtas) além dos exercícios completos.
6. Rodar Python e JavaScript no navegador antes de enviar (Pyodide), como já acontece com o SQL.
7. Contestar a correção.
8. Painel de progresso (previsão, calendário, domínio por módulo).
9. Caderno de erros por item.
10. Lembrete diário de revisões.

Itens antigos do `BACKLOG.md`: exportar e importar backup pela página, página do item com histórico completo, editar pré-requisitos, expandir o roadmap com a IA e importar sites pelo chat.

## Idiomas (português e inglês)

- O idioma vem de `localStorage['praxis-lang']` (`pt` ou `en`, padrão `pt`) e também fica em `settings/profile.lang`. Trocar recarrega a página.
- **Textos de interface** ficam em português no código, envolvidos por `TL('texto')`. O dicionário `EN` (no topo do script) mapeia cada texto exato para o inglês, com o HTML intacto. Ao criar ou mudar um texto de interface: envolva com `TL(...)` e acrescente a tradução em `EN`. Um texto sem entrada em `EN` aparece em português.
- **Nunca** envolva com `TL` valores internos: status (`novo`, `aprendendo`, `revisao`…), rotas, chaves de dados, valores de `enum`, nomes de módulo gravados, comparações. Eles continuam em português nos dois idiomas.
- **Prompts para a IA** ficam em português. Em inglês, `wrapSample` acrescenta ao fim de cada pedido uma instrução para escrever em inglês tudo o que o aluno lê.
- Datas usam `LOC` (`pt-BR` ou `en-US`) e decimais usam `DEC`.
- O conteúdo do aluno (assuntos, itens, objetivos) não é traduzido.
