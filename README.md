# S1 — Score de Crédito com Explicabilidade (SHAP)
## Horizon | Portfólio de Ciência de Dados

## 1. Problema de Negócio

O Horizon é um sistema de cooperativas de crédito que oferece produtos financeiros como financiamento de veículos, crédito rural e consignado. A cada nova solicitação, a cooperativa precisa avaliar o risco de inadimplência do cooperado para decidir se aprova ou recusa o crédito.

Atualmente, essa avaliação pode ser demorada e sujeita a variações entre analistas. O desafio é construir um **modelo de score de crédito** que automatize essa decisão de forma:
- **Rápida**: de dias para segundos
- **Consistente**: sem viés humano entre analistas
- **Escalável**: capaz de processar milhares de solicitações simultâneas
- **Explicável**: em conformidade com exigências regulatórias

### Exigência Regulatória

A **Resolução CMN 4.557** e as normas do Banco Central exigem que instituições financeiras **expliquem as decisões de crédito** aos solicitantes. Modelos de "caixa-preta" não atendem a esse requisito.

Por isso, utilizamos **SHAP (SHapley Additive exPlanations)** para tornar o modelo interpretável, garantindo:
- Identificação das variáveis que mais influenciaram o score
- Direção do efeito de cada variável na decisão (aumenta ou reduz o risco?)
- Geração automatizada de comunicados de recusa em linguagem natural

## 2. Premissas Assumidas para a Análise

1. O dataset utilizado foi o **German Credit Dataset (UCI Machine Learning Repository)**, com 1.000 solicitações de crédito e 20 variáveis preditoras.
2. A variável alvo foi recodificada como binária: `0 = Bom Pagador` e `1 = Inadimplente`.
3. A base apresenta desbalanceamento de classes: 70% bons pagadores e 30% inadimplentes.
4. Variáveis categóricas foram codificadas com Label Encoding. Em produção, seria feita análise específica por cardinalidade.
5. A métrica principal de avaliação foi o **AUC-ROC**, por ser mais adequada em cenários de classes desbalanceadas.

## 3. Estratégia da Solução

### Análise Exploratória dos Dados (EDA)

![EDA](eda_credito.png)

1. Distribuição da variável alvo (bom pagador vs. inadimplente).
2. Comparação do valor do crédito e duração do empréstimo por classe.
3. Análise da idade por classe.
4. Taxa de inadimplência por saldo em conta corrente.
5. Taxa de inadimplência por finalidade do crédito.

### Modelagem — XGBoost

![Avaliação do Modelo](avaliacao_modelo_credito.png)

- Algoritmo: **XGBoost** com regularização L1/L2 e balanceamento de classes via `scale_pos_weight`.
- Validação cruzada estratificada com 5 folds.
- Avaliação no conjunto de teste com Curva ROC e Matriz de Confusão.

### Explicabilidade com SHAP

**Importância Global das Features:**

![SHAP Importância Global](shap_importancia_global.png)

**Direção e Magnitude dos Efeitos (Beeswarm):**

![SHAP Beeswarm](shap_beeswarm.png)

**Explicação Individual por Cooperado (Waterfall):**

![SHAP Waterfall](shap_waterfall_individual.png)

- Geração automatizada de **comunicado de recusa** em linguagem natural para o cooperado, atendendo à Resolução CMN 4.557.

## 4. Top 3 Insights de Dados

1. **Saldo em conta corrente é o principal fator de risco**: cooperados sem saldo ou com saldo negativo apresentam taxa de inadimplência significativamente superior à média.
2. **Empréstimos de longa duração elevam o risco**: quanto maior o prazo do financiamento, maior a probabilidade de inadimplência, independentemente do valor.
3. **Histórico de crédito desfavorável é o segundo maior preditor de inadimplência**, reforçando que comportamento passado é o melhor indicador de comportamento futuro em crédito.

## 5. Produto Final do Projeto

O produto final é um **notebook reproduzível** com o pipeline completo de score de crédito, incluindo:

- Carga direta do dataset da UCI (sem download manual)
- EDA com visualizações estratégicas
- Modelagem com XGBoost e validação cruzada
- Avaliação com AUC-ROC de **0.7975** (média em 5 folds)
- Explicabilidade global e individual com SHAP
- Geração automatizada de comunicados de recusa em conformidade com CMN 4.557

## 6. Conclusão

O objetivo do projeto foi construir um modelo de score de crédito interpretável que automatize decisões de concessão com base no perfil do cooperado. O modelo atingiu AUC-ROC médio de **0.7975** em validação cruzada, demonstrando boa capacidade discriminativa. A integração com SHAP garante que cada decisão possa ser explicada individualmente, atendendo aos requisitos regulatórios do Banco Central e da Resolução CMN 4.557.

## 7. Próximos Passos

1. **Feature engineering**: incluir variáveis comportamentais como variação de saldo, frequência de saques e histórico de relacionamento com a cooperativa.
2. **Calibração do modelo**: garantir que a probabilidade prevista reflita a taxa real de inadimplência.
3. **Monitoramento em produção**: implementar PSI (Population Stability Index) para detecção de data drift.
4. **Champion-Challenger**: comparar o novo modelo com o modelo atual em produção via A/B test.
5. **Modelos por segmento**: desenvolver modelos específicos para cada produto (crédito rural, consignado, financiamento de veículos).
6. **Conformidade com LGPD**: revisar o tratamento de dados sensíveis (renda, dívidas) para garantir conformidade com a Lei Geral de Proteção de Dados.
