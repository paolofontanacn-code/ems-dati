# Report EMS Cismondi - 30/12/2026 (feriale)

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

Letture: 288, ore integrate: 24.00. FV 14.27 kWh, consumi casa 38.61 kWh.
Reale: prelievo 25.44 kWh, immissione 0.25 kWh.  Solo autoconsumo simulato: prelievo 24.97 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 29.25 kWh (7.07 EUR), immissione 4.91 kWh (0.89 EUR), netto 6.18 EUR.
Condizione 1 (reale): acquisti 6.15 EUR, cessioni 0.04 EUR, usura batteria (3.89 kWh scaricati) inclusa: netto 6.18 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 22.81 | 0.00 | 5.51 | 0.00 | 0.13 | 0 (0.00) | -2.16 (-0.52) | 0.00 (0.00) | 0.54 | 0.48 | 0.48 | 0.54 | 0.02 | 0 |
| C3 | 24.97 | 0.00 | 6.03 | 0.00 | 0.09 | 0 (0.00) | 0.00 (0.00) | 0.00 (0.00) | 0.06 | 0.00 | 0.00 | 0.06 | 0.01 | 0 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 799.21 W, modello 818.70 W.  FV: sera prima 223.05 W, modello 202.33 W.
Rendimenti usati: carica 0.978, scarica 0.891. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.150 s, massimo 0.864 s (qui). Calcolo del piano: massimo 0.780 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20494.12 kB. Scritture nella memoria interna 1532.49 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 28, GitHub 26; dati ricevuti circa 1274.86 kB.

## Periodi di carica e scarica forzata (profili)
Nessun periodo forzato: tutti i profili sono rimasti in autoconsumo.

## Segnalazioni
- Profilo C2: 0.03 kWh oltre il prelievo massimo di 7000 W.
- Profilo C3: 0.03 kWh oltre il prelievo massimo di 7000 W.
