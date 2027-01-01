# Ultimo addestramento - 01/01/2027 19:08

Dati: 8037 quarti d'ora su 88 giorni (2026-09-12 - 2026-12-31).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 585 quarti d'ora su 585; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 657 | 132 | riferimento |
| Modello completo (GitHub) | 721 | 105 | non accettato |
| Coefficienti formato Mango | 660 | - | non accettati |
| Logica fuzzy (inerzia casa 3 h, oblio 0.98, ore dei giorni prima) | 654 | - | non accettata |

Consumi per le decisioni: previsioni del Mango.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 11.6, 24.8, 12.8, -0.0, 147.5
Previsioni per 20270101: non accettate (non migliore del Mango).
Previsioni per 20270102: non accettate (non migliore del Mango).
