# Mapeamento da Aula 5 — Integração e Gestão de Mudanças

## Fonte
- `SENAI_Aula_05_Sem_Cronograma.pdf`
- Quadro atual: https://trello.com/b/Z5kz8kfM/stocklab-evolucao-para-a-versao-15
- Sistema analisado: StockLab 1.4

## Objetivo da entrega parcial
Integrar as alterações já planejadas ao fluxo existente, preservar os dados locais e tornar o estado da versão 1.5 rastreável no Trello.

## Issues identificados

| Código | Demanda | Tipo | Impacto | Prioridade | Arquivos previstos | Evidência esperada | Situação |
|---|---|---|---|---|---|---|---|
| STK-001 | Corrigir entrada para aumentar e saída para descontar o estoque | Correção | Todos os operadores e indicadores dependem do saldo correto | Alta | `app.js` | Antes/depois de entrada e saída; impedimento de saída acima do saldo | Em implementação |
| STK-002 | Corrigir classificação e indicadores de situação do estoque | Correção | Evita produtos zerados ou baixos serem classificados incorretamente | Alta | `app.js`, `styles.css`, `index.html` | Produtos zerados em vermelho; baixo, disponível e sem estoque coerentes | Em implementação |
| STK-003 | Corrigir cálculos de valor em estoque e faturamento | Correção | Torna métricas financeiras confiáveis | Alta | `app.js`, `index.html` | Métrica considerando `preço × estoque` e valor financeiro consistente | Em implementação |
| STK-004 | Impedir cadastro com preço zero | Correção | Evita registro inválido no catálogo | Média | `app.js`, `index.html` | Mensagem de validação ao informar zero ou negativo | Pendente |
| STK-005 | Atualizar preço ao editar produto sem alterar outros dados | Correção | Evita divergência entre catálogo e estoque | Média | `app.js`, `index.html` | A edição altera preço e recalcula o valor do estoque | Pendente |
| STK-006 | Melhorar feedback visual de estoque zerado | Melhoria | Destaque alerta na visão geral e no catálogo | Média | `app.js`, `styles.css`, `index.html` | Produto com estoque zero com vermelho e situação “Sem estoque” | Pendente |
| STK-007 | Integrar login demonstrativo à navegação | Integração | Define como o usuário chega ao painel sem confundir protótipo com autenticação real | Média | `index.html`, `app.js`, `styles.css` | Alternância login/cadastro, entrada no painel e saída da sessão demonstrativa | Em implementação |
| STK-008 | Registrar conta demonstrativa somente em localStorage | Integração/segurança | Evita falsamente sugerir autenticação real e mantém dados locais | Alta | `app.js` | Aviso visível de demonstração; senha não é enviada a servidor | Em implementação |
| STK-009 | Preservar dados de estoque e sessão local | Integração | Evita perda entre navegação e recarregamentos | Média | `app.js` | Produtos e movimentos persistidos no navegador; restauração limpa os dados | Pendente |
| STK-010 | Atualizar documentação da versão | Documentação | Registra funcionalidades, limitações e arquivos alterados | Alta | `LEIA-ME.txt`, relatório Markdown/PDF | Versão 1.5 parcial, lista de entregas e pendências | Pendente |
| STK-011 | Registrar riscos e dependências da entrega | Documentação | Torna decisões e bloqueios visíveis | Média | `AULA05_MAPEAMENTO_ISSUES.md` | Dependências de navegador, localStorage e Trello identificadas | Pendente |
| STK-012 | Preparar demonstração integrada | Entrega | Permite apresentar o fluxo completo em até três minutos | Alta | Aplicação completa | Fluxo demonstrado: login/cadastro → painel → produto → movimentação | Pendente |

## Distribuição atual sugerida no Trello

### Priorizado
- STK-001 Corrigir movimentações
- STK-002 Corrigir classificação e indicadores
- STK-003 Corrigir cálculos de valor em estoque

### Ideias/pendências
- STK-004 Impedir cadastro com preço zero
- STK-005 Atualizar preço ao editar produto
- STK-006 Melhorar estoque zerado
- STK-007 Integrar login demonstrativo
- STK-008 Registrar escopo seguro do login
- STK-009 Preservar dados locais
- STK-010 Atualizar documentação
- STK-011 Registrar riscos e dependências
- STK-012 Preparar demonstração

### Em andamento
- Nenhum cartão deve ser marcado como concluído sem evidência.
- Os três cartões prioritários podem permanecer em andamento até haver validação integrada.

## Regra de conclusão
Um issue só estará concluído quando:
1. atender ao objetivo aprovado;
2. o código estiver salvo e organizado;
3. a tela puder ser demonstrada;
4. o Trello estiver atualizado;
5. arquivos afetados e evidências estiverem registrados;
6. limitações e riscos estiverem descritos.

## Responsabilidades sugeridas
- Desenvolvimento e validação técnica: equipe de projeto
- Atualização do backlog e status: responsável pelo Trello
- Evidências antes/depois: responsável pela documentação
- Demonstração final: todos os integrantes

## Dependências e riscos
- Dependência: o sistema funciona com `localStorage` e não possui backend.
- Dependência: login/cadastro é demonstrativo e não pode ser apresentado como autenticação real.
- Risco: alterações no navegador podem ser perdidas por limpeza de dados ou uso de outro perfil.
- Risco: uma nova tela pode deixar de ser integrada à navegação existente.
- Prevenção: avisar no login, testar o fluxo completo e manter `Restaurar dados` como ferramenta didática.
- Pendência externa: autenticação real exige servidor, banco de dados, sessão segura e criptografia adequada.

## Arquivos a registrar no próximo commit
- `index.html`
- `styles.css`
- `app.js`
- `LEIA-ME.txt`
- `AULA05_MAPEAMENTO_ISSUES.md`
