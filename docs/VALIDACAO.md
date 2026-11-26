# Validação consolidada

Auditoria de 26/11/2026, realizada pelo agente de desenvolvimento no ambiente local e nos sites publicados. Resultados reportados no pacote original e organizados neste showcase; não houve nova execução dos testes nesta preparação.

## Lighthouse 13.5.0

| Projeto | Performance D/M | Acessibilidade D/M | Boas práticas D/M | SEO D/M |
| --- | --- | --- | --- | --- |
| [Avéola Odontologia](../projetos/aveola/README.md) | 100 / 99 | 100 / 100 | 100 / 100 | 69 / 69 |
| [Nótera Odontologia](../projetos/notera/README.md) | 100 / 98 | 100 / 100 | 100 / 100 | 69 / 69 |
| [AURA](../projetos/aura/README.md) | 77 / 77 | 100 / 100 | 100 / 100 | 69 / 69 |
| [Amora Vet](../projetos/amora-vet/README.md) | 74 / 71 | 100 / 100 | 100 / 100 | 69 / 69 |
| [EIXO](../projetos/eixo/README.md) | 99 / 97 | 100 / 100 | 100 / 100 | 66 / 66 |
| [Lume Premium](../projetos/lume/README.md) | 100 / 93 | 100 / 100 | 100 / 100 | 66 / 66 |

Uma execução por perfil em Chrome, condições de laboratório. As notas podem variar. Todos os sites possuem bloqueio deliberado de indexação; isso afeta SEO. O axe detectou divergências de nome acessível em AURA e Lume, apesar da nota Lighthouse de acessibilidade 100. São verificações distintas; não se declara conformidade integral WCAG.

## Verificação por projeto

| Projeto | Testes e build | Correspondência com produção |
| --- | --- | --- |
| Avéola Odontologia | Build e Astro Check; 97 testes de configuração e 153/153 na matriz de navegador. | Commit de deploy coincide com o GitHub. |
| Nótera Odontologia | Build e Astro Check; 82 testes de configuração e 207/207 na matriz de navegador. | Commit documental posterior ao deploy; index recompilado idêntico. |
| AURA | Build e Astro Check; 16/16 testes unitários de configuração e orçamento. | Commit de deploy coincide com o GitHub. |
| Amora Vet | Build e Astro Check; Regressão passou na repetição: 24 verificações e 12 combinações de rota/largura; script V3.1 com 16 verificações e seis layouts. | Upload direto V3.1.0; index reproduzido e rotas estáticas comparadas. |
| EIXO | Build e Astro Check; 13/13 testes comerciais e de movimento; validação de 250 quadros, 38 imagens, 14 páginas e 660 referências. | Upload estático sem SHA de deploy; index recompilado coincide. |
| Lume Premium | node --check aprovado nos três scripts; sem suíte automatizada no código entregue. | Upload estático sem SHA de deploy; HTML, CSS e três JS comparados. |

## Escopo dos testes

Nos seis sites, os viewports de 1440 × 900 e 390 × 844 retornaram HTTP 200, sem erros de console/página, falhas HTTP de recursos ou overflow horizontal nos estados principais observados. As interações foram exercitadas com dados de exemplo, bloqueando envios externos. O HTML inicial dos seis sites coincidiu byte a byte com o build local ou HTML estático original. Isso não equivale a uma verificação integral de todos os ativos em todos os sites.

A regressão de Amora Vet interrompeu inicialmente em uma espera por imagens e passou na repetição. Não foram testados todos os navegadores, dispositivos físicos ou leitores de tela. Não foram alterados os deployments.

## Evidências e privacidade

O pacote original contém 85 PNGs e 27 documentos. Este showcase seleciona quatro capturas de cada site: um estado desktop, um mobile e dois estados complementares. Os arquivos foram copiados sem alteração dos pixels. Foram omitidas capturas de hero e páginas completas dos quatro projetos com mídia fornecida de direitos pendentes, bem como gravações e arquivos de vídeo. A captura de AURA teve o selo flutuante do Netlify ocultado pelo agente durante a captura, não no deployment.

Não são divulgados caminhos locais, remotes privados, identificadores administrativos de deploy, código-fonte ou dados reais de clientes. Licenças e direitos não foram independentemente confirmados.
