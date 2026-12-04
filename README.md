# Inteligência Tributária — Sefin Palmas

Projeto acadêmico desenvolvido no âmbito do Projeto Integrador (Eixo II — BIINAR/UFT), com a proposta de criar uma ferramenta de apoio à análise e à priorização da dívida ativa do município de Palmas-TO.

>Este projeto é um MVP experimental, desenvolvido para fins acadêmicos. Os scores apresentados servem apenas como apoio à organização das filas de cobrança. O sistema não toma decisões por conta própria, não realiza protestos nem cobranças automáticas e não está em uso na Prefeitura de Palmas.

## Sobre o projeto

A gestão da dívida ativa envolve muitos registros e, geralmente, equipes com tempo e recursos limitados. Por isso, definir quais casos devem ser analisados primeiro é um desafio. Uma priorização baseada apenas no tempo da dívida ou na localização do imóvel pode acabar prejudicando grupos de menor renda, sem necessariamente trazer melhores resultados para a arrecadação.

Para estudar esse problema, trabalhamos com uma base experimental de **20.000 registros**. Desse total, **16.604 contribuintes estavam ativos**, com uma dívida somada de aproximadamente **R$ 65,26 milhões**.

O trabalho buscou responder a duas questões:

1. Qual é a propensão relativa de um contribuinte voltar a ficar inadimplente no próximo exercício?
2. Entre os contribuintes que já estão na dívida ativa, quais apresentam maior potencial relativo de regularização?

Além da construção dos modelos, tivemos a preocupação de deixar o processo rastreável, respeitar a LGPD e reduzir possíveis distorções socioeconômicas. Um cuidado importante foi garantir que os registros de beneficiários do **IPTU Social** fossem retirados da fila preditiva de cobrança.

## O que foi desenvolvido

O repositório reúne as entregas das Sprints 2 a 5, organizadas para a apresentação final:

- **Banco de dados e estruturas (`src/dados/` e `src/estruturas/`):** modelo relacional em SQLite, organizado na 3ª Forma Normal, consultas de validação e implementações de Tabela Hash, Max-Heap e grafo territorial.
- **Pipeline de aprendizado de máquina (`src/pipeline_sprint5.py`):** etapas de limpeza dos dados, anonimização com hash SHA-256, retirada de variáveis que poderiam funcionar como indicadores indiretos de renda ou território (`setor_urbano`, `faixa_renda_setor`, `distancia_centro_km` e `iptu_social`), reweighting e ajuste dos limiares.
- **Proteção social e explicabilidade (`src/salvaguardas.py` e `src/explicabilidade.py`):** regra que impede que os 1.393 registros do IPTU Social sejam incluídos na fila de cobrança e geração de explicações em linguagem simples para os scores, considerando o Art. 20 da LGPD.
- **Interfaces (`app/mvp_sefin.py` e `web/`):** painel de testes feito em Streamlit e portal web com mapa de Palmas, simulador de cenários e documentos de governança, incluindo o Model Card e o RIA.

## Resultados

### Desempenho dos modelos

Na avaliação, usamos o Random Forest e dividimos os dados de forma estratificada: 70% para treino (14.000 registros), 15% para validação (3.000) e 15% para teste (3.000).

- **Inadimplência (3.000 registros no teste):** recall de **70,3%**, F1-score de **66,6%** e ROC-AUC de **0,695**. Para comparação, a Regressão Logística obteve ROC-AUC de 0,710 e a Árvore de Decisão, 0,691.
- **Recuperabilidade (3.321 devedores ativos):** recall de **74,1%**, F1-score de **67,1%** e ROC-AUC de **0,667**.

Os resultados são moderados e precisam ser interpretados dentro das limitações da base utilizada. Por isso, os modelos foram pensados como ferramentas de apoio à análise, e não como substitutos da avaliação feita pelos servidores.

### Equidade e proteção social

Durante a Sprint 4, identificamos que o modelo selecionava contribuintes de baixa renda em uma proporção muito maior do que contribuintes de alta renda. Na Sprint 5, retiramos variáveis territoriais que poderiam servir como indicadores indiretos de renda e ajustamos os pesos do treinamento.

Com essas mudanças, a diferença entre as taxas de seleção dos grupos de baixa e alta renda caiu de **56,9 para 1,6 pontos percentuais**:

| Grupo | Sprint 4 | Sprint 5 |
|---|---:|---:|
| Baixa renda | 78,9% | 54,4% |
| Média renda | 47,2% | 53,3% |
| Alta renda | 22,0% | 52,8% |

Também implementamos uma trava para os registros do **IPTU Social**. Com ela, **1.393 registros — 6,97% da base —** são retirados da fila preditiva antes da etapa de classificação. Esses casos ficam direcionados para revisão cadastral e atendimento social.

### Variáveis mais relevantes para o modelo

Sem utilizar bairro ou faixa de renda, o Random Forest se apoiou principalmente em informações do histórico fiscal do imóvel. As variáveis com maior importância foram:

1. Quantidade de exercícios inadimplentes nos últimos cinco anos: **29,4%**
2. Valor consolidado da dívida: **20,3%**
3. Tempo de inadimplência em dias: **13,4%**
4. Valor anual do IPTU: **9,0%**
5. Valor venal do imóvel: **8,0%**

Esses percentuais representam a importância das variáveis no modelo; não significam que elas expliquem, isoladamente, a situação de cada contribuinte.

## Como executar

### Portal web

O portal pode ser aberto diretamente no navegador, sem instalação de dependências. Ele reúne filtros da carteira, ranking, mapa de calor de Palmas — com visualização urbana, clara e de satélite — e documentos de auditoria, como o Model Card e o RIA.

```bash
git clone https://github.com/seu-usuario/inteligencia-tributaria-palmas.git
cd inteligencia-tributaria-palmas

# Abra o arquivo no navegador
open web/portal_integrado_transparencia_palmas.html
```

No Windows, também é possível abrir o arquivo HTML diretamente pelo Explorador de Arquivos.

### Pipeline Python e painel Streamlit

Para executar o pipeline e o painel, é necessário ter Python instalado. Depois, execute:

```bash
python -m venv .venv

# Linux/macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate

pip install pandas numpy scikit-learn streamlit pytest

# Testes das estruturas de dados
pytest src/estruturas/test_estruturas.py

# Pipeline da Sprint 5
python src/pipeline_sprint5.py

# Painel Streamlit
streamlit run app/mvp_sefin.py
```

## Estrutura do projeto

```text
├── app/
│   └── mvp_sefin.py                                # Painel experimental em Streamlit
├── docs/
│   ├── Model_Card_FaseFinal.md                     # Documentação do modelo
│   ├── RIA_LGPD_FaseFinal.md                       # Avaliação de impacto e riscos
│   └── LIMITACOES.md                               # Limitações identificadas
├── src/
│   ├── dados/                                      # Schema SQLite, banco e CSVs
│   ├── estruturas/                                 # Hash, Max-Heap, grafo e testes
│   ├── pipeline_sprint5.py                         # Treinamento e geração dos scores
│   ├── salvaguardas.py                             # Regra de proteção do IPTU Social
│   └── explicabilidade.py                          # Explicações dos resultados
└── web/
    └── portal_integrado_transparencia_palmas.html  # Portal web e mapa
```

## Limitações

O projeto tem algumas limitações que precisam ser consideradas na leitura dos resultados:

- **Ausência de série histórica anual:** a base não possui uma coluna de ano ou exercício. Por isso, não foi possível fazer uma validação temporal (*out-of-time*); utilizamos uma divisão estratificada dos dados.
- **Mapa por setor:** a base contém os nomes dos oito setores urbanos, mas não os polígonos oficiais do GeoPalmas. Assim, o mapa utiliza centróides de referência e apresenta intensidade proporcional, sem mostrar a localização individual de contribuintes.
- **Uso acadêmico:** antes de uma possível utilização pela Sefin Palmas, seria necessário integrar os dados com as fontes oficiais pertinentes, realizar avaliação jurídica e de conformidade com a LGPD e acompanhar o desempenho do modelo ao longo do tempo.

## Autores

Projeto desenvolvido na **Universidade Federal do Tocantins (UFT)**, no **BIINAR — Eixo II, 2026/2**.

- Fernanda dos Reis
- João Pedro Monteiro
- Arthur Ryan
