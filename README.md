# Finance Forecast App

Notebook: `gastos_mensais_lstm_forecast.ipynb`

Este repositório contém um notebook que simula dados de gastos mensais e utiliza um modelo LSTM simples para prever o gasto do próximo mês. Também inclui visualizações interativas (Plotly) e está preparado para execução local.

## Conteúdo
- `gastos_mensais_lstm_forecast.ipynb` — notebook principal
- `requirements.txt` — dependências Python

## Requisitos
- Python 3.8+ (recomendado 3.10+)
- Git

## Como rodar localmente (Windows PowerShell)
1. Abra um terminal na pasta do projeto:

```powershell
cd "C:\Users\flord\OneDrive\Documentos\finance_forecast_app"
```

2. Crie e ative um ambiente virtual (opcional, recomendado):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Instale as dependências:

```powershell
pip install -r requirements.txt
```

4. Abra o notebook (Jupyter Lab/Notebook):

```powershell
jupyter lab
# ou
jupyter notebook
```

5. No notebook, execute as células na ordem. Se quiser regenerar os dados, rode novamente a célula de simulação.

## Notas
- O notebook usa Plotly para gráficos interativos; se estiver usando VS Code verifique se o renderer padrão suporta Plotly embutido. Se necessário, altere o renderer em uma célula:

```python
import plotly.io as pio
pio.renderers.default = 'notebook'
```

- Para evitar avisos sobre glyphs de emoji, o notebook foi escrito sem emojis em títulos de gráficos por padrão. Se desejar usar emojis, pode ser necessário apontar `matplotlib` para uma fonte que contenha emojis.

## Licença
Escolha uma licença apropriada antes de publicar (não incluída por padrão).
