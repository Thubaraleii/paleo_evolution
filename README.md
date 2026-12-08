# Modelo Evolutivo — Taió Plumbing System

Animação 3D interativa da colocação das rochas intrusivas de Taió (SC) num bloco cortado. Versão 1.0.

**Acesso:** https://thubaraleii.github.io/paleo_evolution/modelo_evolutivo.html

> A sequência mostrada é uma **hipótese de trabalho**, ainda sem observação que a confirme.

## Sequência

| Etapa | Conteúdo |
|---|---|
| 0 | Pacote sedimentar, antes do magmatismo |
| 1 | Câmaras magmáticas na base, uma de cada grupo |
| 2 | Baixo-Ti sobe em quatro degraus: dique e depois soleira em cada um (Itararé, Rio Bonito, Irati e a parte mais rasa) |
| 3 | Alto-Ti repete a subida em degraus |
| 4 | Alto-Ti: fingers |
| 5 | Erosão até o relevo atual |

## Funcionalidades

- Rodar, pausar, arrastar a linha do tempo, pular para uma etapa e mudar a velocidade.
- Corte pelos dois centros, Norte–Sul, Leste–Oeste ou sem corte, com posição e lado ajustáveis.
- Vistas oblíqua, perfil e planta; rotação opcional; modo “Ver por dentro”.
- Português e inglês, retorno ao hub, referências e termos de uso.

## O que é dado e o que é esquema

| Elemento | Natureza |
|---|---|
| Posição em planta, contornos e relevo atual | Base cartográfica do projeto |
| Classe Ti em polígonos com amostra | Geoquímica |
| Classe Ti nos demais polígonos | Atribuída por associação |
| Fontes diferentes para Alto-Ti e Baixo-Ti | Interpretação do autor |
| Diques em profundidade | Inferidos |
| Câmaras magmáticas, condutos, soleiras profundas, formas e profundidades | Esquemáticos |
| Ordem de colocação (Baixo-Ti e depois Alto-Ti; subida em degraus de dique e soleira; fingers) | **Hipótese de trabalho** |
| Tempos, avanço do magma e brilho | Recurso visual, sem escala de tempo |
| Rocha acima do relevo atual e a erosão | Esquemáticas, sem espessura medida |
| Texturas de rocha | Geradas por inteligência artificial, ilustrativas |

Nas faces do bloco aparecem projetados corpos próximos (até 9 km de cada lado do corte e 7 km atrás das laterais). A figura não serve para medir espessuras nem profundidades.

## Uso

Abrir `modelo_evolutivo.html` em um navegador com WebGL. A biblioteca three.js é carregada de CDN, por isso é preciso ter internet. O arquivo tem cerca de 13 MB. O parâmetro `?t=` abre a animação parada em um instante (de 0 a 12.6).

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `modelo_evolutivo.html` | Produto autocontido (geometria e texturas embutidas) |
| `index.html` | Redireciona para o produto |
| `LICENSE` | Licença |

A geometria é gerada no Blender e a página é montada por scripts Python do projeto de modelagem.

## Referências

1. Milani, E. J.; Melo, J. H. G.; Souza, P. A.; Fernandes, L. A.; França, A. B. (2007). Bacia do Paraná. *Boletim de Geociências da Petrobras*, 15(2), 265–287.
2. Schneider, R. L.; Mühlmann, H.; Tommasi, E.; Medeiros, R. A.; Daemon, R. F.; Nogueira, A. A. (1974). Revisão estratigráfica da Bacia do Paraná. In: *Anais do 28º Congresso Brasileiro de Geologia*, Porto Alegre, SBG, 1, 41–65.
3. Frank, H. T.; Gomes, M. E. B.; Formoso, M. L. L. (2009). Review of the areal extent and the volume of the Serra Geral Formation, Paraná Basin, South America. *Pesquisas em Geociências*, 36(1), 49–57.
4. Peate, D. W. (1997). The Paraná–Etendeka Province. In: Mahoney, J. J.; Coffin, M. F. (eds.), *Large Igneous Provinces*. AGU Geophysical Monograph 100, 217–245.
5. Peate, D. W.; Hawkesworth, C. J.; Mantovani, M. S. M. (1992). Chemical stratigraphy of the Paraná lavas (South America): classification of magma types and their spatial distribution. *Bulletin of Volcanology*, 55, 119–139.
6. Bellieni, G. et al. (1984). High- and low-TiO₂ flood basalts from the Paraná plateau (Brazil): petrology and geochemical aspects bearing on their mantle origin. *Neues Jahrbuch für Mineralogie, Abhandlungen*, 150, 273–306.

## Licença e uso

Código: MIT. Produtos gerados (página e figuras): CC BY 4.0, com atribuição ao autor. Dados de terceiros mantêm as licenças e os termos das fontes originais. O material é interpretativo, fornecido “como está”, e não substitui estudo geológico de detalhe.

## Créditos e fontes de dados

- Levantamento de campo e geoquímica do autor.
- CPRM/SGB — Mapa Geológico de Santa Catarina 1:500.000.
- three.js (MIT).

## Como citar

JESUS, A. H. de. Modelo Evolutivo — Taió, versão 1.0. 2026. Taió Plumbing System, UFSC. Disponível em: https://thubaraleii.github.io/paleo_evolution/modelo_evolutivo.html.

## Autoria

Afonso Henrique de Jesus — Mestrado em Geologia, UFSC.
