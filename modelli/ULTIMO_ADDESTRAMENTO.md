# Ultimo addestramento - 27/12/2026 17:58

Dati: 7557 quarti d'ora su 83 giorni (2026-09-12 - 2026-12-26).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 585 quarti d'ora su 585; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 705 | 91 | riferimento |
| Modello completo (GitHub) | 740 | 114 | non accettato |
| Coefficienti formato Mango | 721 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 679 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 21.3, 17.1, 6.1, -0.0, 156.6
Previsioni per 20261228: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
