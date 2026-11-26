# EIXO

[← Portfólio](../../README.md) · [Abrir demonstração](https://eixo-gslinq.netlify.app/)

**Segmento:** Moda e comércio · **Hospedagem:** Netlify  
**Stack:** Astro 7.4.10 · TypeScript 5.9 · CSS · Canvas

## Problema de negócio

Permitir descoberta de produtos e montagem de pedidos antes da conversa com a loja.

## Solução e decisões técnicas

12 produtos, cinco categorias, busca sem acentos, variantes, carrinho persistente, valores em centavos e prévia de WhatsApp. Canvas por rolagem com cache limitado e redução de movimento.

## Interface publicada

<table><tr><td width="73%"><img src="assets/desktop.png" alt="Catálogo desktop" width="100%"></td><td width="27%"><img src="assets/mobile.png" alt="Carrinho mobile" width="100%"></td></tr><tr><td>Catálogo desktop</td><td>Carrinho mobile</td></tr></table>

## Fluxos demonstrativos

**Detalhe de produto**

<img src="assets/produto.png" alt="Detalhe de produto" width="760">

**Prévia local do pedido**

<img src="assets/pedido.png" alt="Prévia local do pedido" width="300">

## Validação e limites

- 13/13 testes comerciais e de movimento; validação de 250 quadros, 38 imagens, 14 páginas e 660 referências.
- Build e Astro Check aprovados.
- Sem ocorrências nas regras WCAG A/AA automatizadas da página inicial nos dois viewports testados.
- Não há checkout financeiro, estoque ou frete integrados; mensagem sem destinatário real.
- Upload estático sem SHA de deploy; index recompilado coincide.

## Lighthouse na URL pública

| Perfil | Performance | Acessibilidade | Boas práticas | SEO | LCP | TBT | CLS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| desktop | 99 | 100 | 100 | 66 | 0,62 s | 6 ms | 0,019 |
| mobile | 97 | 100 | 100 | 66 | 2,15 s | 0 ms | 0,002 |

Chrome e Lighthouse 13.5.0, uma execução por perfil, com configurações de laboratório. As notas variam entre execuções. O modo noindex afeta a nota de SEO.

## Proveniência e escopo

Fotografias comerciais geradas para demonstração. Manrope e Barlow Condensed sob SIL OFL. O vídeo-fonte foi fornecido. A referência visual de terceiros permaneceu fora do repositório, e a mídia fornecida requer conferência de direitos para outro uso.

Capturas do site publicado, sem envios externos. Dados e marcas demonstrativos. Capturas de hero, vídeo, pôster e páginas completas foram omitidas por precaução quanto à origem da mídia.

Projeto independente de demonstração comercial, não trabalho contratado por cliente. Código-fonte privado. A auditoria foi realizada pelo agente de desenvolvimento em 26/11/2026; os testes e medições não foram reexecutados na preparação deste showcase.
