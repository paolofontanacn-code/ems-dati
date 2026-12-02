# Report EMS Cismondi - 01/12/2026 (feriale)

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

Letture: 288, ore integrate: 24.00. FV 15.03 kWh, consumi casa 35.83 kWh.
Reale: prelievo 22.01 kWh, immissione 0.18 kWh.  Solo autoconsumo simulato: prelievo 21.86 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 29.05 kWh (7.02 EUR), immissione 8.24 kWh (1.86 EUR), netto 5.16 EUR.
Condizione 1 (reale): acquisti 5.32 EUR, cessioni 0.04 EUR, usura batteria (7.18 kWh scaricati) inclusa: netto 5.42 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 29.05 | 6.85 | 7.02 | 1.55 | 0.00 | 2 (0.00) | 7.18 (1.73) | 6.85 (1.55) | -0.06 | -0.05 | 0.66 | -0.31 | 0.14 | 3 |
| C3 | 28.95 | 7.24 | 6.99 | 1.63 | 0.00 | 4 (0.00) | 7.09 (1.71) | 7.24 (1.63) | 0.05 | 0.06 | 0.23 | -0.21 | 0.03 | 3 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 750.90 W, modello 750.90 W.  FV: sera prima 73.79 W, modello 73.08 W.
Rendimenti usati: carica 0.981, scarica 0.889. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.149 s, massimo 1.224 s (qui). Calcolo del piano: massimo 0.588 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20015.29 kB. Scritture nella memoria interna 1479.56 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 27, GitHub 26; dati ricevuti circa 1265.68 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 13:30 | BATTERIA_FERMA | 19.81 -> 19.81 | carica 0.00, scarica 0.00 | piano -3.86 EUR fino a fine prezzi; vantaggio su AUTO 0.011 EUR |
| C3 | 00:00 | 13:45 | BATTERIA_FERMA | 5.10 -> 5.10 | carica 0.00, scarica 0.00 | piano -4.21 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C2 | 13:30 | 14:30 | CARICA_FV_2000 | 19.81 -> 28.93 | carica 1.39, scarica 0.00 | piano -11.18 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 14:00 | 14:30 | CARICA_FV_4000 | 7.63 -> 11.32 | carica 0.56, scarica 0.00 | piano -11.71 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C2 | 14:30 | 00:00 | BATTERIA_FERMA | 28.93 -> 28.93 | carica 0.00, scarica 0.00 | piano -10.84 EUR fino a fine prezzi; vantaggio su AUTO 0.002 EUR |
| C3 | 14:45 | 00:00 | BATTERIA_FERMA | 10.92 -> 10.92 | carica 0.00, scarica 0.00 | piano -11.94 EUR fino a fine prezzi; vantaggio su AUTO 0.020 EUR |
