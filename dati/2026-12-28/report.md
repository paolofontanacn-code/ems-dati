# Report EMS Cismondi - 28/12/2026 (feriale)

**SOLO SIMULAZIONE**: nessun comando inviato all'inverter.

## Scenari

Prezzo d'acquisto fisso F0: 0.12 EUR/kWh di energia, 0.2415 EUR/kWh con i costi aggiuntivi (perdite 10 % su energia e spread, dispacciamento 0.0170, trasporto 0.0147, oneri di sistema 0.0332, accise 0.0227 EUR/kWh, IVA 10 %).

| Condizione | Descrizione |
|---|---|
| **0** | Impianto senza batteria: solo autoconsumo istantaneo del FV, il resto si compra, l'eccedenza si cede. |
| **1** | Impianto con batteria senza ottimizzazione (come oggi): dati REALI misurati da Huawei. |
| **2 (programmazione dinamica)** | Batteria con ottimizzazione di carica e scarica, senza carica AC dalla rete. |
| **3 (algoritmo evolutivo)** | Batteria con ottimizzazione di carica e scarica, senza carica AC dalla rete. |
| controllo | Automatico simulato: la condizione 1 rifatta dal simulatore, per misurarne la precisione. |

Cessioni (RID): prezzo zonale NORD del quarto d'ora. Usura batteria: 0.020 EUR per kWh scaricato. Ogni scenario ha la sua batteria simulata e l'ottimizzatore sceglie ogni 15 minuti tra autoconsumo, carica ritardata, carica forzata e scarica forzata a potenze graduate, con al massimo 14 periodi forzati e 1 ciclo di scarica forzata al giorno. Ogni cambiamento di funzionamento costa 0.001 EUR: si cambia solo se conviene anche pagandolo.

Letture: 288, ore integrate: 24.00. FV 11.98 kWh, consumi casa 35.34 kWh.
Reale: prelievo 24.31 kWh, immissione 0.11 kWh.  Solo autoconsumo simulato: prelievo 24.06 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 28.87 kWh (6.97 EUR), immissione 5.51 kWh (0.84 EUR), netto 6.13 EUR.
Condizione 1 (reale): acquisti 5.87 EUR, cessioni 0.02 EUR, usura batteria (4.75 kWh scaricati) inclusa: netto 5.95 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 28.87 | 1.19 | 6.97 | 0.28 | 0.02 | 2 (0.00) | 4.81 (1.16) | 1.19 (0.28) | -0.76 | -0.81 | 0.47 | -0.58 | 0.03 | 3 |
| C3 | 25.08 | 1.02 | 6.06 | 0.26 | 0.10 | 2 (0.00) | 1.02 (0.25) | 1.02 (0.26) | 0.05 | 0.01 | 0.01 | 0.23 | 0.00 | 1 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 708.07 W, modello 708.07 W.  FV: sera prima 138.80 W, modello 126.50 W.
Rendimenti usati: carica 0.978, scarica 0.891. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.235 s, massimo 1.497 s (qui). Calcolo del piano: massimo 1.043 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20394.69 kB. Scritture nella memoria interna 1520.39 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 28, GitHub 26; dati ricevuti circa 1270.23 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 15:45 | CARICA_FV_2000 | 20.91 -> 55.61 | carica 5.32, scarica 0.00 | piano -12.37 EUR fino a fine prezzi; vantaggio su AUTO 0.005 EUR |
| C2 | 15:45 | 16:00 | SCARICA_4000 | 55.61 -> 48.12 | carica 0.00, scarica 1.00 | piano -11.93 EUR fino a fine prezzi; vantaggio su AUTO 0.007 EUR |
| C3 | 15:45 | 16:00 | SCARICA_4000 | 27.40 -> 19.92 | carica 0.00, scarica 1.00 | piano -10.82 EUR fino a fine prezzi; vantaggio su AUTO 0.006 EUR |
| C2 | 16:00 | 00:00 | BATTERIA_FERMA | 48.12 -> 48.12 | carica 0.00, scarica 0.00 | piano -12.02 EUR fino a fine prezzi; vantaggio su AUTO 0.000 EUR |
