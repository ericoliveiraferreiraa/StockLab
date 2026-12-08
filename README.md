# StockLab 1.5

Aplicacao ficticia de controle de estoque, mantida como atividade educacional. Esta entrega documenta o sistema existente, suas mudancas e suas limitacoes; nao representa um servico pronto para dados reais.

## Alinhamento com as aulas

- **Aula 4 — analise do StockLab:** identifica o sistema legado, suas funcionalidades e pontos de melhoria antes de propor mudancas.
- **Aula 5 — evolucao e gestao de mudancas:** relaciona as demandas aos issues STK, prioridades, impacto, evidencias e estado observado no Trello.
- **Aula 6 — documentacao:** registra estrutura tecnica, comportamento, armazenamento, limites, historico e orientacoes para continuidade.

## Funcionalidades implementadas

- Visao geral com contagem de produtos/unidades, valor do estoque, alertas, produtos em atencao e movimentacoes recentes.
- Cadastro, edicao, pesquisa, filtro, exclusao com confirmacao e exportacao CSV de produtos.
- Validacoes de SKU unico, preco maior que zero e quantidade inteira nao negativa.
- Movimentacoes de entrada e saida; a saida e recusada quando supera o saldo.
- Situacao de estoque: **Sem estoque** para saldo zero, **Estoque baixo** abaixo de cinco unidades e **Disponivel** a partir de cinco.
- Fluxo demonstrativo de cadastro, login local e saida. Detalhes e limitacoes em [docs/CADASTRO_LOGIN.md](docs/CADASTRO_LOGIN.md).

O indicador financeiro disponivel e o **valor do estoque atual** (`preco unitario x quantidade`). Nao ha indicador de faturamento/vendas acumuladas nesta versao.

## Estrutura

| Arquivo | Responsabilidade |
|---|---|
| `index.html` | Estrutura da interface, formularios e dialogos |
| `styles.css` | Apresentacao visual, estados e adaptacao de tela |
| `app.js` | Renderizacao, validacoes, catalogo, movimentacoes e persistencia |
| `AULA05_MAPEAMENTO_ISSUES.md` | Matriz de issues, estado do codigo e notas do Trello |

O projeto e estatico: HTML, CSS e JavaScript no navegador, sem compilacao, backend, banco de dados ou dependencia de pacote. Os dados de produtos e movimentacoes usam `localStorage` (`stocklab.demo.v15`); a conta demonstrativa fica em `localStorage` e a sessao da aba em `sessionStorage`.

## Executar

Abra `index.html` no Chrome ou Edge. Se o navegador limitar o armazenamento em arquivos locais, sirva a pasta por uma extensao como Live Server ou por um servidor HTTP local. Nao e necessario instalar Node.js, Docker ou banco de dados.

## Cadastro e login

O painel inicia na tela de autenticacao demonstrativa. E necessario criar a conta no navegador antes de entrar. O formulario exige nome, e-mail e senha com pelo menos seis caracteres, mas a senha nao e salva. O login localiza a conta pelo e-mail e verifica apenas o tamanho minimo da senha; **nao existe validacao de senha cadastrada**. Portanto, o fluxo nao comprova identidade e nao e autenticacao real. Consulte [docs/CADASTRO_LOGIN.md](docs/CADASTRO_LOGIN.md).

## Regras e limites conhecidos

- Os registros pertencem ao perfil e origem do navegador utilizado; nao sincronizam entre dispositivos ou usuarios.
- Limpar os dados do navegador pode apagar catalogo, movimentos e conta demonstrativa.
- **Restaurar dados** reinicia produtos e movimentacoes, mas nao remove conta ou sessao demonstrativa.
- Login, conta e sessao sao apenas um recurso de navegacao da demonstracao: sem servidor, hash de senha, recuperacao de conta, protecao de rotas no backend ou controle de acesso.
- O Trello fornecido apresenta um cartao indicando que login esta fora do escopo. A implementacao atual existe, mas deve ser tratada como extensao demonstrativa ate que o escopo seja confirmado pela equipe/cliente.
- O CSV de importacao e a captura do quadro mostram estados diferentes. Para a leitura desta entrega, a captura e tratada como fotografia do quadro; o CSV permanece como registro de importacao, nao como estado atual.
- Nao foram encontrados testes automatizados no repositorio. Os comportamentos descritos foram conferidos por leitura do codigo; a demonstracao integrada precisa ser validada no navegador.

## Historico de commits analisado

- `02390e6` — `Stock lab- fixed issues + add cadastro login` (2026-12-01): junta os arquivos da aplicacao, a inclusao de cadastro/login, o mapeamento de issues e materiais das aulas. O commit agrega varias alteracoes; nao permite atribuir cada funcionalidade a um commit separado.
- `10808f5` — `PDF` (2026-12-07): adiciona os dois materiais da Aula 6.

Os commits publicados foram preservados para evitar reescrever o historico compartilhado. As atualizacoes desta documentacao e de versao devem continuar em commits pequenos e com escopo identificado.

## Referencias do projeto

- [Mapa de issues e observacoes do Trello](AULA05_MAPEAMENTO_ISSUES.md)
- [Area de cadastro e login](docs/CADASTRO_LOGIN.md)
- Quadro: [StockLab — Evolucao para a versao 1.5](https://trello.com/b/Z5kz8kfM/stocklab-evolucao-para-a-versao-15)
- Materiais de aula: PDFs `SENAI_Aula_04_Atividade_StockLab_Alunos.pdf`, `SENAI_Aula_05_Sem_Cronograma.pdf`, `SENAI_Aula_06_Roteiro_e_Modelos_Alunos.pdf` e `SENAI_Projetos_de_Software_Aula_06_Documentacao.pdf`.
