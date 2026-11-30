# Ultimo addestramento - 30/11/2026 05:10

Dati: 7164 quarti d'ora su 78 giorni (2026-09-12 - 2026-11-29).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 672 quarti d'ora su 672; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 712 | 134 | riferimento |
| Modello completo (GitHub) | 716 | 120 | non accettato |
| Coefficienti formato Mango | 709 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 690 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 42.5, 0.0, 7.1, -0.0, 298.8
Previsioni per 20261130: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
