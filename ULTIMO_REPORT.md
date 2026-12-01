# Report EMS Cismondi - 30/11/2026 (feriale)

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

Letture: 288, ore integrate: 24.00. FV 15.14 kWh, consumi casa 35.25 kWh.
Reale: prelievo 20.66 kWh, immissione 0.07 kWh.  Solo autoconsumo simulato: prelievo 21.12 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 27.83 kWh (6.72 EUR), immissione 7.72 kWh (1.97 EUR), netto 4.75 EUR.
Condizione 1 (reale): acquisti 4.99 EUR, cessioni 0.02 EUR, usura batteria (7.26 kWh scaricati) inclusa: netto 5.12 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 27.71 | 8.55 | 6.69 | 2.22 | 0.02 | 2 (0.00) | 6.59 (1.59) | 8.55 (2.22) | 0.62 | 0.74 | 1.18 | 0.25 | 0.09 | 3 |
| C3 | 27.71 | 8.59 | 6.69 | 2.23 | 0.02 | 2 (0.00) | 6.59 (1.59) | 8.59 (2.23) | 0.63 | 0.75 | 0.75 | 0.27 | 0.00 | 3 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 769.15 W, modello 751.01 W.  FV: sera prima 69.22 W, modello 72.62 W.
Rendimenti usati: carica 0.981, scarica 0.888. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.193 s, massimo 1.184 s (qui). Calcolo del piano: massimo 0.763 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20560.49 kB. Scritture nella memoria interna 1492.34 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 45, GitHub 26; dati ricevuti circa 1254.13 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 10:00 | CARICA_FV_2000 | 27.06 -> 27.33 | carica 0.04, scarica 0.00 | piano -12.17 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 00:00 | 10:00 | BATTERIA_FERMA | 12.62 -> 12.62 | carica 0.00, scarica 0.00 | piano -12.44 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C2 | 10:00 | 10:15 | SCARICA_4000 | 27.33 -> 19.81 | carica 0.00, scarica 1.00 | piano -3.15 EUR fino a fine prezzi; vantaggio su AUTO 0.014 EUR |
| C3 | 10:00 | 10:30 | SCARICA_4000 | 12.62 -> 5.10 | carica 0.00, scarica 1.00 | piano -3.69 EUR fino a fine prezzi; vantaggio su AUTO 0.034 EUR |
| C2 | 10:15 | 00:00 | BATTERIA_FERMA | 19.81 -> 19.81 | carica 0.00, scarica 0.00 | piano -3.86 EUR fino a fine prezzi; vantaggio su AUTO 0.011 EUR |
| C3 | 10:30 | 00:00 | BATTERIA_FERMA | 5.10 -> 5.10 | carica 0.00, scarica 0.00 | piano -4.21 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
