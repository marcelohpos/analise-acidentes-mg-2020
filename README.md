# Análise Estratégica de Acidentes nas Rodovias de MG (2020)

Um estudo sobre causas, padrões e fatores de risco dos acidentes ocorridos nas rodovias federais de Minas Gerais em 2020, desenvolvido como parte do processo seletivo da **EstatMG** (empresa júnior de Estatística da UFMG).

> 📄 **Relatório completo:** veja a versão renderizada em [`docs/index.html`](docs/index.html) ou o notebook em [`notebooks/analise_acidentes_mg_2020.ipynb`](notebooks/analise_acidentes_mg_2020.ipynb).
> 📊 **Dashboard:** [`dashboard/dashboard_acidentes.pbix`](dashboard/dashboard_acidentes.pbix) (Power BI)

## Objetivo

Avaliar as principais causas de acidentes, mapear os tipos de ocorrência e as rodovias mais críticas e entender os padrões temporais e meteorológicos envolvidos, gerando *insights* para ações de prevenção e fiscalização. O ano de 2020 é particularmente singular por marcar o início da pandemia de COVID-19, e a análise considera esse contexto.

## Principais conclusões

- **Efeito da pandemia:** o volume de acidentes caiu a partir de fevereiro de 2020, atingindo o mínimo em abril, no início das medidas de restrição de circulação, com retomada gradual ao longo do ano e picos nos meses de férias (janeiro e dezembro).
- **Fatalidades concentradas:** enquanto acidentes em geral se distribuem por todas as principais rodovias do estado, os acidentes fatais se concentram na Região Metropolitana de Belo Horizonte e nos trechos mais movimentados da BR-381 e da BR-040.
- **Frequência ≠ risco:** colisão traseira e saída de pista dominam em volume, mas **colisão frontal** e **atropelamento de pedestre** têm as maiores taxas de gravidade — são os tipos com maior probabilidade de desfecho trágico.
- **Pista simples é mais perigosa:** um **teste de permutação** rejeitou a hipótese nula de ausência de associação entre tipo de pista e gravidade (p-valor extremamente baixo), e **bootstrap** (5.000 reamostragens) confirmou que a taxa de gravidade em pista simples está em um patamar consistentemente superior ao de pista dupla.
- **Padrões temporais:** pico principal entre 16h e 19h, pico secundário de manhã (6h–7h) e vale na madrugada (2h–5h). Colisões típicas de congestionamento concentram-se de dia; colisão frontal e atropelamento de pedestre ganham peso à noite. No fim de semana, o perfil muda: saídas de pista e capotamentos aumentam proporcionalmente.
- **Clima muda o perfil de risco:** em chuva e neblina, cresce drasticamente a participação de saídas de pista (perda de controle); em céu claro, predomina a colisão traseira, típica de tráfego denso.

![Evolução mensal de acidentes em MG em 2020](images/evolucao_mensal.png)

![Frequência vs. risco por tipo de acidente](images/frequencia_vs_risco.png)

![Distribuição de acidentes ao longo do dia](images/distribuicao_horaria.png)

## Dashboard (Power BI)

Visão geral com 6.432 acidentes, 14 mil envolvidos, 8.132 feridos e 514 mortos, taxa de gravidade por tipo de acidente e por tipo de pista, evolução mensal e distribuição por dia da semana e fase do dia.

![Dashboard de acidentes em Power BI](images/dashboard_powerbi.png)

## Metodologia

1. **Limpeza e preparação** — remoção de linhas com dados faltantes, padronização de variáveis categóricas (dia da semana, BR em formato de 3 dígitos), refinamento temporal (hora inteira e fase do dia recalculada) e criação das variáveis de risco `acidente_grave` (morto ou ferido grave) e `acidente_fatal`.
2. **Análise descritiva** — evolução mensal, mapas de calor geográficos (Folium) de todos os acidentes vs. apenas fatais, composição de desfechos por tipo de acidente, taxa de gravidade vs. impacto absoluto.
3. **Inferência estatística** — teste de permutação e bootstrap para comparar a gravidade entre pista simples e dupla.
4. **Análises temporais e meteorológicas** — gráfico polar por hora do dia, heatmap de tipo de acidente × fase do dia, comparação dias úteis × fim de semana e perfil por condição meteorológica.
5. **Síntese estratégica** — matriz frequência × risco para priorização de ações de mitigação.

## Tecnologias

- **Python** — pandas, NumPy, matplotlib, seaborn, Folium
- **Power BI** — dashboard interativo
- **Quarto/Jupyter** — relatório reproduzível

## Estrutura do repositório

```
├── data/
│   └── Acidentes_2020.xlsx          # Base de dados utilizada
├── notebooks/
│   └── analise_acidentes_mg_2020.ipynb
├── dashboard/
│   └── dashboard_acidentes.pbix     # Dashboard em Power BI
├── docs/
│   └── index.html                   # Relatório renderizado (GitHub Pages)
├── images/                          # Gráficos de destaque
└── requirements.txt
```

## Como reproduzir

```bash
git clone https://github.com/marcelohpos/analise-acidentes-mg-2020.git
cd analise-acidentes-mg-2020
pip install -r requirements.txt
jupyter notebook notebooks/analise_acidentes_mg_2020.ipynb
```

## Fonte dos dados

Dados abertos da **Polícia Rodoviária Federal (PRF)** — registros de acidentes em rodovias federais, recorte de Minas Gerais, ano de 2020.

## Autor

**Marcelo Henrique Pereira Oliveira e Silva** — estudante de Ciência de Dados na UFMG
[LinkedIn](https://www.linkedin.com/in/marcelo-henrique-pereira-oliveira-e-silva-192204398) · [GitHub](https://github.com/marcelohpos)
