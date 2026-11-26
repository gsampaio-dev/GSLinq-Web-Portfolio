# AURA

[← Portfólio](../../README.md) · [Abrir demonstração](https://gs-linq-aura-dj-demo.netlify.app/)

**Segmento:** DJs e eventos · **Hospedagem:** Netlify  
**Stack:** Astro 7.4.12 · TypeScript 6.0 · CSS

## Problema de negócio

Qualificar solicitações de orçamento antes do primeiro contato.

## Solução e decisões técnicas

Configuração centralizada, orçamento em três etapas com validação e revisão, galeria e controles de mídia; dados em memória.

## Interface publicada

<table><tr><td width="73%"><img src="assets/desktop.png" alt="Apresentação de serviços desktop" width="100%"></td><td width="27%"><img src="assets/mobile.png" alt="Etapa de contato mobile" width="100%"></td></tr><tr><td>Apresentação de serviços desktop</td><td>Etapa de contato mobile</td></tr></table>

## Fluxos demonstrativos

**Etapa de evento**

<img src="assets/evento.png" alt="Etapa de evento" width="760">

**Revisão do orçamento**

<img src="assets/revisao.png" alt="Revisão do orçamento" width="760">

## Validação e limites

- 16/16 testes unitários de configuração e orçamento.
- Build e Astro Check aprovados.
- axe: divergência entre texto visível e nome acessível (impacto serious): cinco elementos desktop, quatro mobile, incluindo marca e galeria.
- WhatsApp e Netlify Forms dependem de configuração; não há reserva real nem envio de formulário.
- Commit de deploy coincide com o GitHub.

## Lighthouse na URL pública

| Perfil | Performance | Acessibilidade | Boas práticas | SEO | LCP | TBT | CLS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| desktop | 77 | 100 | 100 | 69 | 0,52 s | 544 ms | 0,003 |
| mobile | 77 | 100 | 100 | 69 | 1,63 s | 962 ms | 0,005 |

Chrome e Lighthouse 13.5.0, uma execução por perfil, com configurações de laboratório. As notas variam entre execuções. O modo noindex afeta a nota de SEO.

## Proveniência e escopo

Fotografias sob licença Pexels, com autores e origem em /creditos. Manrope sob SIL OFL. O vídeo foi fornecido para o showcase, com pôster extraído. Confirme os direitos antes de redistribuir a mídia em outro contexto.

Capturas do site publicado, sem envios externos. Dados e marcas demonstrativos. O selo flutuante Netlify foi ocultado somente nas capturas pelo agente; a medição foi feita no site publicado. Capturas de hero, vídeo, pôster e páginas completas foram omitidas por precaução quanto à origem da mídia.

Projeto independente de demonstração comercial, não trabalho contratado por cliente. Código-fonte privado. A auditoria foi realizada pelo agente de desenvolvimento em 26/11/2026; os testes e medições não foram reexecutados na preparação deste showcase.
