# Ultimo addestramento - 02/01/2027 01:05

Dati: 8133 quarti d'ora su 89 giorni (2026-09-12 - 2027-01-01).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 608 quarti d'ora su 608; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 712 | 126 | riferimento |
| Modello completo (GitHub) | 716 | 111 | non accettato |
| Coefficienti formato Mango | 681 | - | ACCETTATI |
| Logica fuzzy (inerzia casa 3 h, oblio 0.98, ore dei giorni prima) | 670 | - | ACCETTATA |

Consumi per le decisioni: logica fuzzy.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 16.4, 22.6, 8.7, -0.0, 163.4
Previsioni per 20270102: accettate (consumi: logica fuzzy (migliore delle previsioni del Mango)).
