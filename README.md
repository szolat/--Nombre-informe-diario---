# --Nombre-informe-diario---
pip install yfinance pandas matplotlib
import yfinance as yf
import pandas as pd
import matplotlib.pyplot as plt
from datetime import datetime, timedelta

# 1. Definir lista de tickers globales
tickers = [
    'AAPL',  # Apple Inc. (EE.UU.)
    'MSFT',  # Microsoft Corp. (EE.UU.)
    'AMZN',  # Amazon.com Inc. (EE.UU.)
    'GOOGL', # Alphabet Inc. (EE.UU.)
    'TSLA',  # Tesla Inc. (EE.UU.)
    'BABA',  # Alibaba Group (CHN)
    'SAP',   # SAP SE (ALE)
]

# 2. Fechas de análisis: dos últimos días hábiles
hoy = datetime.today()
ayer = hoy - timedelta(days=1)
dos_dias_atras = hoy - timedelta(days=2)

start_str = dos_dias_atras.strftime('%Y-%m-%d')
end_str   = hoy.strftime('%Y-%m-%d')

# 3. Descarga de precios de cierre ajustados
data = yf.download(tickers, start=start_str, end=end_str, interval='1d')['Adj Close']

# 4. Cálculo de rendimientos diarios (%)
rendimientos = data.pct_change().iloc[-1] * 100
rendimientos = rendimientos.reset_index()
rendimientos.columns = ['Ticker', 'RendimientoDiario']

# 5. Filtrado de oportunidades (rendimiento > 1%)
umbral = 1.0
oportunidades = rendimientos[rendimientos['RendimientoDiario'] > umbral]

# 6. Exportación a CSV
csv_file = 'oportunidades_inversion.csv'
oportunidades.to_csv(csv_file, index=False, float_format='%.2f')

# 7. Generación de gráfica de barras de rendimientos diarios
plt.figure(figsize=(10, 6))
plt.bar(rendimientos['Ticker'], rendimientos['RendimientoDiario'], color='steelblue')
plt.axhline(umbral, color='red', linestyle='--', label=f'Umbral {umbral}%')
plt.title('Rendimientos Diarios de Activos Seleccionados')
plt.xlabel('Activo (Ticker)')
plt.ylabel('Rendimiento Diario (%)')
plt.grid(axis='y', alpha=0.3)
plt.legend()
plt.tight_layout()

# Guardar la gráfica
grafica_file = 'rendimientos_diarios.png'
plt.savefig(grafica_file, dpi=300)

print(f"CSV generado: {csv_file}")
print(f"Gráfica generada: {grafica_file}")
