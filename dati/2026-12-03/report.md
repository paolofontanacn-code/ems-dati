# Report EMS Cismondi - 03/12/2026 (feriale)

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

Letture: 219, ore integrate: 18.25. FV 15.91 kWh, consumi casa 26.03 kWh.
Reale: prelievo 15.77 kWh, immissione 0.10 kWh.  Solo autoconsumo simulato: prelievo 15.70 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 20.83 kWh (5.03 EUR), immissione 10.71 kWh (3.55 EUR), netto 1.48 EUR.
Condizione 1 (reale): acquisti 3.81 EUR, cessioni 0.04 EUR, usura batteria (5.12 kWh scaricati) inclusa: netto 3.87 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 20.74 | 10.63 | 5.01 | 3.85 | 0.05 | 9 (0.01) | 5.04 (1.22) | 10.63 (3.85) | 2.65 | 2.67 | 2.20 | 0.26 | - | 8 |
| C3 | 20.83 | 10.71 | 5.03 | 3.55 | 0.00 | 0 (0.00) | 5.13 (1.24) | 10.71 (3.55) | 2.39 | 2.41 | 1.51 | 0.00 | - | 1 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima 633.14 W, modello 641.61 W.  FV: sera prima 155.62 W, modello 140.99 W.
Rendimenti usati: carica 0.979, scarica 0.888. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.236 s, massimo 1.444 s (qui). Calcolo del piano: massimo 0.982 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 21460.77 kB. Scritture nella memoria interna 1525.94 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 28, GitHub 26; dati ricevuti circa 1268.29 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 09:00 | CARICA_FV_1000 | 23.05 -> 23.05 | carica 0.00, scarica 0.00 | piano -11.80 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C2 | 09:00 | 09:15 | SCARICA_5000 | 23.05 -> 13.66 | carica 0.00, scarica 1.25 | piano -2.73 EUR fino a fine prezzi; vantaggio su AUTO 0.045 EUR |
| C2 | 09:15 | 09:45 | CARICA_FV_1000 | 13.66 -> 15.65 | carica 0.30, scarica 0.00 | piano -2.85 EUR fino a fine prezzi; vantaggio su AUTO 0.035 EUR |
| C2 | 09:45 | 10:00 | BATTERIA_FERMA | 15.65 -> 15.65 | carica 0.00, scarica 0.00 | piano -1.53 EUR fino a fine prezzi; vantaggio su AUTO 0.006 EUR |
| C2 | 10:00 | 12:45 | SCARICA_5000 | 15.65 -> 5.00 | carica 0.00, scarica 1.42 | piano -1.64 EUR fino a fine prezzi; vantaggio su AUTO 0.130 EUR |
| C2 | 13:15 | 13:30 | BATTERIA_FERMA | 12.49 -> 12.49 | carica 0.00, scarica 0.00 | piano -3.52 EUR fino a fine prezzi; vantaggio su AUTO 0.009 EUR |
| C2 | 13:45 | 14:00 | BATTERIA_FERMA | 15.62 -> 15.62 | carica 0.00, scarica 0.00 | piano -10.77 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C2 | 14:00 | 00:00 | CARICA_FV_1000 | 15.62 -> 20.34 | carica 0.72, scarica 0.00 | piano -10.91 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 00:00 | 00:00 | BATTERIA_FERMA | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -3.69 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |

## Segnalazioni
- Ottimo a posteriori non calcolato: dati del giorno incompleti (letture mancanti in qualche quarto d'ora).
