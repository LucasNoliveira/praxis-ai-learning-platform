# praxis

Do grego *práxis*, a prática. Plataforma pessoal de estudo com repetição espaçada. Você cria um assunto (SQL, Docker, system design…) descrevendo o objetivo, a IA monta um roadmap de itens e combinações, gera exercícios, corrige e agenda as revisões.

Roda como um artefato do Claude: uma única página (`index.html`) com banco de dados próprio e acesso ao Claude, sem servidor e sem chave de API.

## Ambientes

| Ambiente | Para quê | Artefato |
|---|---|---|
| Produção | Uso real, com o progresso de verdade | `230d1b97-6f2b-44e6-aead-053855330cfc` · https://claude.ai/artifact/5L3JnVe8ZFdALcyKaA9tyq |
| Teste | Validar mudanças antes de publicar em produção. Banco separado, pode ser apagado à vontade | ver `ENVIRONMENTS.md` |

Cada artefato tem o **próprio banco**. Publicar código não mexe nos dados.

## Fluxo de trabalho

Tudo acontece direto na `main`, sem branches.

1. Ideia ou bug vira uma linha em `BACKLOG.md` (ou uma Issue no GitHub).
2. A mudança é feita e commitada na `main`, com o `CHANGELOG.md` atualizado em "Não lançado".
3. A versão é publicada no artefato de **teste** para validar.
4. Se a mudança altera a estrutura dos dados: backup de produção em `backups/` e registro em `docs/migracoes.md`.
5. Para lançar: a seção "Não lançado" do changelog vira a versão, cria-se a tag (`vX.Y.Z`) e publica-se em **produção**.
6. `git push` e `git push --tags`.

Versões seguem [SemVer](https://semver.org/lang/pt-BR/): MAJOR quando os dados precisam de migração, MINOR para funcionalidade nova, PATCH para correções.

## Voltar uma versão

```bash
git checkout v1.0.0 -- index.html   # pega o código daquela versão
```

Depois é só publicar esse `index.html` no artefato. Os dados não mudam; se a versão antiga não entender os dados novos, restaure o backup correspondente.

## Estrutura

```
index.html          a página inteira (HTML, CSS e JS)
docs/dados.md       modelo de dados e regras do algoritmo
docs/migracoes.md   registro de mudanças na estrutura dos dados
docs/contexto-para-ia.md  visão completa da plataforma para entregar a uma IA
backups/            exportações do banco de produção (JSON)
assets/             logo (imagem original e o símbolo em SVG)
CHANGELOG.md        o que mudou em cada versão
BACKLOG.md          ideias e pedidos ainda não feitos
ENVIRONMENTS.md     ids e links dos artefatos
```
