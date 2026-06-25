# 📦 DataCo Smart Supply Chain — Painel de SLA & Eficiência Logística

> **Portfólio de Aprendizado em Power BI** · 1º Projeto · Nível Iniciante–Intermediário

---

## 🎓 Ficha do Projeto de Aprendizado

> Esta seção existe porque acredito que **transparência sobre o processo de aprendizado** é tão importante quanto o resultado final. Recrutadores e colegas merecem entender não só *o que* foi feito, mas *como* e *o que ficou para evoluir*.

### 1. 🎯 Objetivos de Aprendizado

Os conceitos que este projeto teve como foco praticar e consolidar:

- **Power Query (ETL):** Compreender o processo de limpeza, transformação e normalização de dados brutos, resolvendo problemas na raiz e não nas medidas
- **Modelagem Star Schema:** Aplicar na prática a arquitetura dimensional (Fato + Dimensões), criando relacionamentos corretos e eficientes
- **DAX — Fundamentos:** Desenvolver medidas básicas de forma autônoma (DIVIDE, CALCULATE, AVERAGE, COUNTROWS com FILTER)
- **DAX — Avançado:** Compreender o comportamento de fórmulas mais complexas, com auxílio de IA como ferramenta de aprendizado acelerado
- **Storytelling com Dados:** Estruturar um relatório com narrativa clara, direcionado a personas específicas (CEO e COO), indo além de um simples conjunto de gráficos

### 2. ⏱️ Tempo de Execução

**Total: ~12 horas**

| Fase | Horas | Descrição |
|------|-------|-----------|
| 🔍 Pesquisa e Definição | 4h | Análise do dataset, estudo da literatura acadêmica, definição do escopo e pivotagem para SLA |
| 🧱 Estrutura e Modelagem | 3h | ETL no Power Query, construção do Star Schema e criação das medidas DAX |
| 🎨 Interface Visual | 5h | Design das abas, escolha e configuração dos visuais, paleta de cores e formatação condicional |

### 3. 📋 Autoavaliação de Resultados

**O que foi bem:**
O storytelling funcionou como planejado — a separação entre a visão estratégica do CEO e o diagnóstico tático do COO ficou clara e intencional. Os visuais escolhidos (Árvore de Decomposição, Mapa de Calor, Gráfico de Linhas de Tendência) foram adequados para as perguntas de negócio que o projeto se propôs a responder.

**O que ainda está em desenvolvimento:**
A curva de aprendizado do DAX ainda apresenta fricção natural: por dominar Excel em nível avançado, a lógica de contexto de linha e filtro do motor Vertipaq exige uma mudança de mentalidade que é gradual. As medidas básicas foram desenvolvidas de forma autônoma; as avançadas, com apoio de IA — o que considero parte legítima do processo de aprendizado moderno.

**Surpresa positiva:**
A modelagem Star Schema foi a parte mais fluida do projeto. A experiência anterior com relacionamentos em bancos de dados Access tornou os conceitos de chaves primárias, chaves estrangeiras e cardinalidade `1:*` bastante intuitivos.

**Próximos passos pessoais:**
Aprofundar o entendimento do contexto de filtro no DAX e desenvolver medidas de Time Intelligence de forma autônoma.

---

## 📌 Sobre o Projeto

Este projeto é um estudo de caso de **Business Intelligence aplicado à logística**, construído sobre o dataset público **DataCo Smart Supply Chain** (disponível no Kaggle). O objetivo foi transformar uma base de dados bruta e "achatada" de mais de 44 colunas em um **modelo analítico dimensional**, entregando painéis executivos voltados para dois perfis de usuário distintos: o **CEO** (visão macro) e o **COO** (diagnóstico operacional).

> ⚠️ **Nota de Governança:** Após pesquisa da literatura acadêmica do dataset, foi identificado que os dados financeiros funcionam como ambiente de **simulação estruturada**, sem aleatoriedade real. Por isso, o escopo foi pivotado para **Métricas de Entrega e Auditoria de SLA**, área onde o dataset possui precisão científica.

---

## 🎯 Perguntas de Negócio Respondidas

| # | Pergunta | Persona |
|---|----------|---------|
| 1 | Qual é o nosso índice geral de pontualidade (SLA %)? | CEO |
| 2 | As modalidades de frete premium (*Same Day*, *First Class*) realmente cumprem os prazos? | CEO |
| 3 | Em quais mercados globais (LATAM, Europa, APAC) a taxa de atraso é mais crítica? | CEO |
| 4 | Quais regiões, estados e categorias de produto concentram os maiores gargalos? | COO |
| 5 | Existe alguma categoria de produto com padrão sistemático de atraso? | COO |

---

## 🗂️ Estrutura do Relatório

O relatório é dividido em **duas abas** com design no estilo **Corporate Modern Executive** (fundo cinza claro `#F8F9FA`, cards brancos, tipografia limpa):

### 🏢 Aba 1 — Painel Executivo de SLA (Visão CEO)

Desenvolvida para a **alta liderança**, foca na saúde global da operação de entregas.

- **Cards KPI:** Total de Pedidos · Taxa de Atraso · Taxa de Pontualidade · Lead Time Médio · Tempo Máximo de Atraso · Razão Real/Combinado
- **Segmentador Temporal:** Filtro por ano (2015–2018)
- **Gráfico de Colunas:** Taxa de Atraso por mês — detecta padrões de sazonalidade
- **Gráfico de Linhas:** Média de Tempo de Entrega Real vs. Combinado por modalidade de frete — auditoria de custo-benefício
- **Barras Horizontais:** Taxa de atraso por mercado global — orienta decisões de investimento em infraestrutura

![Painel Executivo — Visão CEO](assets/painel_ceo.png)
*Aba 1: KPIs de SLA, evolução mensal de atrasos e comparativo por modalidade de frete e mercado global.*

### 🛠️ Aba 2 — Diagnóstico de Gargalos Operacionais (Visão COO)

Desenvolvida para o **Diretor de Operações**, focada em análise de causa-raiz.

- **Segmentadores Dinâmicos:** Mercado · Categoria · Modalidade de Embarque
- **Matriz com Mapa de Calor:** Categorias de produto vs. Taxa de Atraso por mercado, com formatação condicional gradiente (vermelho = crítico, verde = saudável)
- **Árvore de Decomposição:** Drilldown hierárquico `Mercado → Região → País → Estado → Modalidade de Frete → Categoria`, permitindo identificar exatamente onde o SLA quebra

![Diagnóstico Operacional — Visão COO](assets/painel_coo.png)
*Aba 2: Mapa de calor por categoria/mercado e Árvore de Decomposição para análise de causa-raiz dos atrasos.*

---

## 🧱 Modelagem de Dados (Star Schema)

O projeto exigiu a **desconstrução de uma Flat Table** em um modelo dimensional completo, seguindo as melhores práticas da Microsoft:

```
                        ┌─────────────────┐
                        │   dCalendario   │
                        │  (Dimensão Tempo)│
                        └────────┬────────┘
                                 │
┌──────────┐    ┌────────────────▼───────────────────┐    ┌───────────┐
│ dCliente │◄───│             fVendas                │───►│ dProduto  │
│(Dim.Clnt.)│    │         (Tabela Fato)              │    │(Dim. Prod.)│
└──────────┘    └────────────────┬───────────────────┘    └───────────┘
                                 │
                        ┌────────▼────────┐
                        │   dGeografia    │
                        │  (Dim. Geo.)    │
                        └─────────────────┘
```

| Tabela | Tipo | Descrição |
|--------|------|-----------|
| `fVendas` | Fato | Pedidos, datas, dias de entrega planejados/reais, risco de atraso |
| `dCliente` | Dimensão | Dados cadastrais dos clientes (sem redundância na fato) |
| `dProduto` | Dimensão | Categorias, departamentos, preços de produto |
| `dGeografia` | Dimensão | Mercado, região, país, estado, cidade |
| `dCalendario` | Dimensão Tempo | Hierarquia Ano → Trimestre → Mês, criada via DAX |
| `Medidas` | Tabela de Medidas | Todas as métricas DAX centralizadas (boas práticas) |

---

## 📐 Métricas DAX Criadas

Todas as medidas estão centralizadas na tabela dedicada `Medidas`, seguindo boas práticas de governança:

```dax
-- Índice de Pontualidade
TaxaPontualidade(%) =
    DIVIDE(
        COUNTROWS(FILTER(fVendas, fVendas[late_delivery_risk] = "false")),
        [Despachos]
    )

-- Taxa de Atraso
TaxaAtraso(%) =
    DIVIDE(
        COUNTROWS(FILTER(fVendas, fVendas[late_delivery_risk] = "true")),
        [Despachos]
    )

-- Lead Time Médio Real
'Tempo de Entrega' = AVERAGE(fVendas[shipping_days_real])

-- Média de Dias de Atraso (apenas pedidos com atraso)
'Média Dias de Atraso' =
    CALCULATE(
        AVERAGE(fVendas[delivery_delay_days]),
        fVendas[delivery_delay_days] > 0
    )

-- Razão Real vs. Planejado
'Média Delay Planejado/Real' =
    DIVIDE(
        AVERAGE(fVendas[shipping_days_real]),
        AVERAGE(fVendas[shipping_days_scheduled])
    )
```

---

## ⚙️ Desafios Técnicos Superados (ETL & Data Cleansing)

### 1. 🌐 Conflito de Regionalidade na Importação
A base de dados usa o padrão americano (`.` como separador decimal). No sistema com configuração em Português, o Power BI interpretou o ponto como **separador de milhar**, gerando falsa inflação nos campos financeiros — `399.98` era lido como `39.998`, ou seja, os valores eram multiplicados por dezenas de milhares.

**O problema tinha duas camadas:**

- **Camada 1 — Tipo de dado:** A primeira tentativa foi alterar o tipo da coluna com base em **Localidade (`en-US`)** no Power Query, forçando o motor a interpretar o `.` como decimal. Isso corrigiu a leitura do separador, mas os valores ainda chegavam ao modelo com escala incorreta.
- **Camada 2 — Escala residual:** Mesmo após a correção de localidade, o Power Query persistia em interpretar os valores numa escala errada. A solução final foi aplicar uma **divisão por 10.000.000** diretamente na coluna, dentro do Power Query, normalizando os valores para a grandeza correta antes de entrarem no modelo.

> 💡 **Aprendizado:** Problemas de regionalidade em dados importados podem ter múltiplas camadas. A correção de localidade resolve o *tipo* do dado, mas pode não resolver a *escala* — sendo necessário combinar as duas abordagens.


### 2. 🔑 Relacionamentos Puros no Star Schema
A tabela fato original continha chaves duplicadas que impediam relacionamentos `1:*`. Foi necessário aplicar remoção rigorosa de duplicatas nas chaves primárias de cada dimensão para garantir integridade referencial.

### 3. 🔍 Senso Crítico sobre a Fonte de Dados
Após análise da literatura acadêmica do DataCo Smart Supply Chain, identificou-se que os dados financeiros são **simulados sem aleatoriedade real**, tornando análises de lucratividade estatisticamente inválidas. O escopo foi pivotado para análise de **SLA e eficiência operacional**, onde o dataset é preciso.

---

## 🛠️ Stack & Ferramentas

| Ferramenta | Uso |
|------------|-----|
| **Power BI Desktop** | Desenvolvimento do relatório e modelo semântico |
| **Power Query (M)** | ETL, limpeza e normalização dos dados |
| **DAX** | Criação de todas as métricas e dimensão de calendário |
| **Formato `.pbip`** | Versionamento dos arquivos via Git (formato texto/JSON) |

---

## 📊 Dataset

- **Nome:** DataCo Smart Supply Chain for Big Data Analysis
- **Fonte:** [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
- **Tamanho:** ~180.519 registros de pedidos
- **Cobertura:** Global (LATAM, Europa, APAC, América do Norte, África)
- **Período:** 2015 – 2018

---

## 🧠 Lições Aprendidas

- ✅ **Star Schema primeiro:** A modelagem dimensional é o alicerce — sem ela, qualquer medida DAX fica comprometida
- ✅ **Resolver na raiz:** Correções de qualidade de dados devem ser feitas no Power Query, nunca "escondidas" nas medidas
- ✅ **Conhecer os dados:** Entender a origem e limitações do dataset evitou análises financeiras inválidas e salvou o escopo do projeto
- ✅ **Design orientado a persona:** Separar painéis por perfil de usuário (CEO vs. COO) tornou o relatório muito mais útil e focado

---

## 📁 Estrutura do Repositório

```
📁 DataCo/
├── 📄 README.md                      # Documentação do projeto
├── 📁 assets/                        # Prints dos dashboards (CEO e COO)
│   ├── 🖼️ painel_ceo.png
│   └── 🖼️ painel_coo.png
├── 📄 Relatório DataCo.pbip          # Arquivo de entrada do projeto
├── 📁 Relatório DataCo.SemanticModel/ # Modelo semântico (tabelas, medidas, relacionamentos)
│   └── definition/
│       ├── tables/                   # fVendas, dCliente, dProduto, dGeografia, dCalendario, Medidas
│       └── relationships.tmdl        # Relacionamentos do Star Schema
└── 📁 Relatório DataCo.Report/       # Definição visual das páginas
```

---

## 👤 Autor

**Edigr** — Em processo de transição de carreira para Análise de Dados.
Este é o **1º projeto** desenvolvido como parte do portfólio de aprendizado em Power BI.

> *"O maior aprendizado deste projeto não foi técnico — foi ter senso crítico sobre os dados antes de construir qualquer visualização."*

---

*⭐ Se este projeto foi útil para o seu aprendizado, deixe uma estrela no repositório!*
