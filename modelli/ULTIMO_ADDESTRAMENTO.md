# Ultimo addestramento - 03/12/2026 05:53

Dati: 7452 quarti d'ora su 81 giorni (2026-09-12 - 2026-12-02).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 672 quarti d'ora su 672; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 719 | 99 | riferimento |
| Modello completo (GitHub) | 732 | 134 | non accettato |
| Coefficienti formato Mango | 713 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 686 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 21.5, 17.0, 6.1, -0.0, 157.6
Previsioni per 20261203: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
