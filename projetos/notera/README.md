# Nótera Odontologia

[← Portfólio](../../README.md) · [Abrir demonstração](https://notera-odontologia.netlify.app/)

**Segmento:** Odontologia · **Hospedagem:** Netlify  
**Stack:** Astro 7.4.4 · TypeScript 5.9 · CSS

## Problema de negócio

Apresentar o percurso de atendimento e tornar as opções de cuidado fáceis de consultar.

## Solução e decisões técnicas

Base odontológica reaproveitada com configuração tipada, identidade distinta, componentes e diálogos acessíveis por teclado.

## Interface publicada

<table><tr><td width="73%"><img src="assets/desktop.png" alt="Página inicial desktop" width="100%"></td><td width="27%"><img src="assets/mobile.png" alt="Página inicial mobile" width="100%"></td></tr><tr><td>Página inicial desktop</td><td>Página inicial mobile</td></tr></table>

## Fluxos demonstrativos

**Detalhe de tratamento**

<img src="assets/detalhes.png" alt="Detalhe de tratamento" width="760">

**Contato demonstrativo mobile**

<img src="assets/contato.png" alt="Contato demonstrativo mobile" width="300">

## Validação e limites

- 82 testes de configuração e 207/207 na matriz de navegador.
- Build e Astro Check aprovados.
- Sem ocorrências nas regras WCAG A/AA automatizadas da página inicial nos dois viewports testados.
- Agendamento, gestão de pacientes e captação real dependem de implementação adicional.
- Commit documental posterior ao deploy; index recompilado idêntico.

## Lighthouse na URL pública

| Perfil | Performance | Acessibilidade | Boas práticas | SEO | LCP | TBT | CLS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| desktop | 100 | 100 | 100 | 69 | 0,56 s | 0 ms | 0,006 |
| mobile | 98 | 100 | 100 | 69 | 1,73 s | 135 ms | 0,005 |

Chrome e Lighthouse 13.5.0, uma execução por perfil, com configurações de laboratório. As notas variam entre execuções. O modo noindex afeta a nota de SEO.

## Proveniência e escopo

Imagens e perfis conceituais são ilustrativos. Manrope e Source Sans 3 sob SIL OFL. As imagens de referência arquivadas na documentação de engenharia têm finalidade comparativa.

Capturas do site publicado, sem envios externos. Dados e marcas demonstrativos.

Desenvolvi este projeto como demonstração comercial independente, não como trabalho contratado por cliente. Mantenho o código-fonte privado. Os resultados correspondem à validação de 26/11/2026; não repeti os testes e medições para preparar este showcase.
