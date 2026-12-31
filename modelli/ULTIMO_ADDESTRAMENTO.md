# Ultimo addestramento - 31/12/2026 21:11

Dati: 7941 quarti d'ora su 87 giorni (2026-09-12 - 2026-12-30).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 585 quarti d'ora su 585; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 661 | 127 | riferimento |
| Modello completo (GitHub) | 683 | 109 | non accettato |
| Coefficienti formato Mango | 666 | - | non accettati |
| Logica fuzzy (inerzia casa 3 h, oblio 0.98, ore dei giorni prima) | 650 | - | non accettata |

Consumi per le decisioni: previsioni del Mango.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 21.9, 19.4, 4.7, -0.0, 180.4
Previsioni per 20270101: non accettate (non migliore del Mango).
