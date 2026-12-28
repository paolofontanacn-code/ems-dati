# Ultimo addestramento - 28/12/2026 21:48

Dati: 7653 quarti d'ora su 84 giorni (2026-09-12 - 2026-12-27).

Verifica con il meteo PREVISTO la sera prima (richieste del Mango) in 585 quarti d'ora su 585; negli altri il meteo del dataset (quello usato dal Mango in quel momento).

| Verifica sugli ultimi giorni | Errore medio consumi W | Errore medio FV W | Esito |
|---|---|---|---|
| Previsioni del Mango (registrate) | 692 | 101 | riferimento |
| Modello completo (GitHub) | 733 | 103 | non accettato |
| Coefficienti formato Mango | 698 | - | non accettati |
| Logica fuzzy (inerzia casa 48 h, oblio 0.98, ore dei giorni prima) | 675 | - | non accettata |

Consumi per le decisioni: previsioni del Mango.
Pompa di calore (W per grado sotto 18 C, quadrato/10, x vento/10, x sole/1000, sopra 24 C): 21.9, 17.2, 5.3, -0.0, 163.4
Previsioni per 20261229: non accettate (non migliore del Mango).
