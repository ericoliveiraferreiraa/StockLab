# Area de cadastro e login

## Objetivo e escopo

A tela oferece uma entrada demonstrativa para o painel StockLab: alternancia entre **Entrar** e **Criar conta**, cadastro local, abertura da aplicacao e encerramento da sessao. A interface avisa que a conta fica no navegador e nao oferece seguranca para dados reais.

O quadro do Trello fornecido inclui um cartao que indica login como fora do escopo. Assim, esta funcionalidade e documentada como uma extensao demonstrativa existente, nao como requisito aprovado nem como autenticacao de producao. Confirmar o escopo antes de evolui-la.

## Fluxo

1. Ao abrir a aplicacao sem sessao na aba, o formulario de login e exibido.
2. Em **Criar conta**, a pessoa informa nome, e-mail e senha com no minimo seis caracteres.
3. O sistema grava apenas nome e e-mail em `localStorage`, inicia uma sessao da demonstracao em `sessionStorage`, limpa o formulario e mostra o painel.
4. Em **Entrar**, o sistema procura a conta pelo e-mail no navegador atual. Se encontrar e a senha digitada tiver pelo menos seis caracteres, abre o painel.
5. **Sair da conta** remove a sessao da aba e retorna ao formulario de login.

## Validacoes observaveis

- Nome e e-mail nao podem ficar vazios no cadastro; o campo e-mail usa validacao HTML de formato.
- A senha deve ter pelo menos seis caracteres, validacao HTML e verificacao adicional no JavaScript.
- O login exige que exista conta local com o e-mail informado.
- O codigo **nao compara a senha de login com a senha usada no cadastro**. A senha nao e armazenada, portanto qualquer senha com seis ou mais caracteres funciona para o e-mail cadastrado. Esse comportamento e aceitavel apenas como demonstracao sem autenticacao.

## Persistencia

| Dado | Armazenamento | Chave/escopo |
|---|---|---|
| Nome e e-mail demonstrativos | `localStorage` | `stocklab.demo.account.v15` |
| Sessao demonstrativa | `sessionStorage` | `stocklab.demo.session.v15`, limitada a aba |
| Senha | Nao armazenada | Existe apenas durante o preenchimento do formulario |

O catalogo e o historico de movimentos ficam em outra chave de `localStorage`; o login nao protege esses dados. A conta tambem nao tem sincronizacao nem isolamento por usuario.

## Limites e riscos

- Nao existe backend, banco de dados, hash/verificacao de senha, recuperacao de conta, expiracao de sessao ou controle de acesso no servidor.
- O aviso de demonstracao nao transforma o armazenamento local em armazenamento seguro; qualquer pessoa com acesso ao perfil do navegador pode consultar ou alterar dados.
- A sessao depende do armazenamento da aba. Fechar a aba pode encerrar a sessao; a conta local permanece ate que os dados do navegador sejam removidos.
- A acao **Restaurar dados** restaura apenas produtos e movimentacoes; nao apaga a conta nem a sessao.
- Nao usar e-mail, senha ou informacoes pessoais reais.

## Validacao manual sugerida

1. Abrir a aplicacao sem sessao e confirmar que o formulario de login aparece.
2. Criar uma conta demonstrativa e confirmar a entrada no painel.
3. Sair; entrar com o mesmo e-mail e uma senha de seis caracteres (isso demonstra a limitacao, nao uma autenticacao valida).
4. Fechar e reabrir a aba para observar o comportamento da sessao e confirmar que a conta local continua disponivel.
5. Restaurar os dados e confirmar que catalogo/movimentos voltam aos valores iniciais sem excluir a conta.

Nao ha testes automatizados de autenticacao no repositorio; esta lista e um roteiro manual, nao evidencia de execucao.
