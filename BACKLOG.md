# Backlog

Ideias e pedidos ainda não feitos. Quando o repositório estiver no GitHub, cada item pode virar uma Issue.

- [ ] Botão de exportar/importar backup dos dados direto pela página
- [ ] Página do item com o histórico completo de notas e observações
- [ ] Editar nome, descrição, módulo e pré-requisitos de um item
- [ ] Suporte a chave de API do Claude, além do artefato: hospedar a página fora do claude.ai, com banco próprio e um backend pequeno que guarda a chave (a página do artefato não pode chamar a API direto)

## Avaliar o nome "Assuntos"

- [ ] Decidir se "Assuntos" continua sendo o nome do menu e da página. Hoje o nome funciona: é substantivo como os outros itens do menu, diz o que tem dentro e não disputa papel com outra página. O ponto fraco é a convivência com **Conceitos**: dá para ficar em dúvida se "Idempotência" é um conceito ou um assunto. Na prática, um assunto tem roadmap (objetivo, itens, exercícios, materiais, projetos, laboratórios, livros) e um conceito é uma ideia aprofundada que pode se ligar a um item.
  - Alternativas consideradas:
    - **Trilhas:** comum em cursos online no Brasil e passa a ideia de plano com progresso. Contra: sugere um caminho linear feito por outra pessoa, e aqui o roadmap é pessoal, tem pré-requisitos e muda com a IA.
    - **Roadmaps:** é o que tem dentro. Contra: repete a aba "Roadmap" de dentro de cada assunto e é palavra em inglês.
    - **Cursos:** conhecido. Contra: promete aulas prontas, e o praxis é prática.
    - **Matérias / Disciplinas:** encaixam em matemática. Contra: cara de escola e estranho para Docker ou Kubernetes.
    - **Habilidades:** combina com "praxis" (prática). Contra: um assunto também tem conceitos, não só habilidades.
    - **Objetivos:** passa a fazer sentido se um dia o objetivo virar o centro (por exemplo, "passar na entrevista de backend" agrupando Docker, SQL e Arquitetura).
  - Custo: "assunto" aparece cerca de 290 vezes no `index.html`, incluindo prompts da IA, ferramentas do assistente e textos de ajuda. A rota (`#a-<id>`) e a coleção `subjects` podem continuar iguais; muda o texto.
  - Recomendação de 21/12/2026: manter "Assuntos" por enquanto e rever se o produto passar a se organizar por objetivo.

## Integração com o Notion: próximos passos

A primeira versão (importar, atualizar do Notion, enviar e atualizar no Notion) está feita. Fica para depois:
- [ ] Sincronizar em lote a partir de uma base "Notas de estudo" com propriedade "Assunto", consultando só páginas editadas desde a última vez.
- [ ] Sugestão de vínculo pela IA quando o nome não bate com nenhum assunto ou item.
- [ ] Imagens: enviar as imagens das notas para o Notion (hoje vão como menção) e trazer as imagens das páginas.

## Entender um conceito: próximos passos

Ideias levantadas depois da primeira versão da tela Entender. Ficaram de fora da segunda leva (pré-teste, lacunas, fontes, biblioteca e voz).

### 1. Modo "eu explico primeiro" (Feynman ao contrário)
O aluno explica o conceito sem ver nada, e a IA aponta os furos, as imprecisões e o que ficou de fora, sem dar a explicação completa logo de cara. Bom para revisar algo que ele acha que já sabe. Reaproveita a correção da checagem; muda só a ordem e o prompt.

### 2. Comparar conceitos ("X vs Y")
Pedidos como REST vs GraphQL, processo vs thread ou SQL vs NoSQL viram uma tabela de diferenças (quando usar, custos, armadilhas) mais um exemplo concreto em que a escolha muda o resultado. Muitas dúvidas reais são comparações, e uma explicação de um conceito só não responde.

### 3. Pré-requisitos visíveis
A explicação diz de que outros conceitos ela depende e marca quais o aluno já domina (itens em revisão ou com domínio alto). Os que faltam viram links para explicar. Exige pedir uma lista de pré-requisitos no JSON e casar com os itens existentes.

### 4. "Sua versão" como resumo salvo
A resposta do aluno na checagem, já corrigida (com a correção aplicada pela IA, mas na voz dele), vira o resumo do conceito. Na revisão, ele relê o próprio texto, o que ativa melhor a memória do que reler a explicação da IA (efeito de geração).

### 5. Sequência curta de perguntas
Em vez de uma pergunta de checagem, 2 ou 3 progressivas: entender, aplicar num caso novo e um caso de borda. A nota final combina as três. Aumenta um pouco o custo por sessão (uma correção por pergunta).

## Ciência da aprendizagem

Melhorias tiradas da comparação da praxis com as técnicas de estudo com mais evidência. A base já está alinhada: prática de recuperação (você produz a resposta, não só reconhece), repetição espaçada, dificuldade desejável (correção rigorosa, ver a solução limita a nota), aprendizado por domínio (pré-requisitos), feedback elaborado e transferência (projetos e laboratórios). Os itens abaixo estão em ordem de impacto.

Já feito: **fixar no mesmo dia** (*successive relearning*, Rawson e Dunlosky), com variações curtas até acertar uma vez, e a evolução do domínio no resultado do modo aprendizado ("Domínio 40% → 65%"). Ver o CHANGELOG.

### 1. Revisão intercalada (*interleaving*)
- [x] **Feito** (ver o CHANGELOG): módulos diferentes na mesma revisão, pedido de "qual abordagem?" no prompt, etiquetas escondidas até a correção e a Revisão misturada em Hoje, que alterna os assuntos entre um exercício e outro. Ficou de fora juntar **assuntos diferentes no mesmo exercício** (ex.: SQL + Docker): só faz sentido quando os assuntos se tocam; reavaliar depois de usar a sessão misturada.
- **Problema que havia.** A revisão pega os 3 primeiros itens vencidos do mesmo assunto (`dueOf(sid).slice(0,3)` em `generate`), quase sempre do mesmo módulo. O aprendizado avança um item por vez. E o exercício mostra nas etiquetas quais itens está cobrando, o que entrega a resposta para "qual técnica usar aqui?".
- **Evidência.** Problemas misturados exigem *discriminar* qual conceito se aplica, e isso melhora muito o desempenho em provas tardias, apesar de parecer mais difícil durante a prática (Rohrer e Taylor, 2007; Kornell e Bjork, 2008; Brunmair e Richter, 2019, meta-análise).
- **Proposta.**
  - Ao montar uma revisão, escolher itens vencidos de **módulos diferentes** quando houver, e às vezes de **assuntos diferentes** que se tocam (ex.: SQL + Docker num cenário de deploy de banco).
  - Novo formato de exercício **"qual abordagem?"**: um cenário em que o aluno decide qual técnica usar antes de aplicar ("esta query está lenta: índice, reescrita ou estatística?").
  - Na revisão, **esconder as etiquetas dos itens** até o envio. Elas aparecem no resultado.
  - Sessão mista opcional em Hoje: "Revisão misturada (10 min)" com itens vencidos de todos os assuntos.
- **Onde mexer.** `generate` (escolha de ids e prompt do modo revisão), `renderEx` (etiquetas), `pgHome` (botão da sessão mista), `nextFor`.
- **Pronto quando.** Revisões com 2+ itens vêm de módulos diferentes sempre que possível; o enunciado não revela os itens; existe o botão de sessão mista; os testes de regressão cobrem a escolha dos itens.

### 2. Exemplos resolvidos que vão sumindo (*worked examples* + *fading*)
- [x] **Feito** (ver o CHANGELOG): exemplo completo abaixo de 25% de domínio, exemplo para completar de 25% a 50%, sem apoio acima; desligável por item; registrado no histórico.
- **Problema que havia.** O modo aprendizado começa direto com exercício, mesmo com domínio 0%. Para quem é novato no tema, isso gera carga cognitiva alta e tentativa e erro.
- **Evidência.** Efeito do exemplo resolvido (Sweller e Cooper, 1985); exemplos que vão sumindo passo a passo (Renkl e Atkinson, 2003). Para quem já domina, o exemplo atrapalha: efeito de reversão pela expertise (Kalyuga et al., 2003).
- **Proposta.** Usar o `mastery` do item para decidir o formato no modo aprendizado:
  - **0 a 25%:** exemplo resolvido completo e comentado, seguido de um problema gêmeo para o aluno resolver.
  - **25 a 50%:** exemplo com 1 ou 2 passos em branco para completar.
  - **acima de 50%:** exercício sem apoio (como hoje).
  - O aluno pode pular para "sem exemplo" se quiser.
- **Onde mexer.** Prompt do modo `learn` em `generate` (novo campo `exemplo` no JSON: passos com `oculto: true/false`), `renderEx` (bloco "Exemplo resolvido" antes do enunciado, com os passos ocultos como campos), correção considerando os passos preenchidos.
- **Pronto quando.** Itens novos começam com exemplo resolvido; a transição para sem apoio acontece pelo domínio; o histórico registra o formato usado.

### 3. Confiança antes da correção (calibração e hipercorreção)
- [x] **Feito** (ver o CHANGELOG): pergunta de segurança obrigatória, aviso de certeza com erro, peso extra no `skillMap` e no prompt de fixar, painel de Calibração no Histórico. Extra: acerto marcado como "chutei" perde 1 ponto na nota final.
- **Problema que havia.** O "Como foi?" (fácil, ok, difícil) só ajusta a nota. Não existe medida de quanto o aluno *acha* que acertou.
- **Evidência.** Erros cometidos com alta confiança, quando corrigidos, são retidos melhor (efeito de hipercorreção: Butterfield e Metcalfe, 2001). Metacognição mal calibrada ("acho que sei e não sei") é um dos maiores riscos no estudo autônomo (Dunlosky e Rawson, 2012).
- **Proposta.**
  - Antes de enviar, perguntar "Quão seguro você está?" (escala de 4: chutei, inseguro, razoável, certeza).
  - No resultado, destacar quando houve **certeza e erro**: "Você tinha certeza e errou: preste atenção nesta correção".
  - **Painel de calibração** (no Histórico ou no "Seu mapa" dos projetos): confiança média × acerto real por assunto, apontando onde o aluno superestima o que sabe.
  - Itens com erro de alta confiança entram como ponto fraco com peso maior no `skillMap` e no "fixar no mesmo dia".
- **Onde mexer.** Rodapé do exercício (junto do "Como foi?"), `exercises.confidence`, `history[].conf`, `renderResult`, `skillMap`, nova seção no Histórico.
- **Pronto quando.** A confiança é registrada em todo exercício; o resultado sinaliza erro com certeza; existe um gráfico de calibração por assunto.

### 4. Agendador: considerar o atraso e, depois, migrar para FSRS
- [x] **Feito** (ver o CHANGELOG): etapa 1 (atraso) e etapa 2 (FSRS-5 com parâmetros padrão, meta de lembrança de 80% a 95%, chance de lembrar no roadmap, conversão sob demanda dos itens antigos). Fica para depois: ajustar os parâmetros ao histórico do próprio aluno (otimizador do FSRS), quando houver revisões suficientes.
- **Problema que havia.** `schedule(t,g)` calcula o próximo intervalo sobre o intervalo **planejado** (`t.interval`), não sobre o tempo que **realmente passou** desde a última revisão. Acertar um item com 10 dias de atraso é evidência forte de memória, e o sistema ignora isso. O SM-2 também não tem meta de retenção.
- **Evidência.** O FSRS (Free Spaced Repetition Scheduler, de Jarrett Ye), adotado pelo Anki como agendador moderno, modela estabilidade e probabilidade de lembrar, leva o atraso em conta e permite escolher a retenção desejada (ex.: 90%). Em comparações com dados reais de revisões, prevê o esquecimento melhor que o SM-2.
- **Proposta em duas etapas.**
  - [x] **Etapa 1 (feita):** em `schedule`, usar `dias desde lastReview` quando for maior que o intervalo planejado e a nota for 4 ou mais, com um bônus limitado (ex.: no máximo o dobro). Registrar `lastReview` com data real.
  - [x] **Etapa 2 (feita):** implementar o FSRS (estabilidade, dificuldade e retrievability por item), com meta de retenção configurável (padrão 90%) e conversão dos itens atuais (intervalo e facilidade → estabilidade inicial). Mostrar "chance de lembrar hoje" no item.
- **Onde mexer.** `schedule`, campos novos em `items` (`stability`, `difficulty`), migração registrada em `docs/migracoes.md` com backup antes.
- **Pronto quando.** Etapa 1: revisões atrasadas e certas ganham intervalo maior, com teste. Etapa 2: agendamento FSRS com meta de retenção, dados antigos convertidos sem perda.

### 5. Pré-teste antes de estudar (*pretesting*)
- [x] **Feito** (ver o CHANGELOG): 2 perguntas de resposta curta antes do primeiro exercício de um item novo, sem nota, com a resposta esperada depois e os palpites usados no primeiro exercício. Opção de pular.
- **Problema que havia.** O primeiro contato com um item novo já é o exercício do modo aprendizado.
- **Evidência.** Tentar responder antes de estudar melhora o aprendizado posterior, mesmo errando quase tudo (Kornell, Hays e Bjork, 2009; Richland, Kornell e Kao, 2009). O erro prepara a atenção para a explicação.
- **Proposta.** Ao começar um item novo, 1 ou 2 perguntas rápidas (múltipla escolha ou resposta curta, 1 minuto), **sem nota e sem afetar o domínio**, seguidas da explicação e do primeiro exercício. Opção de pular.
- **Onde mexer.** `generate` no modo `learn` quando `status==='novo'` (novo modo `pretest` ou bloco no mesmo exercício), `renderEx`, histórico com `mode: 'pretest'` fora das médias.
- **Pronto quando.** Itens novos começam com pré-teste opcional; ele não entra em nota, domínio, `skillMap` nem agendamento.

### 6. Autoexplicação e perguntas de "por quê"
- [x] **Feito** (ver o CHANGELOG): exercício de explicação na 4ª, 8ª, 12ª… revisão do item; autoexplicação opcional depois de acertar no aprendizado, comentada pela IA e registrada no exercício.
- **Problema que havia.** Os exercícios focam em produzir a solução. Raramente pedem para explicar por que ela funciona ou o que mudaria em outro cenário.
- **Evidência.** Autoexplicação (Chi et al., 1989, 1994) e interrogação elaborativa ("por que isso é verdade?") têm evidência moderada (Dunlosky et al., 2013) e ajudam a transferir o conhecimento para situações novas.
- **Proposta.**
  - De vez em quando (ex.: 1 a cada 4 exercícios de um item em revisão), gerar um exercício de explicação: "explique por que…", "o que aconteceria se…", "compare A e B".
  - Depois de um acerto no modo aprendizado, pergunta curta opcional: "Explique com suas palavras por que sua resposta funciona". A IA comenta lacunas na explicação.
  - Combina bem com assuntos conceituais (arquitetura, sistemas distribuídos, demonstrações em matemática).
- **Onde mexer.** Prompt de `generate` (formato "explicação" com frequência controlada), `renderResult` (campo opcional de autoexplicação), correção.
- **Pronto quando.** Exercícios de explicação aparecem numa frequência definida; a autoexplicação opcional é corrigida e registrada no histórico.

### Referências
- Dunlosky, J. et al. (2013). Improving students' learning with effective learning techniques. *Psychological Science in the Public Interest*, 14(1).
- Rawson, K. A. e Dunlosky, J. (2011). Optimizing schedules of retrieval practice for durable and efficient learning. *Journal of Experimental Psychology: General*.
- Rohrer, D. e Taylor, K. (2007). The shuffling of mathematics problems improves learning. *Instructional Science*.
- Brunmair, M. e Richter, T. (2019). Similarity matters: A meta-analysis of interleaved learning. *Psychological Bulletin*.
- Sweller, J. e Cooper, G. (1985). The use of worked examples as a substitute for problem solving. *Cognition and Instruction*.
- Renkl, A. e Atkinson, R. (2003). Structuring the transition from example study to problem solving. *Educational Psychologist*.
- Kalyuga, S. et al. (2003). The expertise reversal effect. *Educational Psychologist*.
- Butterfield, B. e Metcalfe, J. (2001). Errors committed with high confidence are hypercorrected. *Journal of Experimental Psychology: Learning, Memory, and Cognition*.
- Kornell, N., Hays, M. J. e Bjork, R. A. (2009). Unsuccessful retrieval attempts enhance subsequent learning. *Journal of Experimental Psychology: Learning, Memory, and Cognition*.
- Chi, M. T. H. et al. (1994). Eliciting self-explanations improves understanding. *Cognitive Science*.
- FSRS: github.com/open-spaced-repetition (algoritmo e comparações com o SM-2).
