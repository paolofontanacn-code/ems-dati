# Report EMS Cismondi - 06/12/2026 (domenica)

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

Letture: 0, ore integrate: 0.00. FV 0.00 kWh, consumi casa 0.00 kWh.
Reale: prelievo 0.00 kWh, immissione 0.00 kWh.  Solo autoconsumo simulato: prelievo 0.00 kWh, immissione 0.00 kWh.
Condizione 0 (senza batteria): prelievo 0.00 kWh (0.00 EUR), immissione 0.00 kWh (0.00 EUR), netto 0.00 EUR.
Condizione 1 (reale): acquisti 0.00 EUR, cessioni 0.00 EUR, usura batteria (0.00 kWh scaricati) inclusa: netto 0.00 EUR.

| Profilo | Prelievo kWh | Immissione kWh | Costo EUR | Ricavo EUR | Usura EUR | Cambiamenti (EUR) | Maggiore acquisto kWh (EUR) | Maggiore cessione kWh (EUR) | Beneficio sulla condizione 1 EUR | Beneficio su automatico simulato EUR | Beneficio con SOC EUR | Beneficio su condizione 0 EUR | Rimpianto EUR | Finestre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C2 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 1 (0.00) | 0.00 (0.00) | 0.00 (0.00) | -0.00 | -0.00 | -0.48 | -0.00 | - | 2 |
| C3 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 6 (0.01) | 0.00 (0.00) | 0.00 (0.00) | -0.01 | -0.01 | -0.91 | -0.01 | - | 5 |

Costo netto = acquisto (prezzo fisso F0) - vendita (prezzo NORD al quarto d'ora) + usura batteria (0,02 EUR/kWh scaricato). Beneficio sulla condizione 1 = costo netto della condizione 1 (dati reali) - costo netto della condizione. Beneficio su automatico simulato = stesso confronto con l'automatico rifatto dal simulatore (controllo del simulatore). Beneficio su condizione 0 = confronto con l'impianto senza batteria. Con SOC: tiene conto del valore dell'energia rimasta in batteria a fine giornata. Rimpianto = distanza dall'ottimo calcolato a posteriori con i dati veri del giorno.

## Previsioni
Errore medio consumi: sera prima - W, modello - W.  FV: sera prima - W, modello - W.
Rendimenti usati: carica 0.979, scarica 0.888. Ore con SOC reale >= 90 %: -.

## Carico di lavoro del Mango
Cicli: 288. CPU per ciclo: media 0.181 s, massimo 0.858 s (qui). Calcolo del piano: massimo 0.780 s (qui).
Stima sul Mango: media da tarare, massimo da tarare, piano da tarare (lanciare benchmark_mango.lua sul Mango e scrivere FATTORE_MANGO in config.lua).
Memoria Lua massima 19328.66 kB. Scritture nella memoria interna 1386.56 kB al giorno.
Chiamate che il Mango farebbe in un giorno: Huawei 864 (limite 950), GME 3, meteo 28, GitHub 26; dati ricevuti circa 1268.40 kB.

## Periodi di carica e scarica forzata (profili)
| Profilo | Inizio | Fine | Azione | SOC | Energia kWh | Motivo |
|---|---|---|---|---|---|---|
| C2 | 00:00 | 10:30 | BATTERIA_FERMA | 20.34 -> 20.34 | carica 0.00, scarica 0.00 | piano -10.17 EUR fino a fine prezzi; vantaggio su AUTO 0.017 EUR |
| C3 | 00:00 | 11:00 | BATTERIA_FERMA | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -9.80 EUR fino a fine prezzi; vantaggio su AUTO 0.011 EUR |
| C3 | 11:00 | 12:15 | CARICA_FV_5000 | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -3.94 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 12:15 | 13:00 | CARICA_FV_1000 | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -4.36 EUR fino a fine prezzi; vantaggio su AUTO 0.004 EUR |
| C3 | 13:00 | 13:30 | BATTERIA_FERMA | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -4.58 EUR fino a fine prezzi; vantaggio su AUTO 0.009 EUR |
| C3 | 14:00 | 17:00 | CARICA_FV_4000 | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -13.47 EUR fino a fine prezzi; vantaggio su AUTO 0.010 EUR |
| C2 | 10:30 | 00:00 | CARICA_FV_2000 | 20.34 -> 20.34 | carica 0.00, scarica 0.00 | piano -3.29 EUR fino a fine prezzi; vantaggio su AUTO 0.001 EUR |
| C3 | 17:00 | 00:00 | BATTERIA_FERMA | 5.91 -> 5.91 | carica 0.00, scarica 0.00 | piano -12.57 EUR fino a fine prezzi; vantaggio su AUTO 0.006 EUR |

## Segnalazioni
- Ottimo a posteriori non calcolato: dati del giorno incompleti (letture mancanti in qualche quarto d'ora).
