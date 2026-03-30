# B3_Dividend_Tracker
Este código rastreia dividendos de ações da B3, calcula o retorno anual por ativo e o Yield on Cost (retorno sobre o preço de compra). Lê um CSV com suas compras, busca dados no Yahoo Finance e gera um relatório completo com valores recebidos e percentuais.



import yfinance as yf
import pandas as pd
import os
from datetime import datetime

class DividendTrackerB3:
    """
    Sistema de ETL para rastreio de dividendos e cálculo de Yield on Cost.
    """
    
    def __init__(self, caminho_csv: str):
        self.caminho_csv = caminho_csv
        self.df_carteira = None

    def carregar_dados(self):
        """Lê o arquivo CSV com as ordens do usuário."""
        try:
            if not os.path.exists(self.caminho_csv):
                # Cria um arquivo de exemplo caso não exista
                exemplo = pd.DataFrame({
                    'Ticker': ['PETR4', 'BBAS3', 'VALE3'],
                    'Preco_Medio': [25.50, 32.10, 68.00],
                    'Quantidade': [100, 150, 80]  # ← Correção: adicionado os valores
                })
                exemplo.to_csv(self.caminho_csv, index=False)
                print(f"⚠️ Arquivo '{self.caminho_csv}' não encontrado. Criamos um modelo de exemplo para você.")
            
            self.df_carteira = pd.read_csv(self.caminho_csv)
            
            # Validação básica dos dados
            colunas_necessarias = ['Ticker', 'Preco_Medio', 'Quantidade']
            if not all(col in self.df_carteira.columns for col in colunas_necessarias):
                print(f"❌ Arquivo CSV precisa ter as colunas: {colunas_necessarias}")
                return False
                
            return True
            
        except Exception as e:
            print(f"❌ Erro ao ler CSV: {e}")
            return False

    def processar_dividendos(self):
        """Busca dividendos e calcula métricas para cada ativo."""
        resultados = []
        
        print("\n🔍 Consultando dados na B3 via Yahoo Finance...\n")
        
        for _, linha in self.df_carteira.iterrows():
            ticker_simbolo = f"{linha['Ticker'].upper()}.SA"
            
            try:
                ticket_yf = yf.Ticker(ticker_simbolo)
                
                # Obtendo dividendos dos últimos 12 meses (LTM - Last Twelve Months)
                historico_div = ticket_yf.dividends
                
                if not historico_div.empty:
                    # Filtra apenas os últimos 365 dias
                    data_corte = pd.Timestamp.now(tz='UTC') - pd.DateOffset(years=1)
                    ultimos_12m = historico_div[historico_div.index >= data_corte]
                    div_por_acao = ultimos_12m.sum()
                else:
                    div_por_acao = 0.0
                    print(f"⚠️ Sem dados de dividendos para {linha['Ticker']}")
                
                # Cálculos Financeiros
                total_investido = linha['Preco_Medio'] * linha['Quantidade']
                total_dividendos_ano = div_por_acao * linha['Quantidade']
                
                # Yield on Cost: (Dividendos Recebidos / Preço Pago) * 100
                if linha['Preco_Medio'] > 0:
                    yoc = (div_por_acao / linha['Preco_Medio']) * 100
                else:
                    yoc = 0
                
                # Preço atual (opcional)
                preco_atual = ticket_yf.history(period="1d")['Close'].iloc[-1] if not ticket_yf.history(period="1d").empty else 0
                
                resultados.append({
                    'Ativo': linha['Ticker'],
                    'Qtd': linha['Quantidade'],
                    'Preço Médio': f"R$ {linha['Preco_Medio']:.2f}",
                    'Preço Atual': f"R$ {preco_atual:.2f}" if preco_atual > 0 else "N/A",
                    'Div/Ação (12m)': f"R$ {div_por_acao:.2f}",
                    'Total Recebido': f"R$ {total_dividendos_ano:.2f}",
                    'Yield on Cost': f"{yoc:.2f}%"
                })
                
            except Exception as e:
                print(f"❌ Erro ao processar {linha['Ticker']}: {e}")
                continue
        
        if not resultados:
            print("❌ Nenhum dado foi processado com sucesso!")
            return pd.DataFrame()
            
        return pd.DataFrame(resultados)

# --- Execução do Programa ---
if __name__ == "__main__":
    # Nome do arquivo que o script vai procurar
    ARQUIVO_ORDENS = "minhas_compras.csv"
    
    tracker = DividendTrackerB3(ARQUIVO_ORDENS)
    
    if tracker.carregar_dados():
        relatorio = tracker.processar_dividendos()
        
        if not relatorio.empty:
            print("\n📊 RELATÓRIO FINAL DE RENDIMENTOS:")
            print(relatorio.to_string(index=False))
            
            # Salvar o resultado em um novo arquivo CSV
            nome_arquivo_saida = f"relatorio_dividendos_{datetime.now().strftime('%Y%m%d_%H%M%S')}.csv"
            relatorio.to_csv(nome_arquivo_saida, index=False)
            print(f"\n✅ Relatório salvo como: {nome_arquivo_saida}")
        else:
            print("❌ Não foi possível gerar o relatório.")
