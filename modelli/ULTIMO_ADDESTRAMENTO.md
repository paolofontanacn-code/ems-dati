# Ultimo addestramento - 05/12/2026 14:14

Dati: 7525 quarti d'ora su 82 giorni (2026-09-12 - 2026-12-03).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 649 quarti d'ora su 649; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 708 | 96 | riferimento |
| Modello completo (GitHub) | 743 | 122 | non accettato |
| Coefficienti formato Mango | 708 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 676 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 21.3, 17.1, 6.1, -0.0, 156.6
Previsioni per 20261206: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
