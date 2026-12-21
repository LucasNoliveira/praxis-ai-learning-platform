# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Versões em [SemVer](https://semver.org/lang/pt-BR/).

## [Não lançado]

### Adicionado
- **Assistente em página inteira.** O botão "Página inteira" no cabeçalho do assistente (na janela do Ctrl+K e na caixa de Hoje) abre `#assistente`: a conversa ocupa a tela toda, com todas as mensagens, o campo fixo embaixo e o que você estava escrevendo preservado. É a mesma conversa da janela; dali, Ctrl+K só leva o cursor ao campo. Sem conversa, a página mostra o que dá para pedir e as sugestões. No menu lateral, "Assistente" fica marcado enquanto você está nela, como as outras páginas.
- **Notas em páginas, como no Notion.** Notas virou um conjunto de páginas que podem ter outras páginas dentro. A visualização em lista, de antes, saiu; o que só ela fazia passou para as páginas (busca no texto, Transformar em item, Notion por nota).
  - **Páginas em cartões, sem barra lateral.** O início mostra Favoritos e as páginas de primeiro nível como cartões; dentro de uma página, a subpágina criada pelo botão da barra aparece como link no próprio texto; as que entraram de outro jeito (arrastadas ou movidas) aparecem como cartões no fim, em "Páginas dentro desta". "Editada em…" fica no pé da página. Caminho no topo (Notas / A / B) para subir de nível e "Buscar" com Ctrl+P para achar qualquer página pelo nome.
  - **Arrastar para mover:** soltar um cartão no meio de outro coloca dentro dele; na borda esquerda ou direita, reordena; numa parte do caminho, leva para aquele nível ("Notas" = primeiro nível). "Mover para…" no menu da página faz o mesmo sem arrastar.
  - **Fundo branco** na aba Páginas no modo claro, como no Notion.
  - **Buscar** (Ctrl+P) procura no título e no texto de todas as notas, com o trecho encontrado em destaque, e filtra por vínculo (assuntos, conceitos, exercícios, soltas, com a contagem) e por assunto.
  - No menu ··· da página: **Transformar em item do roadmap** e, com o Notion conectado, **Enviar para o Notion**, **Atualizar no Notion** ou **Atualizar do Notion** (a etiqueta com o link para o Notion aparece no topo da página). No menu do cartão: Transformar em item e Enviar/Atualizar no Notion.
  - **Menu ··· em cada cartão** (aparece ao passar o mouse ou ao chegar pelo Tab; no celular fica sempre visível): **Favoritar** ou **Tirar dos favoritos**, **Renomear** (o cartão vira um campo; Enter salva, Esc cancela), **Duplicar** (copia a página com todas as subpáginas, logo ao lado, com "(cópia)" no nome), **Mover para…** (janela com todas as páginas para escolher o destino; o "Mover para…" do menu da página usa a mesma janela) e **Apagar** (pede confirmação numa janela, com a contagem de subpáginas).
  - Apagar uma página não apaga mais imagens que outra página (uma cópia, por exemplo) ainda usa.
  - **Página aberta** com título grande e um editor que já mostra o texto formatado. A barra de formatação flutua perto do texto e só aparece quando você clica no texto ou seleciona algo; some ao sair do texto ou com Esc (no celular, fica presa no topo da tela enquanto você edita). Botões: texto, títulos 1 a 3, negrito, itálico, riscado, código, lista, lista numerada, checklist (clique na caixinha para marcar), citação, bloco de código, divisor, link, imagem e subpágina (cria a página e põe o link no texto). Tab e Shift+Tab mudam o nível na lista. Salva sozinho enquanto você escreve.
  - **Ícone por página:** "+ Adicionar ícone" acima do título (aparece ao passar o mouse) ou "Mudar ícone" no menu ··· do cartão abre o mesmo seletor dos assuntos (tecnologias e ícones gerais). O ícone aparece grande acima do título e no cartão, na busca, no "Mover para…" e nos links de subpágina. Clicar no ícone grande troca; "Tirar o ícone" volta ao padrão.
  - **Cor do texto e cor de fundo** pelo botão "A" da barra: 9 cores do Notion (cinza, marrom, laranja, amarelo, verde, azul, roxo, rosa, vermelho) mais "padrão" para tirar a cor. Funciona com o trecho selecionado e acompanha o tema claro e escuro.
  - **Anotar escolhe onde salvar:** o painel do botão Anotar ganhou "Salvar em". O padrão é "Notas (início)", onde a nota vira uma página no primeiro nível; dentro de uma página, ela já vem escolhida; fora, o campo lembra a última escolha. A lista tem busca e mostra as páginas em árvore. Não existe mais Caixa de entrada: as notas que estavam nela aparecem como páginas no início.
  - No celular, os cartões ficam em duas colunas e a barra de formatação vira uma linha que rola para o lado.
  - Colar texto de outro site mantém títulos, negrito, listas e links, e descarta cores e estilos. Colar ou arrastar uma imagem envia a imagem.
  - Apagar uma página apaga também as páginas dentro dela, depois de confirmar com a contagem.

### Alterado
- **Página do assunto: bloco "Agora" e progresso numa linha.** Logo abaixo do título, uma linha com a barra e "4 dominados · 2 aprendendo · 4 a começar" substitui os três cartões de números. Em seguida, o bloco **Agora** mostra a ação do momento: com exercício aberto, "Voltar ao exercício"; com revisões, "Revisar N itens" e "Continuar: …"; sem revisões, o próximo item; ou "Tudo em dia". Saiu o aviso "Há um exercício em andamento", e os botões Revisar e Continuar deixaram de ficar cinza no meio da página.
- **Roadmap em lista, na ordem.** Cada módulo virou uma lista numa coluna (antes, cartões em duas colunas). Módulos com tudo dominado começam fechados, com as revisões pendentes no cabeçalho; clicar no nome abre ou fecha, e a escolha fica até recarregar. O próximo item ganha fundo e a etiqueta "Próximo".
- **Página Assuntos reorganizada.** Busca no topo (nome, objetivo ou pasta; funciona também no celular), **Ordenar** por pasta, atividade recente ou "precisa de atenção" (revisões, depois parados, depois em andamento), pastas que fecham na setinha (com o total de revisões da pasta) e o botão **Cartões | Lista**. O cartão mostra "4 de 10 dominados", a última atividade, "Próximo: …" e as revisões do dia, no lugar da legenda de três números; ganha o selo "Em revisão" quando o roadmap está todo dominado e "Parado" depois de 14 dias sem atividade. A lista tem as colunas Assunto, Progresso, Revisar, Última vez e Próximo.
- **Markdown completo nas respostas do assistente:** blocos de código (com rolagem lateral), títulos, citações, tabelas, linhas divisórias, links (abrem em outra aba) e diagramas Mermaid, além de negrito, itálico, listas e `código`. Antes, blocos de código e títulos apareciam como texto cru.
- **O assistente explica no chat.** Perguntas como "o que é idempotência?" recebem a explicação na própria conversa (ideia central, um exemplo e o erro mais comum), e no fim o botão "Entender: …" para aprofundar em camadas, conferir o entendimento e guardar o conceito. Antes ele só mostrava o botão.
- Notas: o título "Notas" não aparece mais repetido na linha do Buscar; o Buscar (e o Importar do Notion) subiu para a linha do título. Dentro de uma página, o caminho "Notas / …" continua.
- **Entender virou Conceitos e abre nos seus conceitos.** O item do menu agora se chama **Conceitos** (em inglês, Concepts), porque a página mostra primeiro o que você já estudou; o verbo ficou nos botões ("+ Entender um conceito" e, no assistente, "Entender a fundo: …"). O endereço continua `#entender`. A página mostra primeiro "Para rever hoje" e a lista (busca, assunto e estado); o formulário de dúvida nova fica em "+ Novo conceito", numa página própria (`#entender/novo`), com o cursor já na pergunta. As abas "Novo conceito" e "Meus conceitos" saíram. Quem ainda não tem conceitos cai direto no formulário, e os atalhos de outras telas ("Me explica este item", "Não entendi o que anotei", Assistente) continuam abrindo o formulário preenchido.
- **Confirmação em janela.** Apagar ou descartar qualquer coisa (página, nota, assunto, item, pasta, livro de referência, exercício, diagrama, laboratório, evento da agenda, feedbacks do Entender), marcar um item como "Já sei" e trocar o texto pelo do Notion abrem uma janela que diz o que vai acontecer, com Cancelar e o botão da ação. Antes, o próprio botão virava "Confirmar: …" por 4 segundos. A janela abre com o foco em Cancelar; Esc ou clicar fora cancelam.
- **Cor dos ícones** de assuntos, pastas e páginas de notas: o seletor de ícone ganhou a linha "Cor do ícone" (automática ou 9 cores, ajustadas ao tema claro e escuro). A cor vale também para logos de tecnologia e, nos assuntos sem ícone, para o ponto colorido. "Automática" volta à cor de antes.
- O cartão Agenda, em Hoje, mostra o ícone do Google Agenda.
- Os botões do Notion (Importar do Notion, Enviar e Atualizar no Notion) usam o logotipo do Notion, que acompanha o tema claro ou escuro.
- **Barra lateral aguenta muitos assuntos.** No computador, só a lista de assuntos e pastas rola: o menu principal fica fixo em cima e "Exercício em andamento", idioma e tema ficam fixos embaixo (idioma e tema agora dividem uma linha). Sombras em cima e embaixo indicam quando há mais itens. Ao abrir um assunto que está fora da área visível, a lista rola até ele.
- **Filtro de assuntos e pastas** sempre visível no topo da lista. Busca pelo nome do assunto ou da pasta: se a pasta bate, mostra todos os assuntos dela; se só alguns assuntos batem, mostra a pasta aberta só com eles, mesmo que ela esteja fechada. Enter abre o primeiro resultado, Esc limpa. Arrastar para reordenar fica desligado enquanto filtra.
- **Notas ganharam área própria.** "Notas" agora é um item da barra lateral. No celular, a barra de baixo continua com 6 itens; as notas ficam a um toque pelo botão Anotar ("Todas as notas").
- **Entender com abas.** "Novo conceito" (formulário) e "Meus conceitos" (a lista com busca e filtros, que antes era a Biblioteca no pé da página). "Para rever hoje" aparece nas duas. A Biblioteca deixou de existir: conceitos ficam no Entender e notas em Notas.
- O assistente pode abrir Notas e Meus conceitos.
- A bolinha de "Exercício em andamento" agora pulsa, para chamar atenção de que há um exercício aberto. Quem pediu menos movimento no sistema vê a bolinha parada.

## [1.2.0] - 2026-12-18

### Adicionado
- **Tela cheia para diagramas, gráficos e imagens.** Clicar num diagrama, gráfico de função ou imagem (anexada à nota ou foto do Entender) abre em tela cheia, também pelo botão no canto. Zoom pela roda do mouse, pinça, botões + e − ou teclas + e −; arrastar move; duplo clique aproxima; "Ajustar" ou a tecla 0 encaixa na tela; Esc ou × fecha e devolve o foco.
- **Sessão guiada no Entender.** A explicação deixa de vir toda de uma vez e passa a ser uma sessão em 6 passos, baseada na auditoria do Entender: Tentar (pré-teste), Ideia central (núcleo e diagrama lado a lado, ponte e analogia), Por quê? (uma pergunta de uma linha antes de seguir, com a resposta-modelo depois), Exemplo (passos revelados aos poucos com pausas para prever o próximo, contraste conforme o tipo de conceito e "ideias que parecem certas" no formato refutação), Checagem (confiança de 1 a 5, depois 3 perguntas uma de cada vez — explicar, aplicar, caso de borda — com "Não sei" sem punição, a resposta-modelo após cada uma e a correção separando o que faltou mencionar de uma lacuna real) e Fechamento (calibração entre o que achou e o que mostrou, "Sua versão" reescrita pela IA a partir das próprias respostas, e "Na prática": onde usar no trabalho).
  - **Na prática:** cinco dias depois, Hoje pergunta "Usou no trabalho?" com Usei, Ainda não (pergunta de novo em 5 dias) e Não vou usar.
  - **Só a sessão guiada:** o formato antigo, que mostrava tudo de uma vez, saiu. Conceitos de antes da sessão guiada são convertidos automaticamente na primeira vez que são abertos: a IA reorganiza a explicação já salva em passos, sem mudar a ideia central. Se a conversão falhar, a explicação salva aparece com um botão "Tentar de novo".
  - **Dados só adicionados:** campos novos `guided` e `session` nos conceitos; `exp`, `check` e `attempts` continuam preenchidos. O estado antes desta mudança está na tag `entender-v1`.
- **Feedback nas explicações do Entender.** Embaixo de cada explicação, um cartão opcional "Como foi essa explicação?" com opções de um toque ("Ficou claro", "Longa demais" ou "Curta demais", "Técnica demais" ou "Superficial", "O exemplo ajudou", "Faltou exemplo prático", "A analogia ajudou" ou "A analogia confundiu", "Queria um diagrama") e um comentário livre. Opções opostas se excluem.
  - **Ajuste das próximas explicações:** os últimos 20 feedbacks, com os mais recentes pesando mais, viram um perfil de preferências que vai junto em toda explicação nova e nas perguntas sobre a explicação. Só entra no perfil o que se repete o bastante; um feedback isolado e contrário a outros mais antigos vence pelo peso da recência.
  - **Refazer esta explicação com esse feedback:** depois de enviar, um botão gera na hora uma nova versão aplicando o que você disse (aparece na conversa da explicação). O feedback pode ser editado.
  - **Seu estilo de explicação:** painel na tela inicial do Entender que mostra o que foi aprendido, permite escrever preferências próprias (também enviadas em toda explicação) e apagar os feedbacks.
- **Assuntos de exatas.** Um assunto conta como "exatas" quando você marca a opção nas preferências de exercício ou, por padrão, quando o nome ou o objetivo fala de matemática, cálculo, álgebra, geometria, física, química, estatística etc. O selo "exatas" aparece na linha de preferências. Assuntos de tecnologia continuam com exatamente os mesmos prompts.
- **Exercício do tipo "problema"** (só em assuntos de exatas): enunciado com dados concretos para resolver no papel, resolução de referência passo a passo e uma resposta final objetiva (número, expressão ou lista de valores).
  - **Referência conferida antes de aparecer:** a IA manda a resposta e, separado, um cálculo independente em sintaxe math.js (pode usar `integrate`, `diff_at`, `limit_at`). O praxis executa os dois com a math.js (carregada do CDN só quando precisa); se não baterem, a IA recebe o erro e refaz. Se a segunda tentativa também falhar, o exercício segue sem conferência automática.
  - **Campo "Resposta final"** no exercício, com prévia formatada. Aceita vírgula decimal, `√`, `π`, `²`, "x = 2 ou x = -3" e listas com `;`.
  - **Conferência por cálculo na correção:** números com tolerância pelo arredondamento que você usou (0,33 vale para 1/3), expressões comparadas em pontos aleatórios (x²+1 = 1+x²) e listas sem ordem. O resultado entra na correção como fato ("resposta errada não passa de 3") e aparece no resultado como "confere com a referência" ou "não confere", com a referência.
  - Funções que permitiriam escapar da calculadora (`import`, `evaluate`, `parse` etc.) ficam desligadas dentro das expressões.
- **Gráficos de funções.** Um bloco ```grafico com linhas `f(x) = expressão`, e opcionalmente `x: min, max`, `y: min, max`, `ponto: (a, b) rótulo` e `area: f, a, b`, vira um gráfico SVG com eixos, grade, legenda, pontos e área sombreada. Funciona em notas, explicações do Entender, assistente e enunciados de exercício. Escala automática e assíntotas (1/x) sem traço falso. O Entender passa a incluir gráfico quando o conceito envolve funções.
- **Fórmulas matemáticas (KaTeX).** Trechos em LaTeX entre `$...$` (no texto) ou `$$...$$` / `\[...\]` (destacados) aparecem formatados em toda a plataforma: enunciados, correções, resposta sugerida, explicações do Entender, assistente e notas. A KaTeX carrega do mesmo CDN da Mermaid, só quando aparece uma fórmula. Blocos de código e campos de texto não são tocados, e valores como "R$ 50" ou `$HOME` continuam como texto.
  - Todo pedido à IA ganhou uma regra curta: fórmulas em LaTeX com esses delimitadores e barra invertida escapada no JSON. Se a barra vier sem escape (`\frac` virando caractere de controle), o praxis conserta os comandos mais comuns ao ler a resposta.
  - Na resposta em texto do exercício, uma prévia mostra as fórmulas formatadas enquanto você digita.
- **Resposta com foto da resolução.** No exercício, o botão "Foto da resolução" (até 4 fotos) manda a foto do papel para a IA, que transcreve a resolução na resposta em LaTeX, sem corrigir nem completar. A correção recebe também as fotos e, se a transcrição divergir da foto, vale a foto. As fotos ficam no armazenamento do artefato e aparecem no resultado.
- **Correção passo a passo.** O pedido de correção agora manda conferir cada passo de resoluções com contas ou demonstração, apontar no feedback o primeiro passo errado e refazer as contas antes de julgar.

### Alterado
- Transcrição de foto nas notas passa a escrever fórmulas em LaTeX.
- Listas numeradas: uma lista depois de um parágrafo volta a contar do 1 (antes continuava a numeração da lista anterior).
- **Integração com o Notion** (conector Notion da conta do Claude; ferramentas `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`):
  - **Importar:** botão "Importar do Notion" nas notas do assunto, na lista de notas e na biblioteca. Busca páginas pelo título ou conteúdo, mostra uma prévia já convertida para markdown (títulos viram negrito, tabelas viram listas, bases de dados e arquivos viram uma menção) e importa como nota ligada ao assunto ou item que você escolher; o praxis sugere o vínculo pelo nome. Importar de novo a mesma página atualiza a nota existente.
  - **Atualizar do Notion:** no menu de uma nota importada, troca o texto pela versão atual da página (com confirmação).
  - **Enviar para o Notion:** no menu de qualquer nota e no topo de um conceito do Entender. Cria uma página como rascunho privado ou dentro de uma página que você escolher (a escolha fica salva). Depois do primeiro envio, o botão vira "Atualizar no Notion" e substitui o conteúdo da página.
  - Nota ligada ao Notion mostra o selo "do Notion ↗" ou "enviada ao Notion ↗" com o link.
- **Integração com o Google Agenda** (conector Google Calendar; ferramentas `list_events`, `create_event`, `delete_event`):
  - **Planejar na agenda** (cartão "Agenda" no Hoje): lê os próximos 7 dias, soma o que vence em cada dia (revisões, itens para fixar, conceitos para rever e até 3 itens novos por dia, configurável) e sugere um bloco no primeiro horário livre dentro da sua janela de estudo (padrão 19:00–22:00). Dias sem horário livre ou já com bloco do praxis aparecem riscados. Você ajusta horário, duração e quais dias, e só então os eventos são criados.
  - Os eventos têm o título "📚 praxis · assuntos" e a lista do que estudar na descrição. Blocos já criados podem ser removidos pela mesma tela (com confirmação).
  - Depois do primeiro uso, o cartão do Hoje mostra o bloco de hoje e quanto tempo livre sobra na janela de estudo.
- **Imagens nas notas.** No painel de nota dá para anexar até 8 imagens: botão "Adicionar imagem", arrastar e soltar, ou colar com Ctrl+V (prints). Fotos grandes são reduzidas para no máximo 2.000 px antes de subir. As imagens aparecem como miniaturas no cartão da nota e abrem em tela cheia ao clicar.
  - **Transcrever caderno:** cada imagem tem o botão "Transcrever"; a IA lê a foto (caderno manuscrito, quadro, slide) e acrescenta o conteúdo ao texto da nota em markdown, preservando listas, código e diagramas (viram mermaid quando dá) e marcando trechos ilegíveis como `[ilegível]`. O texto fica para você revisar antes de salvar; a foto pode ser mantida ou removida.
  - "Revisar com IA" também olha as imagens da nota; no contexto dos exercícios a nota aparece com a marca `[imagem]`.
  - Imagens ficam no armazenamento de arquivos do artefato (capacidade `assets`); remover uma imagem de uma nota, ou apagar a nota, apaga o arquivo.
- **Notas.** Anotações com as suas palavras, ligadas ao que você está estudando:
  - **Captura em qualquer tela:** botão "Anotar" (ou Alt+N) abre um painel que já liga a nota ao contexto (assunto, item, conceito ou exercício e seus itens); dá para remover o vínculo, ditar por voz e salvar com Ctrl+Enter. No menu de cada item: "Anotar sobre este item" e "Ver notas".
  - **No contexto:** seção "Suas notas" no conceito; contador de notas no card do item; aba Notas no assunto (gerais e por item); aba Notas na biblioteca da tela Entender, com busca e filtro por assunto.
  - **A IA usa as notas:** ao explicar um conceito, gerar um exercício (pode montar o exercício para expor uma ideia errada da nota) e corrigir (aponta quando o erro vem de algo anotado errado).
  - **Revisar com IA:** confere a nota sem reescrever: o que está certo, impreciso ou faltando. A revisão fica marcada como antiga se você editar a nota.
  - **No exercício:** painel "Suas notas" dos itens, fechado por padrão para você tentar sem olhar. **Depois da correção:** "Suas notas sobre estes itens" para reler logo após tentar lembrar, e "Anotar o que aprendi".
  - **Transformar:** "Não entendi o que anotei" abre a tela Entender com a nota como trecho; "Transformar em item do roadmap" cria o item e liga a nota a ele.
- Entender um conceito, segunda leva:
  - **Prever antes de ler:** opção (ligada por padrão, lembrada entre sessões) de tentar explicar antes de ver a explicação. A IA parte da tentativa e mostra "Sobre sua tentativa": o que estava certo e qual ideia errada a explicação corrige.
  - **Lacunas viram próximos passos:** cada "ainda falta entender" da checagem vira um botão que gera uma explicação curta e focada, ligada ao conceito de origem (navegação "Lacuna de…" e "Lacunas exploradas"). O encaminhamento prefere guardar a lacuna junto do item do conceito maior.
  - **Fontes:** escolher um livro já importado e o capítulo (usa o texto do capítulo, até 12 mil caracteres); buscar o conteúdo de um link de documentação ou artigo pelo Exa (`web_fetch_exa`); anexar foto de página, slide ou print (a IA lê a imagem e guarda o trecho transcrito).
  - **Biblioteca de conceitos:** todos os conceitos com busca, filtro por estado (para rever, guardados, avulsos, sem destino) e por assunto, nota da checagem e paginação de 20 em 20.
  - **Voz:** "Ouvir explicação" lê a explicação em voz alta; microfone para ditar a pergunta, a tentativa e a resposta da checagem.
- "Entender" na barra lateral (e na barra inferior do celular), logo abaixo de Hoje. Em telas de até 420 px os rótulos da barra inferior ficam menores e cortam com reticências para caber os seis itens.
- **Entender um conceito** (`#entender`): você traz o que quer entender, onde travou, de onde veio (livro, documentação, vídeo…) e, se quiser, cola o trecho. A IA explica em camadas: ideia central, ponte com o que você já domina, analogia, exemplo resolvido, armadilhas e diagrama. Botões "Mais simples", "Mais técnico", "Outro exemplo" e "Por quê?", e perguntas livres. Uma pergunta de checagem ("agora com suas palavras") é corrigida de 0 a 5. Depois a IA propõe onde guardar: ligar a um item existente, criar item ou módulo num assunto, criar um assunto novo (vazio, com opção de gerar o roadmap) ou guardar avulso com revisão leve; nada é criado sem confirmação. Itens ligados passam a "aprendendo" e ganham "Ver explicação salva". Conceitos avulsos voltam em Hoje para responder de memória antes de reler. Entradas: botão em Hoje, "Me explica este item" no menu do item e o assistente (open_page `entender`).
- Histórico refeito: lista única do mais recente para o mais antigo, agrupada por dia (Hoje, Ontem…), com nota em selo ("/5"), notas por item em etiquetas, busca (título, item, enunciado), filtros por resultado (Errei, Parcial, Acertei) e tipo (Aprendizado, Revisão, Reaprendizado), resumo do filtro (quantidade, média, tempo de prática), paginação de 30 em 30 e detalhe que abre em largura total com sua resposta e a resposta sugerida lado a lado, correção formatada e ações (abrir assunto, perguntar ao assistente). Corrige a ordem (antes vinha do mais antigo) e o layout em três colunas que quebrava ao expandir.
- Voz no assistente: botão de microfone que transcreve a fala no campo (Ctrl+M), modo "Conversa por voz" (a mensagem é enviada quando você para de falar e a resposta é lida em voz alta, em frases curtas) e botão "Ouvir" em cada resposta. Usa as capacidades `dictation` e `tts` do artefato; some quando a visualização não oferece (Safari, Firefox, apps de celular).
- Heatmap de estudos no estilo do GitHub ("Atividade"): um quadrado por dia do último ano, com cor pela quantidade de exercícios corrigidos. Mostra sequência atual, maior sequência e dias ativos. Fica em Hoje e em Histórico (respeita o filtro de assunto); passar o mouse mostra exercícios e minutos do dia, e clicar num dia filtra o Histórico por ele.
- **Assunto vazio**: no formulário de novo assunto, escolha "Começar vazio" em vez de "Gerar com a IA agora". Nome, objetivo (opcional nesse caso), nível, como quer os exercícios e pasta continuam valendo para a IA. O assunto abre com "Roadmap vazio" e três caminhos: adicionar um item à mão, "Expandir com IA" (descrevendo o que você acabou de ver, numa página, vídeo ou aula) ou "Gerar roadmap completo" quando quiser.
- **Pastas** para agrupar assuntos, com ícone (os mesmos ícones gerais e logos de tecnologia dos assuntos).
  - Página Assuntos organizada por pasta, com "Sem pasta" no fim. "Nova pasta" no topo; cada pasta tem menu ··· para renomear, trocar o ícone, criar um assunto já dentro dela e apagar (os assuntos vão para "Sem pasta"; nenhum é apagado). Clicar no ícone da pasta também troca o ícone.
  - Mover assuntos: arrastando o cartão para outra pasta, ou pelo menu ··· do assunto ("Mover para pasta", com "Nova pasta…"). No formulário de novo assunto dá para escolher a pasta.
  - **Arrastar na barra lateral**, pela alça de pontinhos que aparece ao passar o mouse no assunto (só ela mostra a mãozinha; clicar no resto da linha abre o assunto; os cartões da página Assuntos têm a mesma alça): solte um assunto acima ou abaixo de outro para reordenar (vale dentro da pasta e fora dela); solte sobre a pasta para mover para dentro; solte no fim da lista para tirar da pasta; solte **em cima de outro assunto** para criar uma pasta com os dois, já com o nome selecionado para você digitar (Enter salva, Esc mantém "Nova pasta"). A mesma ordem vale na página Assuntos.
  - Barra lateral com as pastas abrindo e fechando (a escolha fica salva); a pasta do assunto aberto abre sozinha. Recolhida, cada pasta aparece como um ícone destacado.
  - A migalha do assunto mostra a pasta ("Assuntos / Backend / Docker"). O assistente lista a pasta de cada assunto e move assuntos entre pastas (cria a pasta se não existir).
- **Português ou inglês**: seletor PT | EN no rodapé da barra lateral. Troca toda a interface (menus, botões, mensagens, ajuda, datas e números) e faz a IA escrever em inglês o que ela gera dali em diante: exercícios, correções, roadmaps, projetos e respostas do assistente. A escolha fica salva neste navegador e no banco, e vale nos outros aparelhos. O conteúdo que você já criou (nomes de assuntos e itens, objetivos) não é traduzido.
- **Ícones nos assuntos** (desenhados em traço, no estilo da barra lateral; sem emojis): 46 ícones para tecnologia (banco de dados, container, pipeline, Git, arquitetura, rede, segurança…) e outras áreas (química, física, biologia, música, idiomas, história, teologia, mecânica…). O ícone aparece na cor do assunto, no lugar do ponto colorido: barra lateral (também recolhida), Hoje, Assuntos, Projetos e etiquetas.
  - Para escolher, clique no quadrado ao lado do nome do assunto: abre um seletor com busca ("banco", "música", "segurança"), o ícone sugerido para o assunto marcado, e a opção de voltar ao ponto colorido. Funciona por teclado (Enter escolhe o primeiro resultado, Esc fecha).
  - **Logos de tecnologia**: aba "Tecnologias" no seletor, com 140 logos em quatro grupos (linguagens; frameworks e bibliotecas; dados e IA; infra e ferramentas), nas cores das marcas. Vêm do [Simple Icons](https://simpleicons.org) (CC0), embutidos na página. Marcas que pediram para sair do Simple Icons (C#, PowerShell, AWS, Azure, OpenAI, Heroku, dbt, Playwright) não têm logo; para elas, use um ícone geral. Logos muito escuros ou muito claros usam a cor do texto, para aparecer nos dois temas.
  - Assuntos novos já nascem com um ícone sugerido pelo nome e pelo objetivo. O assistente também troca o ícone ("coloca um ícone de banco de dados em SQL").
- **Página Projetos reorganizada**: a lista de projetos vem primeiro; o gerador fica atrás do botão "Novo projeto integrador" (aberto sozinho só quando ainda não há projetos). Prioridades e limitações, depois de preenchidas, aparecem como um resumo com "Editar", em vez de duas caixas de texto grandes toda vez. Depois de sugerir, o painel fecha e um aviso diz quantos projetos novos chegaram. Sem projetos no filtro escolhido, uma linha discreta substitui o cartão vazio.
- **Fixar no mesmo dia** (*successive relearning*): quando você erra um item numa revisão (nota 0–2), ele volta no fim da fila de hoje numa **variação curta** (3 a 5 min), num cenário diferente e mirando o ponto fraco que a correção apontou, até você acertar uma vez, no máximo 3 tentativas.
  - Na tela de resultado, o cartão "Vamos fixar … hoje" explica o ciclo, com "Tentar agora mesmo" (quando ainda há outras revisões) e "Deixar para amanhã". Com nota 3, a oferta é opcional: "Reforçar hoje".
  - A fila de Hoje mostra o item depois das revisões ("errou hoje, tentativa 2 de 3"), e o roadmap marca "Fixar hoje".
  - A nota que vale para o espaçamento é a da primeira tentativa. Acertar a variação não aumenta o intervalo: o item volta amanhã para confirmar.
  - Se a 3ª tentativa também falhar, a plataforma para e sugere "Voltar a aprender": o item volta ao modo aprendizado, com exercícios progressivos.
- No modo aprendizado, o resultado mostra a evolução do domínio do item ("Domínio 40% → 65%").
- **Barra lateral recolhível** (computador): o botão ao lado do logo, ou Ctrl+\\, recolhe a barra para uma coluna de ícones. Os assuntos viram pontos coloridos com o número de revisões, e o nome aparece ao passar o mouse. A escolha fica salva neste navegador.
- **Projetos, ajustes de UI/UX**:
  - O filtro de status e o tamanho viraram controles segmentados (escolha única), separados visualmente dos botões de ação.
  - A escolha de assuntos mostra um check e o contador "3 de 3", em vez de parecer um botão principal.
  - Prioridades e limitações confirmam "Salvo" ao sair do campo.
  - O botão "Sugerir projetos" diz por que está desabilitado; enquanto a IA trabalha, aparece um esqueleto de cartão e "Leva uns 30 segundos".
  - No cartão aberto, as etapas vêm logo depois do que o projeto fortalece; entregáveis, stack, critérios e desafios ficam numa grade; em projeto ainda sugerido, "Pedir revisão" fica recolhido; "Pratica" some no integrador aberto, porque repetiria "fortalece" e "base".
- **Projetos globais** (nova aba "Projetos" na barra lateral): a IA cruza todos os seus assuntos e sugere **projetos integradores** que atacam seus pontos fracos usando os fortes como base (ex.: fraco em CI/CD e arquitetura, forte em Docker → um projeto em que o Docker sustenta e a energia vai para o pipeline e o desenho).
  - **Seu mapa**: para cada assunto, domínio, nota média recente, nível (forte, em construção, fraco, não começado), pontos fortes e fracos, calculados pelas notas, falhas e facilidade de cada item. É exatamente o que a IA recebe. A "Leitura da IA" resume o que ela viu e o que priorizar.
  - Você escolhe os assuntos, escreve as **prioridades** e as **limitações** (tempo, máquina, custo), que ficam salvas para as próximas sugestões, e o tamanho (variados, fim de semana, algumas semanas, portfólio).
  - Cada projeto mostra os assuntos que junta, "O que este projeto fortalece" (cada ponto fraco e o que o projeto exige dele) e "Usa como base". As etapas dão mais apoio onde você é fraco. A revisão da IA comenta o progresso nesses pontos fracos.
  - A aba reúne também os projetos de cada assunto; a aba Projetos do assunto mostra os integradores que o incluem. O assistente sugere e lista projetos globais (ferramenta `projects` sem assunto).
- **Expandir com IA** (botão no roadmap do assunto): você escolhe a direção (um tema específico, aprofundar, ampliar ou preencher lacunas) e, se quiser, descreve o que quer acrescentar ("otimização de queries"). A IA analisa o roadmap inteiro, o que você domina e seus pontos fracos, e devolve uma proposta: cada item com descrição, o motivo e de quais itens ele depende (novos ou existentes). Você marca o que entra; itens repetidos são descartados. Os itens adicionados aparecem marcados como "sugerido pela IA", com o motivo, até você começar a estudá-los.
  - O assistente usa o mesmo fluxo: ao pedir "quero aprender otimização de queries", ele mostra o botão "Ver proposta", que abre a proposta para você escolher.
- A plataforma agora se chama **praxis** (do grego *práxis*, a prática), sempre em minúsculas: na barra lateral e no título da página.
- Logo da praxis na barra lateral: o "p" desenhado como um ciclo que volta ao começo, nas cores da plataforma. Arquivo em `assets/logo-mark.svg`.
- Seletor de tema no rodapé da barra lateral, com ícones: Automático (segue o tema do Claude), Claro ou Escuro. A escolha fica salva neste navegador e vale mesmo quando o Claude troca de tema.
- **Novo visual** ("estúdio calmo"): fundo claro neutro, verde-petróleo para ação, âmbar só para o que está vencendo, títulos em Space Grotesk. Funciona no tema claro e no escuro.
  - Navegação numa **barra lateral** com Hoje, Assuntos, Histórico, Assistente e a lista dos seus assuntos com as revisões de cada um; no celular ela vira uma barra embaixo.
  - **Hoje** reorganizado: cartão "Sessão de hoje" com o progresso do dia e um botão para começar, fila do dia com prazos, previsão de revisões dos próximos 7 dias e progresso por assunto.
  - **Roadmap** do assunto em cartões por módulo.
  - **Exercício**: enunciado e resposta na coluna principal e a IA do exercício fixa à direita.
- **Assistente de IA**: caixa na tela Hoje e janela flutuante em qualquer tela (botão "Assistente" ou Ctrl+K). Você escreve o pedido ("quero estudar arquitetura de software com exercícios práticos de projetar sistemas") e a IA executa usando as ferramentas da plataforma: listar e detalhar assuntos, criar assunto com roadmap, ajustar objetivo e preferências, acrescentar itens, ver o que vence hoje, iniciar exercício, buscar materiais, analisar progresso, abrir páginas e pedir um livro. Mostra os passos ao vivo, tem botão Parar e termina com botões de atalho. Não apaga nada.
- **Projetos por assunto** (aba "Projetos"): a IA recomenda 3 projetos práticos (pequeno, médio e de portfólio) com base no objetivo, no roadmap, no que você já domina, nos pontos fracos recentes, nas preferências e nos livros do assunto, com um campo opcional "o que você quer construir". Cada projeto traz por que combina com você, itens do roadmap que pratica, entregáveis, etapas, stack sugerida, critérios de qualidade e desafios extras.
- Projetos têm status (sugerido, em andamento, concluído, descartado), etapas para marcar e **revisão da IA**: cole o que fez (texto, código, decisões, diagramas Mermaid) e a IA dá feedback, próximos passos e marca as etapas que o envio mostra como feitas.
- "Projetos em andamento" na tela Hoje, com a próxima etapa. O assistente ganhou as ferramentas suggest_projects e list_projects.
- **IA dentro do assunto**: barra "Peça algo à IA sobre…" na página do assunto, com sugestões ("deixe os exercícios mais práticos", "onde eu mais erro", "exercício estilo entrevista", "o que falta no roadmap"). Abre o assistente já no contexto do assunto.
- Novas ferramentas do assistente: editar itens (nome, descrição, módulo), reagendar revisões, ler o histórico de exercícios, ler o trecho do livro ligado a um item para explicar o conceito, e pedidos pontuais para o próximo exercício (ex.: "estilo entrevista") sem mudar as preferências. Ao acrescentar uma preferência, o assistente mantém as que já existiam.
- Mudanças que mexem no progresso (remover itens, marcar como já sabido, recomeçar itens) chegam como proposta com botão "Confirmar"; nada é aplicado sem o seu clique.
- **Laboratórios** (aba "Laboratórios" no assunto e "Criar laboratório deste item" no menu do item): a IA monta um projeto de verdade na pasta `C:\projects\personal\playground` do seu computador para você usar suas ferramentas (Docker, IDE, testes). Formatos: experimento (viver o problema que o conceito resolve, lado a lado com a solução), mini-projeto guiado (você implementa 1 ou 2 arquivos e os testes dizem quando terminou), refatoração de legado (código realista com testes de proteção e metas) ou livre. Inclui um roteiro `LAB.md`, comandos para preparar, rodar e testar, e lista de arquivos com o papel de cada um.
  - "Entregar para revisão": a IA lê os arquivos da pasta (até 40, ignorando node_modules, .git e afins) mais suas anotações (saída de testes, medições) e corrige como um exercício, atualizando o progresso dos itens. Em mini-projetos, uma solução de referência fica guardada só para a revisão.
  - A permissão para gravar na pasta é pedida antes de a IA gerar qualquer coisa. Se a gravação falhar depois, o laboratório gerado fica guardado e o card mostra "Tentar gravar de novo", sem gerar tudo outra vez.
  - Os laboratórios vão sempre para `C:\projects\personal\playground`. Antes de gravar ou ler, a página confere se o servidor playground está liberado para essa pasta. Se o Claude Desktop tiver trocado a pasta do servidor (isso acontece quando uma conversa com outras pastas conectadas fica ativa), ela avisa e não grava em outro lugar. Antes, ela usava a primeira pasta que o servidor informasse. As mensagens de erro dizem em que etapa a gravação parou.
  - O Claude Desktop pede uma confirmação para cada gravação. Se uma delas não passar, "Continuar gravando" segue de onde parou: confere o que já está na pasta, não regrava arquivos prontos e cria só as pastas que faltam.
  - Quando uma confirmação volta cancelada, a página espera alguns segundos e tenta de novo sozinha (até 3 vezes por arquivo), sem precisar clicar.
  - Precisa do servidor local `playground` no Claude Desktop (passo a passo e configuração para copiar na própria aba). O assistente ganhou a ferramenta create_lab.
- **Formatos de resposta em abas**: Texto, Código e Diagrama, que podem ser usados juntos (o envio junta tudo). A aba inicial segue o formato que a IA sugere para o exercício.
  - **Código**: editor com destaque de sintaxe, números de linha e fechamento de parênteses (CodeMirror), com seletor de linguagem: SQL, JavaScript, TypeScript, Python, Java, C#, Kotlin, C/C++, Go, Rust, Ruby, Shell, YAML, Dockerfile, HTML/XML, CSS ou texto puro. Em exercícios de SQL, "Executar query" (e Ctrl+Enter) roda o código.
  - **Diagrama**: editor visual para desenhar: blocos de serviço, banco de dados, fila, cache, usuário, sistema externo e nota; arrastar para posicionar; nomear blocos e setas; conectar origem e destino; seta tracejada para comunicação assíncrona; apagar e limpar. A correção recebe o diagrama como componentes e conexões, e ele aparece desenhado no resultado e no histórico.
  - O rascunho das três abas é salvo e volta quando você sai e entra no exercício.
- A IA do exercício enxerga as três partes e, a pedido, pode escrever na aba de texto ou de código e desenhar o diagrama (conta na nota).
- **IA do exercício**: uma conversa ao lado do enunciado, que enxerga o seu rascunho e pode agir sobre o exercício: dar dica, explicar o conceito, revisar o rascunho sem entregar a resposta, reescrever o enunciado (mais claro, mais difícil, outro cenário), trocar por outro exercício, rodar queries nas tabelas do exercício, ler o livro ligado e, só a pedido explícito, mostrar a solução ou escrever na sua resposta. A conversa fica salva no exercício.
- Impacto na nota: na revisão, dica e "IA escreveu na resposta" tiram 1 ponto de uma nota 4 ou 5; ver a solução limita a nota a 2. No aprendizado, ver a solução ou ter a resposta escrita pela IA impede marcar o item como dominado naquele exercício. A correção é informada de tudo isso e de reescritas do enunciado.
- **Dúvida sobre a correção**: depois do resultado, pergunte por que algo está errado ou peça outro exemplo; as respostas ficam salvas no exercício.
- **Preferências de exercício por assunto** ("Exercícios: …" na página do assunto, editável, e campo opcional ao criar o assunto). Valem para toda geração e correção daquele assunto e influenciam o roadmap.
- **Diagramas Mermaid**: blocos ```mermaid na resposta viram desenho ao vivo enquanto você escreve (botão "Inserir diagrama" com um modelo). A IA pede diagramas em exercícios de arquitetura, fluxos e modelagem, avalia a estrutura deles na correção e pode incluir diagrama na resposta sugerida. Diagramas também aparecem no resultado.

### Alterado
- **Assistente revisado**:
  - O texto da resposta ao vivo ficava quase invisível (branco sobre fundo claro); agora aparece normal.
  - O botão de fechar (agora um X) não fica mais em cima de "Nova conversa".
  - Negrito, itálico, listas e código nas respostas aparecem formatados, não com os símbolos.
  - O título mostra o assunto aberto ("Assistente · Docker"), e as sugestões se adaptam a ele e aos seus assuntos.
  - Os passos aparecem ao vivo durante a execução e, no fim, ficam recolhidos em "N passos" acima da resposta; passos internos não aparecem.
  - Depois de um erro, "Tentar de novo" reenvia o pedido; a mensagem é amigável e o detalhe técnico fica recolhido.
  - Tab não sai mais da janela, Esc e o X devolvem o foco ao botão que abriu, e a página de fundo não rola com o assistente aberto.
  - No celular, o assistente ocupa a tela inteira, com o campo de texto embaixo.
  - A caixa de texto cresce conforme você escreve.
- O assistente parou de falhar com "invalid_request": ele oferecia 19 ferramentas ao Claude, que aceita no máximo 16. Ferramentas parecidas foram juntadas (o que vence hoje entra em list_subjects; sugerir e listar projetos viram projects; pedir um livro entra em open_page), sem perder nenhuma função, e a página respeita o limite que o Claude informar. A mensagem de erro agora mostra o detalhe.
- O botão "Inserir diagrama" (Mermaid) saiu: diagramas agora são desenhados na aba Diagrama. Blocos ```mermaid no texto continuam virando desenho.
- Criar assunto por objetivo usa a mesma rotina do assistente.

### Corrigido
- Botões de "Ainda falta entender" no Entender: textos longos agora quebram linha dentro do botão em vez de vazar pela borda.
- Hoje, no celular: o botão "Abrir" de "Projetos em andamento" não é mais espremido pelo texto ao lado.
- Voltar para "Entender" depois de abrir um conceito mostrava o formulário preenchido com a pergunta anterior.
- O item ativo da navegação principal não ficava destacado: o atributo `aria-current` era criado sem o valor `page` que o estilo espera.
- Menus "···" em telas menores: o menu do assunto abria para fora da tela (à esquerda) em larguras até 1024 px; o menu da pasta no fim da página ficava cortado embaixo ou atrás do botão "Exercício em andamento"; o menu do exercício ficava atrás do rodapé. Agora o menu escolhe o lado e abre para cima quando falta espaço, com rolagem própria; no celular (até 640 px) vira uma folha que sobe de baixo, com fundo escurecido e itens de 48 px. Também ganharam navegação por setas, Home/End, Esc devolvendo o foco e foco visível.

## [1.1.0] - 2026-12-04

### Adicionado
- Criar assunto a partir de um livro em PDF (com texto selecionável) ou EPUB. A página lê o arquivo no navegador, divide pelo sumário (ou em blocos de 20 páginas, se não houver sumário), a IA resume cada parte e monta o roadmap ligado aos capítulos e páginas de origem.
- Escolha de capítulos na importação: um, vários ou todos (botões Todos/Nenhum, com estimativa de páginas, chamadas e tempo).
- "Adicionar capítulos" na página do assunto: reenvie o livro e importe os próximos capítulos; os já importados aparecem marcados. A IA cria só os itens novos, que podem depender dos itens existentes. Também aceita outro livro como material complementar.
- **Livros de referência** em qualquer assunto (inclusive os criados por objetivo): o livro vira material de apoio, o roadmap não muda. A IA liga cada item a até 2 capítulos relevantes e os exercícios usam esses trechos como contexto, boas práticas e exemplos, sem perder o foco do item. A IA também pode sugerir até 8 itens novos que o livro cobre e que fazem sentido para o objetivo, marcados como "sugerido pelo livro" e com o motivo.
- Seção "Livros de referência" na página do assunto, com o que cada livro apoia e a opção de remover o livro (apaga os trechos e desfaz as ligações).
- **Materiais recomendados** por assunto, na nova aba "Materiais": a página busca na web pelo conector Exa (documentação oficial, artigos, vídeos, livros bem avaliados, cursos e prática interativa), e a IA escolhe os melhores e explica por que cada um vale a pena e em quais itens ajuda. Só entram links que apareceram na busca. Sem o Exa, a IA sugere materiais consagrados sem link direto (marcados como "sugestão sem busca", com links de pesquisa).
- Cada material pode ser salvo, marcado como visto ou descartado (descartados não voltam em novas buscas). Em livros, há o atalho "Já tenho este livro: usar como referência".
- "Materiais sobre este item" no menu de cada item, e a sugestão "Quer reforçar…?" na tela de resultado quando a nota de um item fica em 3 ou menos.
- Página do assunto organizada em abas: Roadmap, Materiais e Livros de referência.
- Importação retomável: se parar (limite de uso, aba fechada), continua de onde estava pela página do assunto.
- Campo "Foco" opcional ao importar um livro.
- Exercícios e correções de itens vindos de livro usam trechos do próprio capítulo; o exercício mostra "Baseado em: livro, capítulo, páginas".
- Cada item mostra a fonte (capítulo e páginas).

### Alterado
- Apagar um assunto também apaga os capítulos do livro salvos no banco.

## [1.0.0] - 2026-12-04

Primeira versão versionada.

### Adicionado
- Telas separadas com navegação no topo: Hoje, Assuntos, página do assunto e Histórico.
- Exercício em modo foco, em tela cheia, com botão "Sair" que salva o rascunho e pausa o cronômetro.
- Cronômetro que conta só o tempo ativo, pausando quando você sai do exercício ou troca de aba.
- Indicador "Exercício em andamento" no topo e cartão de retomada na tela Hoje.
- Tela de resultado com nota por item, explicação do ajuste da nota e botões "Próxima revisão" e "Continuar aprendendo".
- Menu ··· para ações secundárias dos itens (Já sei, Remover) e do assunto (Apagar).
- Filtro por assunto no Histórico.

## [0.2.0] - 2026-12-04

### Adicionado
- Assuntos genéricos: nome, objetivo e nível. A IA gera o roadmap em módulos, com pré-requisitos e combinações de itens.
- Duas fases por item: aprendizado progressivo (domínio de 0 a 100%) e revisão espaçada.
- Exercícios em qualquer formato (código, conceito, design de sistemas, cenários). O SQL é executado no navegador quando o exercício tem tabelas.
- Análise de progresso por assunto feita pela IA.

### Alterado
- Os tópicos de SQL viraram itens do assunto "SQL" (migração 0.1 → 0.2 em `docs/migracoes.md`).

## [0.1.0] - 2026-12-04

### Adicionado
- Primeira versão, só para SQL: tópicos com repetição espaçada (SM-2 simplificado), exercícios gerados e corrigidos pela IA, SQLite no navegador.
