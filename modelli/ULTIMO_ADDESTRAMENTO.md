# Ultimo addestramento - 29/11/2026 17:30

Dati: 7068 quarti d'ora su 77 giorni (2026-09-12 - 2026-11-28).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 672 quarti d'ora su 672; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 694 | 130 | riferimento |
| Modello completo (GitHub) | 705 | 113 | non accettato |
| Coefficienti formato Mango | 701 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 684 | - | non accettata |

Consumi per le decisioni: previsioni del Mango.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 42.0, 0.0, 7.7, -0.0, 287.4
Previsioni per 20261129: non accettate (non migliore del Mango).
Previsioni per 20261130: non accettate (non migliore del Mango).
