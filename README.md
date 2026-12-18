# Call Me Maybe: eficiência de operadores (Projeto Final)

Projeto final do bootcamp de Análise de Dados da TripleTen.

**Objetivo:** sinalizar, para investigação, os operadores com indicadores de baixa eficiência em um serviço de telefonia virtual, para que os supervisores saibam onde olhar primeiro.

**O que fiz:** limpeza dos dados com decisões justificadas, indicadores ponderados pelo volume de chamadas (chamadas perdidas, tempo de espera e chamadas de saída), regra de triagem, testes de hipóteses com correção de Holm, análise de sensibilidade dos limites e apresentação.

## 📊 Principais resultados

- 69 de 801 operadores avaliados (8,6%) sinalizados pela regra de triagem para investigação. A regra é triagem, não diagnóstico.
- 99,5% das chamadas recebidas perdidas não tinham operador atribuído, o que aponta um problema de distribuição de chamadas, não só de desempenho individual.

**Dashboard:** [Call Me Maybe: operadores ineficientes (Tableau Public)](https://public.tableau.com/app/profile/julia.rocha1408/viz/CallMeMaybe-OperadoresIneficientesProjetoFinalTripleTen/PainelCallMeMaybe)

## 🚀 Tecnologias

- Python: pandas, NumPy, Matplotlib, SciPy
- Testes de hipóteses com correção de Holm
- Tableau Public
- Jupyter Notebook
- Ambiente usado: Python 3.9 (plataforma da TripleTen)

## 📁 Estrutura

```
.
├── README.md
├── call_me_maybe_analise.ipynb   # análise completa, com resultados salvos
└── operadores_indicadores.csv    # indicadores por operador usados no dashboard
```

## ▶️ Como rodar

O notebook já está salvo com todos os resultados, então dá para ler a análise direto aqui no GitHub.

Para executar de novo na sua máquina:

```bash
git clone https://github.com/juliagabriellerocha-lgtm/call-me-maybe-operadores.git
cd call-me-maybe-operadores
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook call_me_maybe_analise.ipynb
```

Os dados originais (`telecom_dataset_us.csv` e `telecom_clients_us.csv`) foram fornecidos pela TripleTen e não estão neste repositório. O notebook lê esses arquivos na pasta `/datasets/`; para rodar localmente, coloque os CSVs nessa pasta ou ajuste os caminhos nas células de carregamento.

## ⚠️ Limitações e próximos passos

- A regra é uma triagem para investigação, não um diagnóstico nem motivo de punição.
- Os testes mostram associação, não causa: a correlação entre volume e espera não prova lentidão individual.
- Quando uma hipótese não foi rejeitada, não foi detectada diferença nas condições analisadas. Isso não prova que os grupos sejam iguais.
- Próximo passo: validar a lista com os supervisores, considerando função, tipo de chamada e contexto de cada operador, e acompanhar mensalmente a lista e a parcela de perdas sem operador.

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/juliarocha-comercial) | juliagabriellerocha@outlook.com
