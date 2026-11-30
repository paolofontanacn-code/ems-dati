# Report EMS Cismondi - 29/11/2026 (domenica)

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

Letture: 288, ore integrate: 24.00. FV 14.78 kWh, consumi casa 34.29 kWh.
Reale: prelievo 20.25 kWh, immissione 0.08 kWh.  Solo autoconsumo simulato: prelievo 20.65 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 28.17 kWh (6.80 EUR), immissione 8.66 kWh (1.72 EUR), netto 5.09 EUR.
Condizione 1 (reale): acquisti 4.89 EUR, cessioni 0.02 EUR, usura batteria (8.02 kWh scaricati) inclusa: netto 5.03 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 28.17 | 6.55 | 6.80 | 1.30 | 0.00 | 2 (0.00) | 7.52 (1.82) | 6.55 (1.30) | -0.47 | -0.37 | 0.28 | -0.42 | 0.03 | 3 |
| C3 | 28.17 | 7.50 | 6.80 | 1.49 | 0.00 | 2 (0.00) | 7.52 (1.82) | 7.50 (1.49) | -0.28 | -0.18 | 0.05 | -0.23 | 0.01 | 3 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 853.61 W, modello 851.13 W.  FV: sera prima 131.16 W, modello 107.95 W.
Rendimenti usati: carica 0.981, scarica 0.887. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.193 s, massimo 0.916 s (qui). Calcolo del piano: massimo 0.890 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 21405.10 kB. Scritture nella memoria interna 1489.55 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 27, GitHub 26; dati ricevuti circa 1265.29 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 10:15 | CARICA_FV_1000 | 13.29 -> 14.21 | carica 0.14, scarica 0.00 | piano -11.01 EUR fino a fine prezzi; vantaggio su AUTO 0.005 EUR |
| C2 | 10:15 | 13:30 | BATTERIA_FERMA | 14.21 -> 14.21 | carica 0.00, scarica 0.00 | piano -4.33 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 00:00 | 13:30 | BATTERIA_FERMA | 5.00 -> 5.00 | carica 0.00, scarica 0.00 | piano -11.23 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 13:30 | 14:15 | CARICA_FV_3000 | 5.00 -> 12.62 | carica 1.17, scarica 0.00 | piano -12.51 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C2 | 13:30 | 00:00 | CARICA_FV_2000 | 14.21 -> 27.06 | carica 1.97, scarica 0.00 | piano -12.17 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 14:15 | 00:00 | BATTERIA_FERMA | 12.62 -> 12.62 | carica 0.00, scarica 0.00 | piano -12.44 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
