# Matriz de rastreabilidade

| Seção 00–10 | Repositório | Arquivo principal | Página pública | Verificação |
| --- | --- | --- | --- | --- |
| 00 Visão geral | docs | metodo-aeo.md | https://dapura.ia.br | links |
| 01 Identidade | semantica | README.md | https://dapura.ia.br | nome/handles |
| 02 Semântica | semantica | glossario.md, ontologia/wikidata.md | blog | termos |
| 03 Schema | schema | mapeamento.md, *.jsonld | home/faq/planos | JSON válido |
| 04 Conteúdo | blog | metodologia.md, fundamentos/, mercado/ | https://dapura.ia.br/blog/ | índice |
| 05 Grafo | knowledge-graph | entidade.md, nos/perfis-oficiais.md | perfis oficiais | sameAs |
| 06 Monitoramento | monitoring | perguntas-fixas.md, modelos/indicadores.md | artigo de medição | registro |
| 07 Presença | knowledge-graph | nos/perfis-oficiais.md | perfis dapuraaeo | consistência |
| 08 Planos | docs/schema | service.jsonld | https://dapura.ia.br/aeo/precos/ | preços públicos |
| 09 FAQ | schema | faq.jsonld | https://dapura.ia.br/faq/ | igual ao visível |
| 10 Governança | docs | governanca.md, arquitetura-wikidata.md | — | regras |

Templates: .github/ISSUE_TEMPLATE/correcao-documental.md e PULL_REQUEST_TEMPLATE.md. Sem segredos; sem item/marca externa de entidade.

## Complemento 28/12/2026
- Páginas públicas: https://github.com/dapuraaeo/docs/blob/main/paginas/inventario.csv
- Eixos/pilares: https://github.com/dapuraaeo/blog/blob/main/pilares/indice.csv
- Links editoriais: https://github.com/dapuraaeo/knowledge-graph/blob/main/grafos/ligacoes-editoriais.csv
- Observatório: https://dapura.ia.br/observatorio/
- Snapshots: https://github.com/dapuraaeo/schema/blob/main/snapshots/manifest.csv

## Complemento 29/12/2026
- Oferta publicada e condições contratuais públicas: https://github.com/dapuraaeo/docs/blob/main/paginas/oferta-publicada.md
- Cabeçalho fixo verificado: https://github.com/dapuraaeo/docs/blob/main/paginas/home.md
- Consistência do Service: https://github.com/dapuraaeo/schema/blob/main/mapeamento/consistencia-oferta.md

## Complemento 30/12/2026 — versão pública vigente
- Formulário de diagnóstico: https://github.com/dapuraaeo/docs/blob/main/paginas/aeo__auditoria.md
- Organização e novo canal Blogger: https://github.com/dapuraaeo/schema/blob/main/organization.jsonld · https://dapuraaeo.blogspot.com/
- Ordem documental da home e Painel à Vista: https://github.com/dapuraaeo/docs/blob/main/paginas/home.md · https://dapura.ia.br/#painel-a-vista
- Índice de prontidão declarado distinto de métricas observadas: https://github.com/dapuraaeo/monitoring/blob/main/indicadores-painel.md
- ZIPs históricos: registros das versões originais; a documentação e snapshots correntes prevalecem.

## R215 — arquitetura, navegação e intenção

R215 — 2026-12-31. HTML comparado à fonte R215; o estado HTTP das alterações depende de conferência pública. Esta referência não comprova indexação nem desempenho.

[Arquitetura semântica oficial](https://dapura.ia.br/aeo/entidade-e-wikidata/#arquitetura-semantica): 3 níveis, 16 eixos, 8 grafos, 51 relações tipadas, 172 registros conceituais e 81 QIDs distintos registrados; vínculo editorial não equivale à identidade Wikidata. [Catálogo de referências](https://dapura.ia.br/aeo/entidade-e-wikidata/#catalogo-81).

[Biblioteca temática](https://dapura.ia.br/blog/): 16 grupos (pilares), 41 subgrupos com âncoras próprias e 1.000 temas/lemas planejados, não artigos publicados. O [mapa único de subgrupos e exemplos de intenção](https://github.com/dapuraaeo/blog/blob/main/pilares/subgrupos.csv) organiza consultas de clientes como hipóteses editoriais, não volumes medidos.

[FAQ central](https://dapura.ia.br/faq/): 118 perguntas; 48 FAQs locais (3 em cada pilar) e 14 destaques na home. Não confundir as três contagens.

## R216 — rastreabilidade

[Fontes da revisão](https://github.com/dapuraaeo/docs/tree/main/paginas/evidencias-r216) · [Auditoria parcial QIDs](https://github.com/dapuraaeo/semantica/tree/main/wikidata/auditoria-r216) · [Manifesto de JSON-LD](https://github.com/dapuraaeo/schema/blob/main/snapshots/manifest.csv). A arquitetura permanece referência ao manual editorial; nenhum dado privado, credencial ou métrica de cliente integra o registro público.

## R221 — integração editorial do Blogger

[Rastreabilidade documental do Blogger](04-conteudo-blog/blogger.md).

Canal público complementar, mesma entidade institucional e taxonomia de 16 grupos/41 subgrupos; artigos originais, não cópia do site. [Indicadores de IA e AEO](https://dapuraaeo.blogspot.com/#indicadores) referenciam o Painel à Vista oficial. Sem alterações nos QIDs nem promessa de indexação ou resultados.
