# Avéola Odontologia

[← Portfólio](../../README.md) · [Abrir demonstração](https://aveola-odontologia.netlify.app/)

**Segmento:** Odontologia · **Hospedagem:** Netlify  
**Stack:** Astro 7.4.4 · TypeScript 5.9 · CSS

## Problema de negócio

Organizar tratamentos e orientar o visitante até a solicitação de avaliação.

## Solução e decisões técnicas

Componentes parametrizados, conteúdo tipado, galeria adaptativa, WebP dimensionado e diálogos por teclado.

## Interface publicada

<table><tr><td width="73%"><img src="assets/desktop.png" alt="Página inicial desktop" width="100%"></td><td width="27%"><img src="assets/mobile.png" alt="Página inicial mobile" width="100%"></td></tr><tr><td>Página inicial desktop</td><td>Página inicial mobile</td></tr></table>

## Fluxos demonstrativos

**Detalhe expansível de tratamento**

<img src="assets/detalhes.png" alt="Detalhe expansível de tratamento" width="760">

**Contato demonstrativo mobile**

<img src="assets/contato.png" alt="Contato demonstrativo mobile" width="300">

## Validação e limites

- 97 testes de configuração e 153/153 na matriz de navegador.
- Build e Astro Check aprovados.
- Sem ocorrências nas regras WCAG A/AA automatizadas da página inicial nos dois viewports testados.
- Agendamento, CRM e captação real não implementados.
- Commit de deploy coincide com o GitHub.

## Lighthouse na URL pública

| Perfil | Performance | Acessibilidade | Boas práticas | SEO | LCP | TBT | CLS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| desktop | 100 | 100 | 100 | 69 | 0,38 s | 0 ms | 0,000 |
| mobile | 99 | 100 | 100 | 69 | 1,81 s | 107 ms | 0,017 |

Chrome e Lighthouse 13.5.0, uma execução por perfil, com configurações de laboratório. As notas variam entre execuções. O modo noindex afeta a nota de SEO.

## Proveniência e escopo

Retratos e ambientes ilustrativos gerados para a demonstração. Newsreader e DM Sans sob SIL OFL. Para uma adoção comercial, o projeto exige materiais aprovados e verificação de profissionais, registros e indicadores.

Capturas do site publicado, sem envios externos. Dados e marcas demonstrativos.

Desenvolvi este projeto como demonstração comercial independente, não como trabalho contratado por cliente. Mantenho o código-fonte privado. Os resultados correspondem à validação de 26/11/2026; não repeti os testes e medições para preparar este showcase.
