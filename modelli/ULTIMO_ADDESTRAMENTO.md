# Ultimo addestramento - 02/12/2026 05:58

Dati: 7356 quarti d'ora su 80 giorni (2026-09-12 - 2026-12-01).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 672 quarti d'ora su 672; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 734 | 117 | riferimento |
| Modello completo (GitHub) | 750 | 144 | non accettato |
| Coefficienti formato Mango | 731 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 699 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 30.8, 9.5, 6.6, -0.0, 223.8
Previsioni per 20261202: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
