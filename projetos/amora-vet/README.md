# Amora Vet

[← Portfólio](../../README.md) · [Abrir demonstração](https://amoravet.pages.dev/)

**Segmento:** Veterinária e pet shop · **Hospedagem:** Cloudflare Pages  
**Stack:** Astro 7.4.11 · TypeScript 5.9 · CSS

## Problema de negócio

Orientar tutores e estruturar uma solicitação de atendimento veterinário.

## Solução e decisões técnicas

Configuração tipada por clínica, módulos e espécies; calendário conforme fuso e horário de funcionamento; revisão editável e pet shop demonstrativo.

## Interface publicada

<table><tr><td width="73%"><img src="assets/desktop.png" alt="Apresentação por espécies desktop" width="100%"></td><td width="27%"><img src="assets/mobile.png" alt="Solicitação de atendimento mobile" width="100%"></td></tr><tr><td>Apresentação por espécies desktop</td><td>Solicitação de atendimento mobile</td></tr></table>

## Fluxos demonstrativos

**Revisão do atendimento**

<img src="assets/revisao.png" alt="Revisão do atendimento" width="760">

**Consulta demonstrativa de produto**

<img src="assets/pet-shop.png" alt="Consulta demonstrativa de produto" width="760">

## Validação e limites

- Regressão passou na repetição: 24 verificações e 12 combinações de rota/largura; script V3.1 com 16 verificações e seis layouts.
- Build e Astro Check aprovados.
- Sem ocorrências nas regras WCAG A/AA automatizadas da página inicial nos dois viewports testados.
- Horários são preferências, não vagas disponíveis; estoque, prontuário, pagamentos e agendamento real não implementados.
- Upload direto V3.1.0; index reproduzido e rotas estáticas comparadas.

## Lighthouse na URL pública

| Perfil | Performance | Acessibilidade | Boas práticas | SEO | LCP | TBT | CLS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| desktop | 74 | 100 | 100 | 69 | 0,64 s | 633 ms | 0,032 |
| mobile | 71 | 100 | 100 | 69 | 2,76 s | 919 ms | 0,000 |

Chrome e Lighthouse 13.5.0, uma execução por perfil, com configurações de laboratório. As notas variam entre execuções. O modo noindex afeta a nota de SEO.

## Proveniência e escopo

Fotos Pexels com créditos em FONTES-E-LICENCAS.md. Os retratos ilustram perfis fictícios e não implicam endosso. Fontes sob SIL OFL. O vídeo e seus derivados vieram de material fornecido, com direitos para reutilização a conferir.

Capturas do site publicado, sem envios externos. Dados e marcas demonstrativos. Capturas de hero, vídeo, pôster e páginas completas foram omitidas por precaução quanto à origem da mídia. A primeira regressão interrompeu em uma espera por imagens; a repetição passou.

Projeto independente de demonstração comercial, não trabalho contratado por cliente. Código-fonte privado. A auditoria foi realizada pelo agente de desenvolvimento em 26/11/2026; os testes e medições não foram reexecutados na preparação deste showcase.
