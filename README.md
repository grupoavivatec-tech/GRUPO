# LP Avivatec · "Pergunte aos seus dados"

Landing page no mesmo visual da `/agentes-ia/` (cores, fontes e logos), **sem formulário**: o formulário vem do RD Station.

## Arquivos

```
lp-avivatec-dados/
├── index.html
├── css/style.css
└── fonts/        ← opcional: fontes Ember Modern (.woff2)
```

- **Logos e imagem de compartilhamento** são carregados direto de `https://www.avivatec.com.br/agentes-ia/` (os mesmos arquivos da página original).
- **Fontes:** o CSS procura primeiro em `fonts/` e depois em `https://www.avivatec.com.br/agentes-ia/fonts/`. Se o servidor da Avivatec não liberar as fontes para outro domínio, copie para `fonts/` estes arquivos da `/agentes-ia/`:
  - EmberModernDisplay-Regular.woff2
  - EmberModernDisplay-Medium.woff2
  - EmberModernText-Regular.woff2
  - EmberModernText-Medium.woff2
  - EmberModernSemiMono-Regular.woff2

## Formulário do RD Station

No `index.html`, procure `id="rd-form"` (cartão "Agende um diagnóstico", à direita do hero) e cole o código de incorporação do RD **dentro** dessa div. O aviso pontilhado some sozinho. Todos os botões "Agendar diagnóstico" apontam para `#formulario`.

## Cores (tokens da referência)

| Uso | Hex |
|---|---|
| Preto | `#000000` |
| Off-white (seções) | `#F5F3EF` |
| Rodapé | `#EDE9E3` |
| Laranja (CTA) | `#FF6200` |
| Laranja hover | `#FF7A28` |
| Amarelo | `#F3C300` |
| Cinzas | `#1B1A18` `#3A3936` `#5F5B55` `#7E7A72` `#AEAAA2` `#CEC9C0` `#E3DFD9` |

Não incluídos: script de medição (`medicao.js`) e banner de cookies da página original.
