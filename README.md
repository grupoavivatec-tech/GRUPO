# LP Avivatec · "Pergunte aos seus dados"

Landing page no mesmo visual da `/agentes-ia/` (cores, fontes e logos), **sem formulário**: o formulário vem do RD Station.

## Estrutura

```
lp-avivatec-dados/
├── index.html
├── css/
│   └── style.css
├── assets/          ← copiar da /agentes-ia/
│   ├── logo-avivatec.svg
│   ├── logo-ingram-branco.svg
│   └── og.jpg
├── ds/logo/         ← copiar da /agentes-ia/
│   ├── aws-logo-mono-black.svg
│   └── aws-logo-mono-white.svg
└── fonts/           ← copiar da /agentes-ia/
    ├── EmberModernDisplay-Regular.woff2
    ├── EmberModernDisplay-Medium.woff2
    ├── EmberModernText-Regular.woff2
    ├── EmberModernText-Medium.woff2
    └── EmberModernSemiMono-Regular.woff2
```

As pastas `assets/`, `ds/logo/` e `fonts/` usam **os mesmos nomes e caminhos** da página original. Basta copiar esses arquivos do repositório/servidor da `/agentes-ia/` para cá, sem renomear nada.

> Se as fontes não forem copiadas, a página cai para Helvetica/Arial e o visual fica diferente da referência.

## Formulário do RD Station

No `index.html`, procure por `id="rd-form"` (cartão "Agende um diagnóstico", à direita do hero).
Cole o código de incorporação do RD **dentro** dessa div. O aviso pontilhado some sozinho.

Todos os botões "Agendar diagnóstico" já apontam para `#formulario`.

## Cores (tokens da referência)

| Token | Hex |
|---|---|
| Preto | `#000000` |
| Off-white (seções) | `#F5F3EF` |
| Rodapé | `#EDE9E3` |
| Laranja (CTA) | `#FF6200` |
| Laranja hover | `#FF7A28` |
| Amarelo | `#F3C300` |
| Cinzas | `#1B1A18` `#3A3936` `#5F5B55` `#7E7A72` `#AEAAA2` `#CEC9C0` `#E3DFD9` |

## O que ficou de fora

- Script de medição (`assets/medicao.js`) e banner de cookies da página original. Se quiser o mesmo rastreamento, inclua o script antes de `</body>`.
