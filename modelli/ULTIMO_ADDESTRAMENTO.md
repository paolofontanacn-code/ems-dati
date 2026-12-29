# Ultimo addestramento - 29/12/2026 21:27

Dati: 7749 quarti d'ora su 85 giorni (2026-09-12 - 2026-12-28).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 585 quarti d'ora su 585; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 671 | 101 | riferimento |
| Modello completo (GitHub) | 681 | 118 | non accettato |
| Coefficienti formato Mango | 661 | - | non accettati |
| Logica fuzzy (inerzia casa 3 h, oblio 0.98, ore dei giorni prima) | 647 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 21.2, 17.9, 6.8, -0.0, 168.8
Previsioni per 20261230: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
