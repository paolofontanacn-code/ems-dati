# Report EMS Cismondi - 28/11/2026 (sabato)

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

Letture: 288, ore integrate: 24.00. FV 16.51 kWh, consumi casa 30.01 kWh.
Reale: prelievo 15.09 kWh, immissione 0.41 kWh.  Solo autoconsumo simulato: prelievo 14.67 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 22.35 kWh (5.40 EUR), immissione 8.85 kWh (1.74 EUR), netto 3.65 EUR.
Condizione 1 (reale): acquisti 3.64 EUR, cessioni 0.10 EUR, usura batteria (7.46 kWh scaricati) inclusa: netto 3.70 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 21.84 | 6.86 | 5.28 | 1.49 | 0.04 | 4 (0.00) | 7.17 (1.73) | 6.86 (1.49) | -0.13 | -0.13 | 0.11 | -0.17 | 0.01 | 4 |
| C3 | 20.73 | 6.65 | 5.01 | 1.47 | 0.08 | 6 (0.01) | 6.06 (1.46) | 6.65 (1.47) | 0.08 | 0.08 | 0.08 | 0.04 | 0.02 | 4 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 780.89 W, modello 780.89 W.  FV: sera prima 84.86 W, modello 79.47 W.
Rendimenti usati: carica 0.980, scarica 0.886. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.155 s, massimo 1.095 s (qui). Calcolo del piano: massimo 0.783 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 19856.93 kB. Scritture nella memoria interna 1470.47 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 28, GitHub 26; dati ricevuti circa 1279.18 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 12:30 | SCARICA_5000 | 5.60 -> 5.60 | carica 0.00, scarica 0.00 | piano -4.77 EUR fino a fine prezzi; vantaggio su AUTO 0.036 EUR |
| C3 | 00:00 | 12:30 | BATTERIA_FERMA | 5.00 -> 5.00 | carica 0.00, scarica 0.00 | piano -13.59 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 15:00 | 18:00 | CARICA_FV_5000 | 31.47 -> 33.72 | carica 0.34, scarica 0.00 | piano -11.89 EUR fino a fine prezzi; vantaggio su AUTO 0.000 EUR |
| C3 | 18:00 | 18:15 | CARICA_FV_2000 | 33.72 -> 33.72 | carica 0.00, scarica 0.00 | piano -11.47 EUR fino a fine prezzi; vantaggio su AUTO 0.002 EUR |
| C2 | 14:30 | 19:00 | BATTERIA_FERMA | 28.32 -> 28.32 | carica 0.00, scarica 0.00 | piano -11.98 EUR fino a fine prezzi; vantaggio su AUTO 0.000 EUR |
| C2 | 19:00 | 19:30 | SCARICA_4000 | 28.32 -> 13.29 | carica 0.00, scarica 2.00 | piano -10.66 EUR fino a fine prezzi; vantaggio su AUTO 0.009 EUR |
| C3 | 18:45 | 19:30 | SCARICA_4000 | 26.84 -> 5.00 | carica 0.00, scarica 2.91 | piano -10.97 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C2 | 19:30 | 00:00 | CARICA_FV_1000 | 13.29 -> 13.29 | carica 0.00, scarica 0.00 | piano -11.01 EUR fino a fine prezzi; vantaggio su AUTO 0.005 EUR |
| C3 | 19:30 | 00:00 | BATTERIA_FERMA | 5.00 -> 5.00 | carica 0.00, scarica 0.00 | piano -11.23 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
