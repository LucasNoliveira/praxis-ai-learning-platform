# praxis — relatório da plataforma e custos de IA

9 de dezembro de 2026 · Lucas

## Resumo

A praxis não tem custo de API: cada chamada de IA sai do limite de uso do plano Claude de quem está usando, sem chave e sem cobrança por chamada. Em valores equivalentes de API, um dia típico de estudo (8 exercícios, 2 pedidos ao assistente) fica em torno de US$ 0,35, cerca de US$ 10 por mês.

O custo se concentra em quatro pontos:

- **Ciclo de exercício:** gerar + corrigir custa cerca de US$ 0,03 por exercício e é a maior parte do gasto diário.
- **Assistente:** cada pedido custa cerca de US$ 0,04, porque as 16 ferramentas (cerca de 3.400 tokens) são reenviadas a cada rodada.
- **Importar um livro:** é o maior custo pontual, cerca de US$ 0,60 para 300 páginas, porque o texto inteiro passa pela IA.
- **Analisar a entrega de um lab:** pode enviar até 90 mil caracteres (cerca de 30 mil tokens) numa só chamada.

Todos os valores são estimativas, feitas a partir dos prompts medidos no código e dos preços públicos da API em dezembro de 2026. A seção "Como reduzir o consumo" lista cortes que reduzem o gasto do assistente e da importação de livros pela metade ou mais.

## Visão geral

A praxis é uma plataforma pessoal de estudo que transforma qualquer objetivo de aprendizado em prática deliberada. O aluno descreve o que quer aprender, e a IA monta um roadmap, gera exercícios abertos, corrige com nota de 0 a 5 e agenda as revisões por repetição espaçada.

- **Público:** quem estuda por conta própria, principalmente tecnologia (Docker, SQL, arquitetura, linguagens), mas qualquer assunto serve.
- **Onde roda:** é um único arquivo HTML publicado como artefato no claude.ai. Abre no navegador ou no app do Claude, sem servidor próprio, sem instalação e sem chave de API.
- **Dados:** ficam no banco do próprio artefato, separados por conta. O código-fonte está no repositório ai-learning-anki.
- **Idiomas:** interface e conteúdo gerado em português ou inglês.

## Funcionalidades

A plataforma tem 14 áreas principais: 8 chamam a IA diretamente, 2 só em ações específicas e 4 funcionam sem IA. A coluna "Nível de modelo" é o parâmetro que o código pede à plataforma do Claude: quick, default ou complex.

| Funcionalidade | O que faz | Usa IA | Nível de modelo |
| --- | --- | --- | --- |
| Assuntos e roadmap | Cria um assunto a partir de objetivo, nível e preferências; a IA monta módulos, itens, pré-requisitos e combinações | Sim | complex |
| Assunto vazio | Cria o assunto sem roadmap; o aluno adiciona itens ou pede "Expandir com IA" depois | Só ao expandir | complex |
| Exercícios | Gera exercícios abertos (texto, código, diagrama, SQL executável) para aprender ou revisar | Sim | default |
| Correção | Dá nota de 0 a 5 por item, feedback e resposta sugerida; a nota alimenta o agendador | Sim | default |
| Dicas, dúvidas e conversa no exercício | Dica sem entregar a resposta, perguntas depois da correção, chat durante o exercício | Sim | default |
| Repetição espaçada | Agenda revisões estilo SM-2, ajustadas pela percepção e pelo tempo de resposta | Não | — |
| Fixar no mesmo dia | Nota 0–2 numa revisão devolve o item à fila de hoje numa variação curta (até 3 tentativas) | Usa a geração e a correção | default |
| Projetos por assunto e globais | Sugere projetos práticos; os globais cruzam assuntos para atacar pontos fracos | Sim | complex |
| Labs locais | Cria uma pasta com arquivos e testes no computador do aluno e analisa a entrega | Sim | complex + default |
| Livros e materiais | Importa PDF/EPUB como base do roadmap ou referência; busca materiais na web via Exa | Sim | default + quick |
| Assistente | Chat com 16 ferramentas que lê e altera a plataforma (revisões, assuntos, projetos, navegação) | Sim | default |
| Organização | Pastas, arrastar para ordenar, ícones de tecnologia (Simple Icons) e gerais | Não | — |
| Histórico e heatmap | Exercícios corrigidos com respostas, heatmap anual, sequências de dias | Não | — |
| Idioma e tema | Português/inglês, tema claro/escuro, barra lateral recolhível | Não | — |

## Arquitetura técnica

A praxis usa três capacidades do artefato do Claude e algumas bibliotecas de CDN; não há back-end próprio.

| Componente | Papel | Observação |
| --- | --- | --- |
| `db` (banco do artefato) | Guarda assuntos, itens, exercícios, projetos, labs, trechos de livros, recursos, pastas e perfil | Por conta; limite de 100 MB e 25.000 documentos por artefato |
| `sample` (IA) | Todas as chamadas de modelo: `sample.json` para respostas estruturadas, `sample()` com ferramentas para o assistente e o chat do exercício | Usa o plano do usuário; até 16 ferramentas por chamada |
| `mcp` | Exa (`web_search_exa`) para buscar materiais e o servidor local de arquivos para os labs | Cada usuário autentica os próprios servidores |
| Bibliotecas de CDN | sql.js (SQL no navegador), pdf.js e JSZip (livros) | Só cdnjs, jsDelivr e unpkg são permitidos |
| Código | Um arquivo HTML de cerca de 665 KB, com JS sem framework | Regressão com jsdom e testes de navegador com Playwright |

Cada chamada de IA monta o prompt na hora, a partir do estado do banco: objetivo do assunto, preferências, histórico recente de notas e, quando houver, trechos de livros. Por isso o tamanho do contexto cresce com o uso, mas de forma limitada, porque o código corta o histórico (últimas 3 a 5 notas por item, até 40 registros) e os textos longos.

## Como o uso de IA é cobrado

Ninguém paga por chamada: o uso de IA da praxis entra no limite do plano Claude de quem está usando. A ajuda do Claude diz que [artefatos que usam o Claude não exigem chave de API e o uso conta nos limites do plano de cada pessoa](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them). Se você compartilhar a praxis, o uso de cada pessoa sai do plano dela, não do seu.

- **Um único limite:** o consumo da praxis divide o mesmo limite com o chat do claude.ai, o app de desktop e o Claude Code. Os planos pagos têm uma janela móvel de 5 horas e um limite semanal ([resumo de terceiros, novembro de 2026](https://dupple.com/learn/claude-usage-limits)).
- **Sem número de tokens:** a Anthropic publica os limites como múltiplos entre planos (o Max dá 5 vezes o uso do Pro, por exemplo), não como quantidade de tokens. Por isso não dá para dizer "a praxis gasta X% do seu plano".
- **Ao bater o limite:** as funções de IA param até a janela renovar. Nos planos pagos dá para continuar com créditos de uso, cobrados a preço de API.
- **Modelo usado:** o código pede um nível (quick, default ou complex), e quem escolhe o modelo é a plataforma; a documentação não diz qual modelo corresponde a cada nível.
- **Exa:** a busca de materiais usa o conector Exa do próprio usuário, que tem cota e cobrança separadas.

Para ter uma régua em dinheiro, as próximas seções convertem o consumo em preço equivalente de API. A suposição é: quick = Haiku 5.5, default = Sonnet 5.5 e complex = Opus 5.5, com os [preços oficiais](https://platform.claude.com/docs/en/about-claude/pricing) por milhão de tokens abaixo.

| Modelo (nível suposto) | Entrada (US$/MTok) | Saída (US$/MTok) |
| --- | --- | --- |
| Haiku 5.5 (quick) | 0,10 | 0,50 |
| Sonnet 5.5 (default) | 2 | 10 |
| Opus 5.5 (complex) | 4 | 20 |

Nos modelos atuais, a saída custa 5 vezes a entrada. Por isso as chamadas que escrevem muito (roadmaps, labs, correções com resposta sugerida) pesam mais do que as que só leem muito.

## Custo por operação

Um exercício completo (gerar + corrigir) custa cerca de US$ 0,03 em equivalente de API. O que mais pesa no mês é a soma desses exercícios, não as operações caras e raras.

| Operação | Quando acontece | Nível | Entrada (tokens) | Saída (tokens) | Equivalente (US$) |
| --- | --- | --- | --- | --- | --- |
| Importar livro de 300 páginas | Uma vez por livro | default + complex | ~210.000 | ~11.000 | 0,60 |
| Criar lab | Por lab | complex + default | ~6.000 | ~6.000 | 0,12 |
| Criar assunto com roadmap | Por assunto | complex | ~500 | ~4.500 | 0,09 |
| Analisar entrega de lab | Por entrega | default | até ~30.000 | ~1.500 | até 0,08 |
| Expandir roadmap | Sob demanda | complex | ~2.000 | ~2.500 | 0,06 |
| Projetos globais | Sob demanda | complex | ~3.000 | ~2.000 | 0,05 |
| Buscar materiais na web | Sob demanda | quick + default | ~15.000 | ~1.500 | 0,05 (+ Exa) |
| Pedido ao assistente | Por pedido (3 rodadas típicas) | default | ~18.000 | ~700 | 0,04 |
| Sugerir projetos do assunto | Sob demanda | complex | ~1.500 | ~1.500 | 0,04 |
| Corrigir exercício | Todo exercício | default | ~2.000 | ~1.400 | 0,018 |
| Gerar exercício | Todo exercício | default | ~900 | ~1.200 | 0,014 |
| Revisar projeto entregue | Por entrega | default | ~3.000 | ~800 | 0,014 |
| Mensagem no chat do exercício | Por mensagem | default | ~3.500 | ~300 | 0,010 |
| Tirar dúvida após a correção | Por pergunta | default | ~1.700 | ~400 | 0,007 |
| Pedir dica | Por dica | default | ~900 | ~200 | 0,004 |

Como os números foram obtidos:

- **Medido no navegador:** o prompt de gerar exercício tem 2.300–2.600 caracteres. O do assistente tem 3.500 caracteres de instruções mais 10.200 caracteres de definições das 16 ferramentas, reenviados a cada rodada.
- **Medido no código:** os demais prompts, pelo tamanho dos modelos de texto e pelos cortes que o código aplica. Os principais cortes: trechos de livro de até 80.000 caracteres, entrega de lab de até 90.000, material de livro no exercício de até 20.000 e busca na web de até 9.000 por consulta.
- **Conversão:** 3 caracteres por token, porque o tokenizador dos modelos atuais gera cerca de 30% mais tokens que o anterior e o texto é em português. As saídas foram estimadas pelo formato de JSON que cada prompt pede.
- **Falhas:** quando a resposta não vem em JSON válido, o código tenta de novo, e essa chamada custa outra vez.

## Cenários de uso

Um mês de estudo diário típico equivale a cerca de US$ 10 de API e a uns 86 mil tokens por dia. No plano, isso não vira cobrança: vira consumo do mesmo limite que você usa no chat e no Claude Code.

| Cenário | Uso por dia | Tokens por dia (entrada + saída) | US$ por dia | US$ por mês (30 dias) |
| --- | --- | --- | --- | --- |
| Leve | 3 exercícios, 1 pedido ao assistente, 1 dica | ~36.000 | 0,14 | ~4 |
| Típico | 8 exercícios, 2 pedidos ao assistente, 2 dicas, 1 dúvida | ~86.000 | 0,35 | ~10 |
| Intenso | 15 exercícios, 5 pedidos, 5 dicas, 3 dúvidas, 5 mensagens no chat; 1 lab por semana | ~210.000 | 0,77 + labs | ~24 |

Operações pontuais somam-se a isso: cada assunto novo custa cerca de US$ 0,09 e cada livro importado, cerca de US$ 0,60.

O assistente é o maior consumidor de tokens no cenário típico: 2 pedidos somam mais entrada (~36 mil tokens) do que 8 exercícios (~23 mil). No custo, quem lidera são os exercícios, porque escrevem muito mais saída. Para comparar: o plano Pro custa US$ 20 por mês e cobre todo o uso do Claude, não só a praxis. Quem usa muito o Claude Code no mesmo plano vai sentir a praxis disputando o mesmo limite semanal.

## Como reduzir o consumo

Três mudanças cortam cerca de 25% do custo de um dia típico: menos ferramentas no assistente, resposta sugerida sob demanda e dicas no nível quick. Mudar a importação de livros para quick corta quase três quartos do maior custo pontual.

| Otimização | Onde | Economia estimada | Esforço |
| --- | --- | --- | --- |
| Resumir trechos de livro no nível quick | Importar livro | US$ 0,60 → ~0,16 por livro (−73%) | Baixo: trocar o `modelTier` |
| Resposta sugerida só quando o aluno pedir | Corrigir exercício | ~−40% por correção; ~−16% do dia típico | Médio: um botão e uma chamada separada |
| Enviar só as ferramentas do contexto e encurtar descrições | Assistente | ~−40% de entrada; ~−35% de custo por pedido | Médio |
| Limitar a análise do lab a 30.000 caracteres dos arquivos que mudaram | Analisar entrega de lab | US$ 0,08 → ~0,035 por entrega | Baixo |
| Dicas e dúvidas no nível quick | Dica, dúvida | ~−90% nessas chamadas (valor absoluto pequeno) | Baixo |
| Consertar JSON quebrado localmente antes de repetir a chamada | Todas as chamadas `sample.json` | Evita pagar a mesma chamada duas vezes | Baixo |
| Gerar as revisões de um assunto num só lote | Gerar exercício | ~−20% na geração de revisões | Médio |
| Medidor de uso: tokens estimados por dia e por função | Nova tela | Nenhuma direta; mostra onde o consumo está | Baixo |

O código não controla cache de prompt nem o modelo exato. Esses ajustes ficam com a plataforma do Claude e não entram nesta lista.

## Riscos e limitações

O maior risco de custo é a falta de visibilidade, não o valor. A praxis não sabe quanto do seu limite já foi usado, e o limite é dividido com todo o resto do Claude.

- **Limite compartilhado:** uma semana pesada de Claude Code pode deixar a praxis sem IA até a renovação. O inverso também acontece.
- **Estimativas, não medições:** a API do artefato não devolve a contagem de tokens de cada chamada. Os números deste relatório vêm do tamanho dos prompts e podem errar para mais ou para menos em cerca de 30%.
- **Modelo por nível não documentado:** se o nível default usar um modelo mais caro que o Sonnet, o custo equivalente sobe na mesma proporção.
- **Preços e limites mudam:** os preços são os de dezembro de 2026, e a Anthropic ajusta limites de uso com frequência.
- **Uso compartilhado:** se outras pessoas usarem a praxis, cada uma gasta o próprio plano. Contas gratuitas têm limites bem menores e podem travar no meio de uma correção.

Próximos passos sugeridos:

- [ ] Trocar a importação de livros para o nível quick
- [ ] Adicionar o medidor de uso estimado por dia e por função
- [ ] Tornar a resposta sugerida da correção opcional
- [ ] Enviar ao assistente só as ferramentas relevantes para a tela atual

## Fontes

- [O que são artefatos e como usá-los (ajuda do Claude)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)
- [Preços da API do Claude](https://platform.claude.com/docs/en/about-claude/pricing)
- [Claude Usage Limits 2026 (Dupple, novembro de 2026)](https://dupple.com/learn/claude-usage-limits)
- Código da praxis (index.html, versão de 9 de dezembro de 2026) e medições de prompts feitas no navegador com dados de exemplo
