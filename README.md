# Alimenta ReNova — ponte de recuperação de senha

Página estática que conecta o link enviado por e-mail pelo backend ao app nativo Alimenta ReNova.

Ela é publicada em `https://alimenta-renova.github.io/renova-reset/` pelo GitHub Pages e não possui backend, dependências ou etapa de build.

## Fluxo

```mermaid
sequenceDiagram
    participant App as App
    participant API as Backend Django
    participant Mail as E-mail
    participant Page as GitHub Pages
    App->>API: POST /api/password-reset/
    API->>Mail: link com uid e token
    Mail->>Page: abre /renova-reset/?uid=...&token=...
    Page->>App: deep link com os mesmos parâmetros
    App->>API: POST /api/password-reset-confirm/
```

`index.html` preserva toda a query string, monta um link com o esquema `renova://`, atualiza o link manual da página e tenta redirecionar automaticamente.

## Contrato atual e lacuna conhecida

O backend aponta para:

```text
https://alimenta-renova.github.io/renova-reset/?uid=<uid>&token=<token>
```

A tela do app que consome os parâmetros está em `src/app/forgot-password.tsx`, portanto o caminho coerente seria:

```text
renova://forgot-password?uid=<uid>&token=<token>
```

O HTML atual usa `renova://reset-password`, e não há rota `reset-password` no Expo Router. Assim, a página está publicada, mas o fluxo não está compatível ponta a ponta na baseline de 14 de agosto de 2026.

## Desenvolvimento e validação

Sirva a pasta por HTTP; não dependa apenas de abrir o arquivo diretamente:

```bash
python -m http.server 8080
```

Valide:

1. parâmetros `uid` e `token` permanecem intactos;
2. o link manual e o redirecionamento usam a mesma URL;
3. o app instalado reconhece o scheme e o pathname;
4. cold start e app em background chegam à tela correta;
5. token inválido/expirado é tratado pelo app sem aparecer em logs.

O token na URL é sensível e de uso único. Não adicione analytics, recursos remotos ou logs que capturem a query string.

## Publicação

O GitHub Pages está configurado para servir a raiz da branch `main`. O desenvolvimento ocorre em branch baseada em `dev`, com PR para `dev`; a publicação exige depois o fluxo de release acordado de `dev` para `main`.

Não faça push direto em `dev` ou `main`. Use commits semânticos pequenos e um PR por contexto.
