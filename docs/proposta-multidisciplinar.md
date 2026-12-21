# Proposta: praxis para qualquer área de estudo

> **Descartada em 21/12/2026.** O praxis vai focar em programação e matemática; esta proposta fica só como registro e saiu do backlog.

Investigação de 8 de dezembro de 2026. O objetivo é que a praxis sirva para história do Japão, biologia, japonês e uma base de conhecimento pessoal, não só para tecnologia.

---

> **Status:** ideia para o futuro, sem data. Não é o foco agora.

> **14/12/2026:** o bloco de **fórmulas (KaTeX)** e a **resposta com foto da resolução** foram adiantados e valem para todos os assuntos, sem receita. Diferença em relação à regra 1 abaixo: a regra curta de notação matemática foi acrescentada a todos os prompts, inclusive os de tecnologia (cerca de 240 caracteres a mais por pedido). No mesmo dia entraram o tipo de exercício "problema" com a resposta conferida por cálculo (math.js) para assuntos marcados como exatas, que é uma primeira "receita" além de tecnologia, e os gráficos de funções em blocos ```grafico. Continua pendente a prática intercalada.

## 0. Decisão de 8/12/2026: blocos combinados pela IA, não perfis fixos

A meta é poder criar **qualquer** assunto (química, teologia, mecânica, música, hardware, JavaScript, sistemas distribuídos…) sem prever cada área. Em vez dos perfis fixos descritos na seção 4.1, a plataforma terá **blocos de prática**, e a IA monta uma **receita do assunto** quando ele é criado:

- **Tipos de exercício**, escolhidos de um catálogo: explicar, resolver problema, código, comparar, analisar texto ou fonte, ordenar etapas, desenhar diagrama, traduzir, cálculo…
- **Ferramentas ligadas:** editor de código, rodar JavaScript na página, fórmulas (KaTeX), partitura e som (abcjs + áudio), linha do tempo, imagens com oclusão, voz (tts e ditado), laboratório.
- **Quanto de memorização**, ou seja, a quantidade de cartões por item.

O aluno vê a receita e pode ajustá-la, como já faz com as preferências.

| Assunto | Receita provável |
|---|---|
| JavaScript | A de hoje, mais rodar o código na página |
| Sistemas distribuídos | A de hoje: diagramas, projetar, laboratórios |
| Hardware | Diagramas de componentes, explicar funcionamento, cartões de termos, problemas |
| Mecânica | Fórmulas, problemas com cálculo, diagramas de forças |
| Química | Fórmulas e equações, estequiometria, cartões de nomenclatura, mecanismos como etapas |
| Teologia | Análise de textos e fontes, comparar tradições, argumentar, cartões de conceitos |
| Música | Partitura na tela, tocar som para treinar o ouvido, cartões de teoria |

### Regras para não estragar o que existe

1. A plataforma atual vira a receita **"tecnologia"**, **idêntica** à de hoje: mesmos prompts e mesmas telas. Todo assunto existente recebe essa receita automaticamente.
2. Só **adições** nos dados, sem migração.
3. **Testes no repositório antes de mexer**, incluindo um teste de que um assunto de tecnologia gera exatamente o mesmo prompt de antes.
4. Tudo passa pelo artefato de **teste**; a produção só recebe com aprovação e backup.
5. **Um bloco por vez**, desligado por padrão nos assuntos antigos.

### Ordem

1. **Fundação, sem mudança visível:** testes no repositório e divisão do `index.html` em arquivos.
2. **Receita do assunto**, com a atual virando "tecnologia", e os primeiros exercícios genéricos (analisar texto, resolver problema, comparar).
3. **Blocos de maior alcance:** fórmulas, cartões com FSRS e rodar JavaScript.
4. **Blocos específicos**, conforme a necessidade: partitura e som, imagens, voz, linha do tempo, notas.

O resto deste documento continua valendo nas partes técnicas: cartões, FSRS, voz, imagens, notas, dados e riscos. Onde ele fala em "perfis", leia "receitas montadas a partir dos blocos".

---

## 1. Resumo

A plataforma foi feita em torno de uma unidade de prática: **um item do roadmap → um exercício gerado pela IA, de 5 a 20 minutos, corrigido pela IA**. Isso funciona bem para habilidades (programar, projetar sistemas, resolver problemas), mas tem três limites para outras áreas:

1. **Volume.** Japonês tem cerca de 2.000 kanji e milhares de palavras; biologia e história têm centenas de termos, datas e estruturas. O roadmap atual cria 15 a 35 itens por assunto e revisa cada um com um exercício longo. Não dá para revisar 50 palavras por dia assim, nem pelo tempo nem pelo limite de uso do plano do Claude.
2. **Tipo de prática.** Lembrar um fato, reconhecer uma estrutura num desenho, ordenar eventos, ouvir e falar um idioma, explicar uma causa histórica: cada um pede um formato diferente. Hoje os formatos são texto, código e diagrama de arquitetura.
3. **Origem do conhecimento.** Numa base de conhecimento, quem decide o que aprender são as **notas do aluno**, não um roadmap gerado pela IA.

**A proposta em uma frase:** manter o roadmap e os exercícios (que continuam sendo a parte de *aplicar*), acrescentar **cartões** (unidades pequenas de memória, revisadas em segundos e sem custo de IA na revisão), escolher formatos e ferramentas por **perfil de assunto**, e criar **notas** como fonte de cartões e exercícios.

O que muda para cada exemplo:

| Assunto | Como ficaria um dia de estudo |
|---|---|
| **Japonês** | 15 minutos de cartões (kanji, vocabulário com leitura e áudio, frases), um exercício de produção (escrever ou traduzir frases, corrigido pela IA) e, às vezes, ditado (ouvir e escrever) ou fala (falar e conferir a transcrição). |
| **História do Japão** | Cartões de datas, pessoas e conceitos; exercícios de "por que aconteceu", ordenar eventos numa linha do tempo, comparar períodos e analisar uma fonte primária. |
| **Biologia** | Cartões de termos e funções; rotular estruturas numa imagem (oclusão); desenhar ou ordenar um processo (mitose, ciclo de Krebs); explicar mecanismos; exercícios com dados (Python no navegador, opcional). |
| **Base de conhecimento** | Você escreve notas; a IA ajuda a limpar, sugere ligações entre notas e gera cartões; leituras importadas voltam aos poucos (leitura incremental) até virarem notas e cartões. |

---

## 2. O que hoje é específico de tecnologia (no código)

| Onde | Suposição atual |
|---|---|
| `ROADMAP_PROMPT` | "Você é um especialista em ensino de **tecnologia**"; 15–35 itens "praticáveis com exercícios"; exemplo de combinação em SQL. |
| `generate()` (exercício) | Formatos: código, query, explicar, projetar sistema, depurar; Mermaid para arquitetura; lista de linguagens de programação; `schema_sql`. |
| `grade()` (correção) | Avalia Mermaid e "diagrama desenhado" como componentes de sistema; escala 0–5 por item. |
| Editor de diagrama | Paleta fixa `DK`: serviço, banco, fila, cache, usuário, sistema externo, nota. |
| Abas de resposta | Texto, Código (CodeMirror), Diagrama. |
| Laboratórios | Projeto de software gravado em disco; testes; Docker. |
| Projetos | "stack", "entregáveis" de software. |
| Materiais | "documentação oficial", cursos, prática interativa. |
| Agendamento | Um intervalo por item, SM-2 simplificado, revisão sempre por exercício completo. |
| Assistente | Regras e ferramentas falam de exercícios e laboratórios de código. |

Nada disso precisa ser jogado fora. A maior parte vira **um dos perfis**.

---

## 3. O que a ciência do aprendizado diz que precisamos oferecer

- **Prática de recuperação e espaçamento** são as técnicas com melhor evidência em revisões amplas (Dunlosky et al., 2013): testar a si mesmo e distribuir a prática no tempo. A plataforma já faz isso; falta fazer em granularidade fina.
- **Elaboração** ("por que isso é verdade?", "como se liga ao que já sei?") e **intercalação** de tópicos têm apoio moderado e são o núcleo do que história e biologia pedem além da memorização.
- **Respostas geradas** (escrever a resposta) funcionam melhor que reconhecimento (múltipla escolha). Múltipla escolha deve ser exceção, para iniciantes.
- **Como escrever bons cartões:** uma ideia por cartão (princípio da informação mínima, Wozniak), entender antes de memorizar, evitar listas e conjuntos, e cartões precisos, consistentes e com esforço na recuperação (Matuschak). Escrever bons cartões é difícil e cansativo; é aí que a IA ajuda mais.
- **Algoritmo:** o FSRS, usado no Anki desde 2023, prevê a memória melhor que o SM-2 para quase todos os usuários no benchmark público. Ele separa dificuldade de estabilidade: um cartão que foi difícil pode chegar a intervalos longos, o que o SM-2 não permite.
- **Idiomas:** para japonês, o consenso prático é combinar repetição espaçada (kanji, vocabulário, leituras), frases em contexto (sentence mining) e exposição real. Frases funcionam melhor depois do básico.
- **História:** além de fatos, o que se avalia é pensamento histórico: causação (causas imediatas e de longo prazo), cronologia e periodização, contextualização, comparação, continuidade e mudança, e uso de evidências e fontes.
- **Biologia e anatomia:** oclusão de imagem (esconder rótulos de um diagrama e lembrar o nome) é a técnica padrão para estruturas visuais.
- **Base de conhecimento:** notas que geram cartões (modelo do RemNote) e leitura incremental (SuperMemo): importar textos, extrair trechos, transformar em perguntas e rever tudo em intervalos.

---

## 4. Modelo proposto

### 4.1 Perfis de assunto

Cada assunto ganha `kind`, escolhido pela IA na criação e editável depois. O perfil é **um objeto de configuração**, não código separado por área:

```js
PROFILES = {
  tecnologia: { roadmapRole: "especialista em ensino de tecnologia", itemKinds: ["conceito","habilidade"],
                exerciseTypes: ["codigo","sql","explicar","projetar","depurar"], answerTabs: ["texto","codigo","diagrama"],
                diagramPalette: "sistemas", cards: "poucos", labs: true, projects: true },
  idioma:     { itemKinds: ["kana","kanji","vocabulario","gramatica","expressao","habilidade"],
                exerciseTypes: ["traduzir","produzir_frase","ditado","fala","leitura","conversa"],
                answerTabs: ["texto"], ime: true, tts: true, dictation: true, cards: "muitos", targetLang: "ja" },
  humanidades:{ itemKinds: ["evento","pessoa","conceito","periodo","processo"],
                exerciseTypes: ["explicar_porque","comparar","linha_do_tempo","fonte_primaria","ensaio_curto"],
                answerTabs: ["texto","diagrama"], diagramPalette: "conceitos", timeline: true, cards: "medio" },
  ciencias:   { itemKinds: ["termo","estrutura","processo","mecanismo","calculo"],
                exerciseTypes: ["explicar_mecanismo","rotular","ordenar_processo","problema","interpretar_dados"],
                answerTabs: ["texto","diagrama"], diagramPalette: "processos", images: true, cards: "medio" },
  exatas:     { exerciseTypes: ["problema","demonstracao","explicar"], math: true },
  base:       { notesFirst: true, cards: "das notas", roadmap: false }
}
```

O que o perfil controla:
- **Prompts** de roadmap, exercício, correção e cartões (trechos por perfil, montados numa função só).
- **Formatos de exercício** disponíveis e o formato sugerido.
- **Abas de resposta** e a **paleta do editor de diagrama**. A paleta deixa de ser só de sistemas: em humanidades vira mapa de conceitos (evento, pessoa, lugar, ideia, causa → efeito); em ciências, processos (estrutura, substância, etapa, condição).
- **Ferramentas** que aparecem: laboratórios só em tecnologia; linha do tempo em humanidades; voz e teclado japonês em idiomas.
- **Quantidade de cartões** por item.

O assunto pode ajustar o perfil em `subjects.prefs`, como já faz hoje.

### 4.2 Cartões: a peça que falta

Um **cartão** é uma pergunta pequena com resposta definida, revisada em segundos. Pertence a um ou mais itens do roadmap.

**Tipos:**

| Tipo | Exemplo | Correção |
|---|---|---|
| básico | "Ano da Restauração Meiji?" → 1868 | você mesmo (Errei / Difícil / Bom / Fácil) |
| invertido | 猫 ↔ gato | você mesmo |
| lacuna (cloze) | "O ___ é a 'usina' da célula" | comparação local; IA só se a resposta for livre |
| resposta digitada | leitura de 食べる → たべる | comparação local (romaji vira kana) |
| oclusão de imagem | esconder rótulos de um diagrama do coração | você mesmo |
| áudio | ouvir uma palavra ou frase e escrever | comparação local |
| kanji | significado, leituras, exemplos e escrita | você mesmo; escrita conferida pela IA (experimental) |
| ordem | ordenar 4 eventos | automática |

**Regra de ouro: revisar cartões não chama a IA.** A IA entra para **criar** cartões (a partir do item, do livro ou de uma nota) e, opcionalmente, para corrigir respostas livres com o modelo rápido (`modelTier: "quick"`). Assim, 100 cartões por dia não gastam o limite do plano.

**Algoritmo:** FSRS nos cartões, com a biblioteca `ts-fsrs` (MIT, tem build UMD que carrega do jsDelivr). Meta de retenção configurável (padrão 90%). Limites diários de cartões novos e de revisões por assunto.

**Como itens e cartões se combinam:**
- O **item** continua sendo a unidade do roadmap, do domínio e dos exercícios.
- O domínio do item passa a considerar **a retenção dos cartões dele** e **as notas dos exercícios**.
- Na fase *aprendendo*, o item libera seus cartões aos poucos. Quando vira *revisão*, o item continua recebendo exercícios de aplicação, mas com intervalos maiores, porque os cartões já cuidam da memória.

### 4.3 Sessão do dia

A "Sessão de hoje" passa a ter três blocos, intercalando assuntos:
1. **Revisão rápida:** cartões vencidos e novos, até o limite diário. Leva de 5 a 20 minutos.
2. **Prática:** 1 a 3 exercícios de itens vencidos ou em aprendizado. É o que existe hoje.
3. **Leitura** (opcional): um trecho de livro ou artigo da fila de leitura incremental.

### 4.4 Notas e base de conhecimento

Nova coleção `notes`: título, texto (Markdown), ligações `[[outra nota]]`, etiquetas, assunto opcional, fonte (livro, link, ideia própria) e próxima data de releitura.

O que a IA faz com notas:
- **Gerar cartões** de uma nota (você aprova ou edita antes de entrar na revisão).
- **Sugerir ligações** com notas existentes e apontar contradições.
- **Me pergunte sobre esta área:** exercício de elaboração com base num conjunto de notas.
- **Limpar** uma nota rascunho em nota permanente, sem mudar o sentido.

**Leitura incremental:** livros e artigos importados (os trechos de livro já existem em `chunks`) entram numa fila. Cada trecho volta em intervalos; você marca partes como nota ou cartão; trechos sem interesse vão se espaçando sozinhos.

A tela "Base" lista e busca notas, mostra ligações e o que veio de cada fonte. Uma base pode existir sem roadmap: um assunto do perfil `base` é só um agrupamento de notas.

---

## 5. Por área: o que implementar

### 5.1 Japonês (perfil `idioma`)

- **Roadmap por trilhas:** kana → kanji por frequência ou nível JLPT → vocabulário ligado aos kanji → gramática por nível → habilidades (ler, ouvir, falar, escrever). Itens de vocabulário e kanji podem ser **listas** que geram muitos cartões, sem virar 2.000 itens.
- **Exibição:** furigana com `<ruby>`, fonte japonesa (Noto Sans JP pelo Google Fonts, que o artefato permite) e opção de esconder o furigana conforme o nível.
- **Digitação:** o teclado japonês do sistema (IME) já funciona no navegador; como alternativa, digitar em romaji e converter para kana na página (biblioteca `wanakana`, MIT).
- **Ouvir:** o artefato tem a capacidade `tts` (voz do Claude), que aceita idioma por linha. Usos: ouvir palavras e frases dos cartões, exercícios de ditado e leitura em voz alta de textos graduados. **A verificar:** se `ja` aparece em `tts.languages()` na conta.
- **Falar:** o artefato tem a capacidade `dictation` (fala → texto, o mesmo serviço do ditado do claude.ai). Usos: ler uma frase em voz alta e comparar a transcrição com o texto, e responder oralmente a uma pergunta (a IA corrige o texto transcrito). É uma medida indireta: a transcrição confirma que foi entendido, não avalia o sotaque. **A verificar:** se `start({language:"ja"})` funciona. O microfone direto do navegador é bloqueado no artefato; o ditado é o caminho.
- **Exercícios com IA:** traduzir frases, produzir frases com uma estrutura gramatical, corrigir erros, ler um texto curto no nível do aluno e responder perguntas, e conversar com a IA em japonês com correção ao final.
- **Escrita de kanji (experimental):** desenhar o kanji num quadro na página e mandar a imagem para a IA conferir (`sample` aceita imagens se o artefato declarar `images: true`). Ordem dos traços: dados do KanjiVG (CC BY-SA), guardados como arquivo do próprio artefato, porque o artefato não pode buscar dados em outros sites.

### 5.2 História do Japão (perfil `humanidades`)

- **Itens com tipo e data:** evento (com data ou intervalo), pessoa, período, conceito, processo.
- **Linha do tempo:** tela que desenha os itens com data; exercício de ordenar eventos; cartões de "o que veio antes".
- **Exercícios de pensamento histórico:** explicar causas (imediatas e de longo prazo), comparar períodos (Edo × Meiji), continuidade e mudança, analisar uma fonte primária (a IA traz um trecho de documento e pergunta autor, contexto, intenção e confiabilidade) e escrever um argumento curto com evidências.
- **Correção por rubrica:** a correção recebe critérios de pensamento histórico (tese, evidência, contexto, causação), não "o código roda".
- **Mapa de conceitos** no editor de diagrama: pessoas, eventos e causas ligados por setas com rótulo.
- **Livros** funcionam como hoje (PDF e EPUB), servindo de fonte de cartões e de trechos para análise.

### 5.3 Biologia (perfil `ciencias`)

- **Imagens:** capacidade `assets` para guardar imagens enviadas (até 32 MiB por arquivo), com o id salvo no banco. Imagens de outros sites não carregam no artefato; o aluno envia o arquivo, ou a página extrai a imagem de uma página do PDF com pdf.js, que já é usado.
- **Oclusão de imagem:** editor para desenhar caixas sobre os rótulos de um diagrama; cada caixa vira um cartão.
- **Processos:** paleta de diagrama para processos (etapas, estruturas, substâncias, condições) e exercício de ordenar etapas.
- **Exercícios:** explicar um mecanismo, prever o que acontece se algo falhar ("e se a enzima X não funcionar?"), interpretar um gráfico ou tabela e resolver problemas de genética.
- **Dados e cálculos (opcional):** Python no navegador (Pyodide, permitido pelo artefato) para exercícios com dados.
- **IA olhando a imagem:** com `images: true`, o exercício pode mandar a imagem do aluno (um esquema desenhado ou uma foto do caderno) para a IA avaliar.

### 5.4 Base de conhecimento (perfil `base`)

Ver 4.4. Para quem usa Obsidian ou Markdown, vale importar uma pasta de notas `.md` (input de arquivos funciona no artefato) e exportar de volta com o botão de cópia ou com a capacidade `downloads`.

---

## 6. Mudanças técnicas

### 6.1 Dados (só adições; dados atuais continuam válidos)

| Coleção | Mudança |
|---|---|
| `subjects` | `kind` (perfil; padrão `tecnologia` para os existentes), `targetLang` (ex.: `ja`), `daily` (`{newCards, maxReviews}`), `retention` (meta do FSRS). |
| `items` | `itemKind` (evento, kanji, termo…), `date` / `dateEnd` (história), `cardCount`. |
| **`cards`** (nova) | `subject`, `items[]`, `type`, `front`, `back`, `extra` (`reading`, `example`, `assetId`, `boxes`, `audioText`), `source` (`ai` / `user` / `note` / `book`), estado FSRS (`due`, `stability`, `difficulty`, `reps`, `lapses`, `state`, `lastReview`), `suspended`, `leech`, `created`. |
| **`notes`** (nova) | `title`, `body`, `links[]`, `tags[]`, `subject?`, `sourceRef`, `readDue` (leitura incremental), `cards[]`. |
| `exercises` | Novos `formato` (os do perfil) e campos por tipo: `timeline` (eventos a ordenar), `fonte` (trecho de fonte primária), `assetId` (imagem), `audioText`. |

**Volume:** com milhares de cartões, a página **não pode** assinar a coleção inteira como faz com `items`. Os cartões devem ser buscados com consultas (`where('due','<=',hoje)`, `orderBy`, `limit`), que o banco do artefato suporta. Cada cartão é um documento pequeno, bem abaixo do limite de 256 KB.

### 6.2 Código

- **Dividir o `index.html`** (hoje com cerca de 253 KB) em arquivos: núcleo, perfis, cartões, notas, exercícios e editores. O artefato aceita vários arquivos publicados juntos. Sem isso, cada nova área deixa o arquivo maior e mais frágil.
- **Testes no repositório** (`npm test`) antes desta mudança grande: as simulações que já existem viram a rede de segurança.
- **Perfis como dados:** `PROFILES` e uma função `promptParts(kind, stage)` que monta os prompts de roadmap, exercício, correção e cartões.
- **Componentes novos:** revisão de cartões (atalhos de teclado 1–4 e espaço), editor de cartão, editor de oclusão, linha do tempo, editor de notas com `[[ligações]]` e ruby/furigana.
- **Capacidades a declarar** quando cada fase entrar: `tts`, `dictation`, `assets` e `sample.images`. A ordem é declarar primeiro e publicar o código depois.
- **Assistente:** está no limite de 16 ferramentas. As novas (`create_cards`, `search_notes`…) exigem juntar mais ferramentas ou escolher as ferramentas pelo perfil do assunto em contexto.

### 6.3 Custo de uso do plano

| Ação | Chama a IA? |
|---|---|
| Revisar cartão | Não (comparação local ou autoavaliação) |
| Criar cartões de um item ou nota | Sim, uma chamada para vários cartões |
| Corrigir resposta livre curta | Opcional, modelo rápido |
| Exercício (gerar + corrigir) | Sim, como hoje |
| Ouvir (tts) e falar (ditado) | Usa os serviços de voz do Claude, com limites próprios |

---

## 7. Fases de implementação

| Fase | Entrega | Valor | Esforço |
|---|---|---|---|
| **0. Base** | Testes no repo e divisão do `index.html` em arquivos | Segurança para o resto | Médio |
| **1. Perfis** | `kind` no assunto; prompts, formatos, paleta de diagrama e ferramentas por perfil; exercícios de humanidades e ciências | História e biologia já ficam usáveis com exercícios | Médio |
| **2. Cartões + FSRS** | Coleção `cards`, revisão rápida, geração de cartões pela IA (com aprovação), limites diários, sessão do dia em blocos | O maior salto: idiomas, história e biologia ganham memória de longo prazo | Alto |
| **3. Idiomas** | Furigana, entrada em kana, `tts` (ouvir e ditado), `dictation` (falar), exercícios de produção, leitura graduada | Japonês completo | Alto |
| **4. Imagens** | `assets`, imagens de PDF, oclusão, IA vendo imagens | Biologia e anatomia | Médio |
| **5. Notas** | Coleção `notes`, editor, ligações, notas → cartões, leitura incremental | Base de conhecimento | Alto |
| **6. Extras** | Linha do tempo interativa, escrita de kanji, Python no navegador, importar e exportar Markdown | Profundidade por área | Variável |

**Recomendação:** começar por **0 + 1** (rápido, sem mudança grande de dados) e em seguida a **2**, que é a base de quase tudo o que veio depois. Se o japonês for a prioridade, a fase 3 vem logo após a 2.

---

## 8. Riscos e o que verificar antes

1. **Voz em japonês:** conferir `tts.languages()` e um `dictation.start({language:"ja"})` reais na conta. O ditado só funciona na janela principal do app ou num navegador Chromium, e só para quem é da organização dona do artefato.
2. **Qualidade dos cartões gerados:** cartões ruins sabotam a repetição espaçada. Mitigação: seguir os princípios de bons cartões no prompt, aprovação antes de entrar na revisão, e editar ou suspender com um clique. Cartões que você erra muitas vezes ficam marcados para reescrever.
3. **Sobrecarga:** sem limite diário, o acúmulo vira abandono. Os limites precisam ser padrão, não opcionais.
4. **Desempenho do banco:** milhares de documentos exigem consultas paginadas e nada de assinatura global.
5. **Tamanho do código:** sem a fase 0, o arquivo único fica difícil de manter.
6. **Dados de kanji e dicionário:** KanjiVG (CC BY-SA) e JMdict/KANJIDIC (licença da EDRDG) exigem atribuição. Como o artefato não busca dados em outros sites, eles precisam ir como arquivos do próprio artefato. Alternativa: deixar a IA fornecer leituras e significados na criação do cartão.
7. **Migração:** só adições. Assuntos atuais viram `kind: "tecnologia"` e continuam como estão.

---

## Fontes

- Dunlosky et al. (2013), *Improving Students' Learning With Effective Learning Techniques*; Weinstein, Madan & Sumeracki (2018), *Teaching the science of learning*, Cognitive Research.
- Wozniak, *Effective learning: Twenty rules of formulating knowledge* (SuperMemo).
- Matuschak (2020), *How to write good prompts: using spaced repetition to create understanding* — https://andymatuschak.org/prompts/
- Documentação do Anki sobre SM-2 e FSRS — https://faqs.ankiweb.net/what-spaced-repetition-algorithm ; benchmark de algoritmos — https://expertium.github.io/Benchmark.html
- ts-fsrs (MIT) — https://github.com/open-spaced-repetition/ts-fsrs
- Tofugu, *Spaced Repetition and Japanese* — https://www.tofugu.com/japanese/spaced-repetition/
- Habilidades de pensamento histórico (AP Histories, American Historical Association) — https://www.historians.org/wp-content/uploads/2024/05/AP-Histories-Historical-Thinking-Skills.pdf
- Oclusão de imagem no Anki para anatomia (AMA) — https://www.ama-assn.org/medical-students/succeed-medical-school/what-anki
- RemNote, framework de conceitos e descritores — https://www.remnote.com/feature/concept-descriptor
- Leitura incremental — https://en.wikipedia.org/wiki/Incremental_reading
- KanjiVG — https://kanjivg.tagaini.net/files.html ; licença EDRDG — https://www.edrdg.org/edrdg/license.html
- Capacidades do artefato (`tts`, `dictation`, `assets`, `sample` com imagens, `db` com consultas) e restrições da página (CSP, microfone bloqueado), conferidas na documentação do servidor de artefatos em 8/12/2026.
