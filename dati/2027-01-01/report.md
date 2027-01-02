# Report EMS Cismondi - 01/01/2027 (festivo)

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

Letture: 288, ore integrate: 24.00. FV 9.96 kWh, consumi casa 35.23 kWh.
Reale: prelievo 25.80 kWh, immissione 0.06 kWh.  Solo autoconsumo simulato: prelievo 25.73 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 28.88 kWh (6.98 EUR), immissione 3.61 kWh (0.37 EUR), netto 6.61 EUR.
Condizione 1 (reale): acquisti 6.23 EUR, cessioni 0.01 EUR, usura batteria (3.21 kWh scaricati) inclusa: netto 6.29 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 25.73 | 0.00 | 6.22 | 0.00 | 0.06 | 0 (0.00) | 0.00 (0.00) | 0.00 (0.00) | 0.01 | 0.00 | 0.00 | 0.33 | 0.00 | 0 |
| C3 | 25.73 | 0.00 | 6.22 | 0.00 | 0.06 | 0 (0.00) | 0.00 (0.00) | 0.00 (0.00) | 0.01 | 0.00 | 0.00 | 0.33 | 0.00 | 0 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 981.80 W, modello 1004.69 W.  FV: sera prima 118.25 W, modello 103.74 W.
Rendimenti usati: carica 0.978, scarica 0.892. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.178 s, massimo 0.952 s (qui). Calcolo del piano: massimo 0.853 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20115.63 kB. Scritture nella memoria interna 1540.64 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 27, GitHub 26; dati ricevuti circa 1268.36 kB.

## Periodi di carica e scarica forzata (profili)
Nessun periodo forzato: tutti i profili sono rimasti in autoconsumo.
