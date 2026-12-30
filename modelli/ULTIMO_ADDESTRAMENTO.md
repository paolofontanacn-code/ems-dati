# Ultimo addestramento - 30/12/2026 17:57

Dati: 7845 quarti d'ora su 86 giorni (2026-09-12 - 2026-12-29).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 585 quarti d'ora su 585; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 658 | 104 | riferimento |
| Modello completo (GitHub) | 680 | 89 | non accettato |
| Coefficienti formato Mango | 652 | - | non accettati |
| Logica fuzzy (inerzia casa 3 h, oblio 0.98, ore dei giorni prima) | 636 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 24.4, 16.9, 5.3, -0.0, 193.9
Previsioni per 20261231: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
