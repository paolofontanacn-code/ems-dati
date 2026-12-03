# Report EMS Cismondi - 02/12/2026 (feriale)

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

Letture: 288, ore integrate: 24.00. FV 15.74 kWh, consumi casa 39.80 kWh.
Reale: prelievo 25.81 kWh, immissione 0.04 kWh.  Solo autoconsumo simulato: prelievo 25.06 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 31.84 kWh (7.69 EUR), immissione 7.78 kWh (1.84 EUR), netto 5.85 EUR.
Condizione 1 (reale): acquisti 6.23 EUR, cessioni 0.01 EUR, usura batteria (6.21 kWh scaricati) inclusa: netto 6.35 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 31.35 | 8.00 | 7.57 | 1.96 | 0.03 | 3 (0.00) | 6.29 (1.52) | 8.00 (1.96) | 0.71 | 0.55 | 1.08 | 0.22 | 0.24 | 4 |
| C3 | 31.49 | 8.10 | 7.61 | 1.94 | 0.01 | 2 (0.00) | 6.43 (1.55) | 8.10 (1.94) | 0.67 | 0.51 | 0.54 | 0.17 | 0.11 | 3 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 778.38 W, modello 780.18 W.  FV: sera prima 83.04 W, modello 83.18 W.
Rendimenti usati: carica 0.979, scarica 0.888. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.216 s, massimo 1.114 s (qui). Calcolo del piano: massimo 1.008 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20830.92 kB. Scritture nella memoria interna 1515.48 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 26, GitHub 26; dati ricevuti circa 1250.30 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 09:00 | BATTERIA_FERMA | 28.93 -> 28.93 | carica 0.00, scarica 0.00 | piano -10.84 EUR fino a fine prezzi; vantaggio su AUTO 0.002 EUR |
| C3 | 00:00 | 09:00 | BATTERIA_FERMA | 10.92 -> 10.92 | carica 0.00, scarica 0.00 | piano -11.94 EUR fino a fine prezzi; vantaggio su AUTO 0.020 EUR |
| C2 | 09:00 | 09:15 | SCARICA_5000 | 28.93 -> 19.55 | carica 0.00, scarica 1.25 | piano -3.50 EUR fino a fine prezzi; vantaggio su AUTO 0.032 EUR |
| C3 | 09:00 | 09:45 | SCARICA_4000 | 10.92 -> 5.91 | carica 0.00, scarica 0.67 | piano -4.15 EUR fino a fine prezzi; vantaggio su AUTO 0.031 EUR |
| C2 | 09:15 | 13:45 | BATTERIA_FERMA | 19.55 -> 19.55 | carica 0.00, scarica 0.00 | piano -3.85 EUR fino a fine prezzi; vantaggio su AUTO 0.025 EUR |
| C2 | 13:45 | 00:00 | CARICA_FV_1000 | 19.55 -> 23.05 | carica 0.53, scarica 0.00 | piano -11.80 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 09:45 | 00:00 | BATTERIA_FERMA | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -3.69 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
