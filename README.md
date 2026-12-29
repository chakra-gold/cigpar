# cigpar v1.0.0

App web em [Meteor](https://www.meteor.com/) (Blaze, FlowRouter e contas de usuário) para pedir pesquisas a partir de
um cadastro, com saldo de créditos. O usuário logado faz um novo cadastro e escolhe o tipo de pesquisa (Criminal ou
Completa), acompanha o histórico e os detalhes de cada pedido e vê o saldo. A área de admin cuida de empresas,
usuários, vendas, pesquisas e configurações gerais.

## Recap (2019)

- O projeto inteiro chegou em 11/04/2019: o commit inicial e um segundo commit ("cigpar1") com o app completo, os
  assets do tema em `public/`, a documentação do web service (`Documento_WebService_v3.pdf`) e uma planilha de
  exemplos (`Exemplos D-PRocesso.xlsx`).
- **Estado:** parado, sem commits desde 11/04/2019.

## Estrutura

- `both/models/`: coleções do Mongo usadas no cliente e no servidor (empresas, documentos, configuração, cadastros,
  vendas, pesquisas e usuários).
- `client/`: layouts, navegação e telas (`views/`), incluindo a área `views/admin/`.
- `lib/`: rotas (`router/routes.js`), configuração das contas e helpers.
- `server/`: inicialização e configuração de contas e e-mail.
- `public/`: assets do tema e imagens.

## Rodar

```bash
$ meteor
```

O repositório não traz a pasta `.meteor/` (lista de pacotes e versão do Meteor), então o comando acima só funciona
depois de recriar essa pasta com os pacotes que o código usa.
