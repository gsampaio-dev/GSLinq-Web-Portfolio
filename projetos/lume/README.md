# Lume Premium

[← Portfólio](../../README.md) · [Abrir demonstração](https://gs-linq-lume-premium.netlify.app/)

**Segmento:** Confeitarias · **Hospedagem:** Netlify  
**Stack:** HTML · CSS · JavaScript

## Problema de negócio

Apresentar um cardápio artesanal e simular a composição de um pedido.

## Solução e decisões técnicas

12 produtos, seis categorias, busca, detalhes, seleção persistente, quantidades e total ilustrativo; configuração de marca separada e mídia WebP.

## Interface publicada

<table><tr><td width="73%"><img src="assets/desktop.png" alt="Especialidades desktop" width="100%"></td><td width="27%"><img src="assets/mobile.png" alt="Seleção mobile" width="100%"></td></tr><tr><td>Especialidades desktop</td><td>Seleção mobile</td></tr></table>

## Fluxos demonstrativos

**Cardápio filtrado**

<img src="assets/cardapio.png" alt="Cardápio filtrado" width="760">

**Detalhe de produto**

<img src="assets/produto.png" alt="Detalhe de produto" width="760">

## Validação e limites

- node --check aprovado nos três scripts; sem suíte automatizada no código entregue.
- Site estático sem etapa de build ou typecheck.
- axe: divergência entre texto visível e nome acessível (impacto serious): dois elementos em cada viewport, nos links de marca.
- WhatsApp e delivery informativos; pedido, pagamento e entrega reais não implementados.
- Upload estático sem SHA de deploy; HTML, CSS e três JS comparados.

## Lighthouse na URL pública

| Perfil | Performance | Acessibilidade | Boas práticas | SEO | LCP | TBT | CLS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| desktop | 100 | 100 | 100 | 66 | 0,50 s | 30 ms | 0,000 |
| mobile | 93 | 100 | 100 | 66 | 2,11 s | 240 ms | 0,001 |

Chrome e Lighthouse 13.5.0, uma execução por perfil, com configurações de laboratório. As notas variam entre execuções. O modo noindex afeta a nota de SEO.

## Proveniência e escopo

Imagens de produto geradas para o showcase. Fontes sob SIL OFL. O vídeo fornecido e o pôster derivado constam do registro de origem da entrega, com uso público posterior condicionado à conferência dos direitos do vídeo, cuja licença independente não acompanha os arquivos.

Capturas do site publicado, sem envios externos. Dados e marcas demonstrativos. Capturas de hero, vídeo, pôster e páginas completas foram omitidas por precaução quanto à origem da mídia.

Projeto independente de demonstração comercial, não trabalho contratado por cliente. Código-fonte privado. A auditoria foi realizada pelo agente de desenvolvimento em 26/11/2026; os testes e medições não foram reexecutados na preparação deste showcase.
