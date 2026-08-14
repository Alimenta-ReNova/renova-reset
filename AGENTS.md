# Orientações para a ponte de recuperação

## Escopo

Este repositório só transfere `uid` e `token` do GitHub Pages para um deep link. Não implemente formulário de senha, validação de token ou chamada da API aqui; essas responsabilidades pertencem ao app e ao backend.

## Contrato cruzado

Antes de mudar o link, confirme em conjunto:

- URL gerada por `backend/core/views.py`;
- `scheme` em `react-ecommerce-interface/app.json`;
- pathname existente em `react-ecommerce-interface/src/app`;
- leitura de `uid` e `token` pela tela;
- origem/branch configurada no GitHub Pages.

Atualize o README e a documentação central quando o contrato mudar.

## Segurança

- não registre nem envie a query string a terceiros;
- não adicione analytics sem uma revisão explícita do risco;
- não exponha token em mensagens de erro;
- preserve encoding dos parâmetros ao construir a URL.

## Validação

Teste por servidor HTTP e em build nativo instalado. Navegador web sozinho não valida custom schemes.

## Git

- branch baseada em `dev`;
- commits semânticos pequenos;
- PR para `dev`;
- publicação só pelo fluxo de release para `main`, pois GitHub Pages serve essa branch.
