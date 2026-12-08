# Mapeamento das aulas 4, 5 e 6 — StockLab 1.5

## Fontes e criterio

- Materiais locais `SENAI_Aula_04_Atividade_StockLab_Alunos.pdf`, `SENAI_Aula_05_Sem_Cronograma.pdf` e `SENAI_Projetos_de_Software_Aula_06_Documentacao.pdf`.
- Quadro Trello [StockLab — Evolucao para a versao 1.5](https://trello.com/b/Z5kz8kfM/stocklab-evolucao-para-a-versao-15), conforme a captura fornecida.
- `trello-import-aula05.csv`, que representa dados de importacao e nao necessariamente o estado atual do quadro.
- Leitura do codigo em `app.js`, `index.html` e `styles.css`.

O mapa distingue **implementacao observada no codigo** de **validacao funcional**. A leitura do codigo nao substitui demonstracao no navegador nem evidencia de teste.

## Issues e estado do codigo

| Codigo | Demanda | Estado observado no codigo | Evidencia/limitacao |
|---|---|---|---|
| STK-001 | Entrada aumenta e saida desconta do estoque | Implementado | `saveMovement` soma entradas e subtrai saidas; bloqueia saida acima do saldo. Demonstrar no navegador. |
| STK-002 | Classificacao e indicadores de estoque | Implementado | Zero = Sem estoque; abaixo de 5 = Estoque baixo; a partir de 5 = Disponivel. Alertas contam saldos abaixo de 5. |
| STK-003 | Calculos de valor do estoque e faturamento | Parcial | Valor atual usa preco unitario x quantidade. Nao existe indicador de faturamento/vendas acumuladas. |
| STK-004 | Impedir produto com preco zero | Implementado | Validacao JavaScript recusa preco menor ou igual a zero. |
| STK-005 | Atualizar preco ao editar | Implementado | A edicao atualiza o preco e a renderizacao recalcula o valor exibido. |
| STK-006 | Destacar estoque zerado | Implementado | Estado "Sem estoque" e estilos de alerta para saldo zero. |
| STK-007 | Integrar login demonstrativo a navegacao | Implementado no codigo; escopo a confirmar | Cadastro/login/logout conduzem ao painel; a captura do Trello inclui uma nota indicando login fora do escopo. |
| STK-008 | Registrar limites do login demonstrativo | Parcial | Aviso visivel e senha nao armazenada. Porem, no login nao ha comparacao com a senha cadastrada: qualquer senha com pelo menos seis caracteres e aceita para o e-mail existente. Nao e autenticacao. |
| STK-009 | Preservar dados locais | Implementado | Produtos e movimentos usam `localStorage`; a sessao usa `sessionStorage`. Remover dados do navegador pode apagar os registros locais. |
| STK-010 | Atualizar documentacao da versao | Implementado nesta entrega | `README.md`, `LEIA-ME.txt` e este mapa foram revisados; cadastro/login tem documento proprio. |
| STK-011 | Registrar riscos e dependencias | Implementado nesta entrega | Dependencia do navegador e limites de armazenamento/autenticacao estao descritos nos documentos. |
| STK-012 | Preparar demonstracao integrada | Roteiro documentado; execucao nao verificada | O guia de cadastro/login descreve passos manuais, mas nao ha evidencia de demonstracao executada nem testes automatizados. |

## Estado visivel no Trello e divergencias

Na captura fornecida, o quadro mostra 8 cartoes em **Ideias/pendencias**, 3 em **Priorizado**, 1 em **Planejado**, nenhum em **Em andamento** e nenhum em **Concluido**. As tres correcoes prioritarias correspondem a movimentacoes, classificacao do estoque e calculo do valor em estoque. A captura tambem mostra uma nota indicando que login esta fora do escopo.

O CSV de importacao atribui status **Em andamento** aos STK-001, STK-002, STK-003, STK-007 e STK-008, divergindo da contagem visivel na captura. Portanto:

- Tratar a captura como fotografia mais recente fornecida, nao como acesso ao quadro em tempo real.
- Tratar o CSV como registro da importacao, nao como estado atual.
- Nao marcar issues como concluidos apenas porque o codigo correspondente existe; exigir demonstracao e evidencia.
- Confirmar com a equipe/cliente o conflito entre a nota de escopo do Trello e o login que ja esta implementado.

## Evidencias e validacao pendentes

1. Demonstrar uma entrada e uma saida, incluindo a tentativa de saida acima do saldo.
2. Demonstrar saldos 0, abaixo de 5 e a partir de 5, conferindo badges e alertas.
3. Alterar preco e conferir o indicador de valor do estoque.
4. Demonstrar cadastro/login como fluxo local, deixando claro que qualquer senha de seis caracteres e aceita.
5. Se o Trello for atualizado, registrar comentarios com o comportamento verificado e mover cartoes somente apos aprovacao de escopo e evidencia.

## Dependencias e riscos

- Aplicacao estatica sem backend ou banco de dados; armazenamento local vinculado ao navegador/perfil.
- Cadastro/login e apenas demonstrativo, sem validacao real de senha ou protecao dos dados.
- Limpar os dados do navegador pode remover conta, catalogo ou movimentos.
- A nota de escopo no quadro pode tornar o login uma funcionalidade nao solicitada.
- Nao ha testes automatizados no repositorio; a validacao integrada ainda precisa ser feita.
