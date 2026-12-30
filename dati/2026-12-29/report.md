# Report EMS Cismondi - 29/12/2026 (feriale)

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

Letture: 288, ore integrate: 24.00. FV 14.69 kWh, consumi casa 36.98 kWh.
Reale: prelievo 23.55 kWh, immissione 0.19 kWh.  Solo autoconsumo simulato: prelievo 23.20 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 29.42 kWh (7.11 EUR), immissione 7.14 kWh (1.20 EUR), netto 5.91 EUR.
Condizione 1 (reale): acquisti 5.69 EUR, cessioni 0.03 EUR, usura batteria (6.10 kWh scaricati) inclusa: netto 5.78 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 20.60 | 1.16 | 4.98 | 0.22 | 0.18 | 3 (0.00) | -2.60 (-0.63) | 1.16 (0.22) | 0.84 | 0.79 | 1.27 | 0.97 | 0.02 | 3 |
| C3 | 23.55 | 0.40 | 5.69 | 0.08 | 0.12 | 4 (0.00) | 0.35 (0.08) | 0.40 (0.08) | 0.05 | -0.00 | -0.00 | 0.18 | 0.01 | 1 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 700.30 W, modello 836.45 W.  FV: sera prima 84.25 W, modello 77.12 W.
Rendimenti usati: carica 0.978, scarica 0.891. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.215 s, massimo 1.146 s (qui). Calcolo del piano: massimo 1.040 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 20158.43 kB. Scritture nella memoria interna 1561.40 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 28, GitHub 26; dati ricevuti circa 1274.35 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 10:15 | BATTERIA_FERMA | 48.12 -> 48.12 | carica 0.00, scarica 0.00 | piano -12.02 EUR fino a fine prezzi; vantaggio su AUTO 0.000 EUR |
| C2 | 10:15 | 14:45 | CARICA_FV_2000 | 48.12 -> 87.11 | carica 5.98, scarica 0.00 | piano -4.68 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 14:30 | 15:00 | RITARDATA | 44.62 -> 45.27 | carica 0.10, scarica 0.00 | piano -12.29 EUR fino a fine prezzi; vantaggio su AUTO 0.000 EUR |
| C3 | 16:00 | 17:00 | CARICA_FV_1000 | 47.22 -> 47.22 | carica 0.00, scarica 0.00 | piano -12.37 EUR fino a fine prezzi; vantaggio su AUTO 0.003 EUR |
| C2 | 14:45 | 18:15 | BATTERIA_FERMA | 87.11 -> 87.11 | carica 0.00, scarica 0.00 | piano -11.18 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
