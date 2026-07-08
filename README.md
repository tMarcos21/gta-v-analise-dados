# GTA V: Como um jogo de 2013 continua relevante em 2026?
### Análise de vendas globais e comportamento de jogadores | Projeto de Portfólio em Análise de Dados

---

## Sobre o projeto

Este é um projeto de portfólio desenvolvido após a conclusão da certificação **Google Data Analytics (Coursera)**, aplicando a metodologia **Ask → Prepare → Process → Analyze → Share → Act** a um estudo de caso do setor de games.

O objetivo é demonstrar, de ponta a ponta, o processo de um analista de dados: definição do problema de negócio, tratamento e modelagem dos dados, análise exploratória e estatística, e comunicação de insights acionáveis — usando as ferramentas trabalhadas no curso (SQL, Excel, Python/Pandas/NumPy, Tableau) e uma ferramenta adicional de mercado (Power BI).

---

## Sobre a base de dados — leia antes de tudo

A base usada (`gta_v_worldwide_sales_player_analytics_2013_2026.csv`, obtida no Kaggle) **é um dataset sintético/simulado para fins educacionais**, e não corresponde a números oficiais divulgados pela Rockstar Games ou Take-Two Interactive.

Evidências disso:
- Estrutura estatisticamente "perfeita demais" (contagem de linhas quase idêntica por ano/mês, zero duplicatas)
- Cobertura granular (por país, plataforma e mês) que nenhuma publisher divulga publicamente
- O período se estende até 2026, incluindo meses "futuros" em relação ao lançamento do jogo

**Como isso é tratado neste projeto:**
- Todos os números, gráficos e conclusões deste projeto são apresentados como **exercício analítico sobre dados simulados**, não como fatos reais sobre o desempenho comercial do GTA V.
- O valor do projeto está no **processo analítico** (como uma pergunta de negócio é respondida com dados), não na veracidade das cifras.
- Isso é declarado de forma explícita em toda documentação e apresentação do projeto, incluindo em eventuais entrevistas sobre o portfólio.

---

## 🎯 FASE 1 — ASK (Perguntar)

### Contexto de negócio (cenário fictício)
Para dar um propósito de negócio real ao projeto, assumo o papel de analista de dados contratado por um **estúdio fictício de games (chamado aqui de "Studio X")** que está planejando seu próximo título como serviço (games-as-a-service). A liderança quer entender **o que fez o GTA V sustentar receita e engajamento por 13 anos** para replicar os fatores de sucesso — e para onde direcionar investimento de marketing e liveops.

### Pergunta de negócio principal
> **Como o GTA V se manteve relevante e lucrativo por 13 anos após seu lançamento, e quais desses fatores podem orientar decisões de negócio para futuros lançamentos?**

### Sub-perguntas orientadoras
1. **Ciclo de vida da receita:** como vendas (unidades e receita bruta) evoluíram por ano/plataforma? Houve "segundos picos" e o que os causou (relançamentos em novas gerações de console, eventos promocionais)?
2. **Story Mode vs. GTA Online:** como a proporção de jogadores entre modo história e modo online mudou ao longo do tempo? O que isso revela sobre estratégias de retenção de longo prazo?
3. **Monetização recorrente:** qual a participação de DLCs e Shark Cards (microtransações) na receita total ao longo dos anos? Esse modelo é um fator explicativo da longevidade?
4. **Eventos e sazonalidade:** campanhas de marketing, eventos especiais (`major_sale_event`, `special_event`) e temporadas (feriados) têm correlação mensurável com picos de vendas e engajamento?
5. **Geografia e oportunidade:** quais mercados (por região, penetração de internet, GDP per capita) têm alta base de jogadores ativos mas baixa penetração de receita — ou seja, oportunidades de expansão?
6. **Satisfação e risco:** como `customer_rating` e `refund_rate_percentage` se comportam ao longo do tempo e por plataforma? Existe relação com preço/desconto?

### Stakeholders
- Diretoria de produto do "Watch Games" (decisão de investimento)
- Time de marketing e liveops (decisão de campanhas e eventos)
- Time de expansão internacional (decisão de mercados-alvo)

### Entregáveis esperados
- Relatório/dashboard interativo com os principais achados
- 3 a 5 recomendações de negócio, priorizadas por impacto potencial
- Documentação completa do processo (este repositório)

### Critérios de sucesso da análise
- Cada sub-pergunta respondida com pelo menos um gráfico/métrica de suporte
- Recomendações conectadas diretamente a um dado ou padrão encontrado (não opinião solta)
- Reprodutibilidade: qualquer pessoa consegue rodar os scripts/queries e chegar aos mesmos resultados

---

## Roteiro completo de fases

### FASE 2 — PREPARE (Preparar)
**Objetivo:** garantir que os dados são confiáveis, íntegros e bem documentados antes de qualquer análise.

| Tarefa | Ferramenta |
|---|---|
| Inventário de colunas, tipos de dados e dicionário de dados | Excel |
| Verificação de integridade (linhas duplicadas, chaves únicas `transaction_id`) | Excel / SQL |
| Avaliação de licença e origem (ROCCC: Reliable, Original, Comprehensive, Current, Cited) | Documentação (README) |
| Backup do dataset original (nunca editar o arquivo bruto) | — |

**Entregável:** `data_dictionary.xlsx` + seção "Avaliação ROCCC" no README

---

### FASE 3 — PROCESS (Processar / Limpar)
**Objetivo:** limpar, padronizar e estruturar os dados para análise.

| Tarefa | Ferramenta |
|---|---|
| Tratamento de nulos em `major_sale_event` e `special_event` (substituir por "Sem Evento", não excluir linhas) | Excel (Localizar/Substituir, Tabela Dinâmica exploratória) |
| Padronização de tipos (datas, categorias, moedas) | Python (Pandas) |
| Conversão de todas as receitas para USD usando `exchange_rate_to_usd` (checagem de consistência) | Python (Pandas/NumPy) |
| Criação de colunas calculadas: receita total (DLC + Shark Card + base), % online vs story mode, ticket médio por região | Python (Pandas/NumPy) |
| Detecção de outliers em preço, desconto e refund rate | Python (NumPy, boxplots) |
| Modelagem simples em tabelas normalizadas (fato vendas + dimensão país/plataforma/tempo) | SQL (criação de tabelas e views) |
| Documentação de cada transformação (log de limpeza) | Markdown/README |

**Entregável:** `clean_gta_v_data.csv` + script `process_data.py` + `cleaning_log.md`

---

### FASE 4 — ANALYZE (Analisar)
**Objetivo:** explorar os dados para responder às sub-perguntas da fase ASK.

| Análise | Ferramenta principal |
|---|---|
| Série temporal de receita e unidades vendidas (2013–2026), por plataforma | SQL (agregações `GROUP BY` ano/plataforma) + Python (visualização) |
| Evolução Story Mode vs GTA Online (tendência, ponto de inflexão) | Python (Pandas) |
| Participação de DLC/Shark Card na receita total, por ano | SQL / Excel (Tabela Dinâmica) |
| Correlação entre eventos/marketing e picos de vendas | Python (Pandas + correlação estatística) |
| Segmentação de países por potencial de mercado (jogadores ativos x GDP per capita x penetração de internet) | Python (clustering simples ou quadrantes) + Excel |
| Análise de satisfação (rating) x desconto x refund rate | SQL + Python |

**Entregável:** notebook Jupyter `analysis.ipynb` com achados documentados + queries SQL (`queries.sql`)

---

### FASE 5 — SHARE (Compartilhar)
**Objetivo:** comunicar os achados de forma visual e acessível para stakeholders não técnicos.

| Entregável | Ferramenta |
|---|---|
| Dashboard interativo principal (KPIs de receita, jogadores, filtros por ano/região/plataforma) | **Tableau** |
| Segunda versão do dashboard (para demonstrar versatilidade entre ferramentas de mercado) | **Power BI** |
| Resumo executivo de 1 página com os principais números | Excel ou PDF |
| Apresentação dos achados (storytelling de dados) | Slides (opcional) |

**Entregável:** link público do dashboard Tableau Public + arquivo `.pbix` (Power BI) + `executive_summary.pdf`

---

### FASE 6 — ACT (Agir) — opcional, mas valoriza o portfólio
**Objetivo:** transformar os achados em recomendações de negócio concretas.

- Lista de 3–5 recomendações priorizadas (ex: "expandir marketing em mercados com alta base de jogadores ativos e baixa monetização")
- Para cada recomendação: dado de suporte, impacto estimado, nível de confiança
- Próximos passos sugeridos (que outros dados seriam necessários para validar a recomendação)

**Entregável:** seção final do README ou do resumo executivo

---

## Stack de ferramentas por fase

| Fase | Ferramentas |
|---|---|
| Prepare | Excel |
| Process | Python (Pandas, NumPy), SQL |
| Analyze | SQL, Python (Pandas, NumPy) |
| Share | Tableau, Power BI, Excel |

---

## Estrutura do repositório

```
gta-v-analysis-portfolio/
├── README.md
├── data/
│   ├── raw/                  # dataset original, nunca editado
│   └── processed/            # dataset limpo
├── data_dictionary.xlsx
├── cleaning_log.md
├── notebooks/
│   └── analysis.ipynb
├── sql/
│   └── queries.sql
├── dashboards/
│   ├── tableau_dashboard.twbx
│   └── powerbi_dashboard.pbix
└── reports/
    └── executive_summary.pdf
```

---

## Autor
Marcos da Silva Pereira Teixeira — em transição de carreira para Análise de Dados
Certificação: Google Data Analytics Professional Certificate (Coursera)
