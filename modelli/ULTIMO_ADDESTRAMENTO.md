# Ultimo addestramento - 01/12/2026 08:16

Dati: 7260 quarti d'ora su 79 giorni (2026-09-12 - 2026-11-30).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 672 quarti d'ora su 672; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 730 | 124 | riferimento |
| Modello completo (GitHub) | 737 | 144 | non accettato |
| Coefficienti formato Mango | 727 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 695 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 35.8, 5.8, 6.3, -0.0, 255.9
