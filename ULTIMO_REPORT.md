# Report EMS Cismondi - 27/12/2026 (domenica)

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

Letture: 288, ore integrate: 24.00. FV 12.83 kWh, consumi casa 36.39 kWh.
Reale: prelievo 24.77 kWh, immissione 0.20 kWh.  Solo autoconsumo simulato: prelievo 24.45 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 30.54 kWh (7.38 EUR), immissione 6.98 kWh (1.11 EUR), netto 6.26 EUR.
Condizione 1 (reale): acquisti 5.98 EUR, cessioni 0.04 EUR, usura batteria (5.83 kWh scaricati) inclusa: netto 6.07 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 27.76 | 1.36 | 6.71 | 0.28 | 0.06 | 3 (0.00) | 3.31 (0.80) | 1.36 (0.28) | -0.42 | -0.46 | 0.01 | -0.23 | 0.01 | 2 |
| C3 | 25.49 | 1.13 | 6.16 | 0.23 | 0.11 | 4 (0.00) | 1.04 (0.25) | 1.13 (0.23) | 0.03 | -0.01 | -0.01 | 0.22 | 0.01 | 2 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 683.08 W, modello 683.08 W.  FV: sera prima 150.35 W, modello 129.09 W.
Rendimenti usati: carica 0.979, scarica 0.891. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.189 s, massimo 0.868 s (qui). Calcolo del piano: massimo 0.791 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20445.74 kB. Scritture nella memoria interna 1515.40 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 28, GitHub 26; dati ricevuti circa 1273.90 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C3 | 14:30 | 15:00 | BATTERIA_FERMA | 41.42 -> 41.42 | carica 0.00, scarica 0.00 | piano -10.83 EUR fino a fine prezzi; vantaggio su AUTO 0.007 EUR |
| C2 | 14:30 | 16:00 | BATTERIA_FERMA | 41.42 -> 41.42 | carica 0.00, scarica 0.00 | piano -12.26 EUR fino a fine prezzi; vantaggio su AUTO 0.002 EUR |
| C3 | 18:00 | 18:30 | SCARICA_4000 | 24.99 -> 10.02 | carica 0.00, scarica 2.00 | piano -11.40 EUR fino a fine prezzi; vantaggio su AUTO 0.008 EUR |
| C2 | 18:00 | 00:00 | CARICA_FV_2000 | 20.91 -> 20.91 | carica 0.00, scarica 0.00 | piano -12.37 EUR fino a fine prezzi; vantaggio su AUTO 0.005 EUR |
