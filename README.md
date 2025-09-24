Cosa fa:
	•	Carica più asset da una cartella di CSV (o genera dati sintetici se non indichi la cartella).
	•	Calcola VaR/ES con HS e FHS‑lite (EWMA) per ciascun asset.
	•	Esegue Kupiec e Christoffersen + block bootstrap per gli intervalli di confidenza del breach rate.
	•	Salva report CSV e grafici PNG in cwb_reports/:
	◦	var_backtest_summary.csv
	◦	var_breach_log.csv
	◦	plots/<asset>_<model>_alpha<xx>.png
Come usarlo (3 passi):
	1	Se hai i dati: metti i tuoi CSV in una cartella e, nel notebook, imposta CSV_DIR = '/percorso/alla/cartella'. (Riconosce automaticamente colonne tipo Adj Close, Close, Price e, se presente, la colonna Date.)
	2	Imposta i parametri (es. ALPHAS = [0.99], WINDOW = 500) se vuoi.
	3	Run All → guarda la tabella finale, i file in cwb_reports/ e i plot.
