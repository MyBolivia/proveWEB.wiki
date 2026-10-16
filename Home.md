# proveWEB

Applicazione web Python essenziale per la gestione di utenti: registrazione, login e pagina di benvenuto.

## Avvio

1. Apri una PowerShell nella cartella del progetto.
2. Avvia il server:

```powershell
python server.py
```

3. Apri [http://localhost:8000](http://localhost:8000).

## Funzionalità

- **Login**: verifica email e password nel database SQLite locale.
- **Registrazione**: crea un nuovo utente dal collegamento **Registrati**.
- **Pagina di benvenuto**: viene mostrata dopo un accesso riuscito.
- **Sicurezza delle password**: le password sono salvate come hash PBKDF2 con sale casuale, mai in chiaro.

## Database

Il file `users.db` viene creato automaticamente al primo avvio. Non va pubblicato nel repository perché contiene dati locali degli utenti.

## Struttura

| File | Scopo |
| --- | --- |
| `server.py` | Server HTTP, endpoint di login e registrazione, database SQLite |
| `index.html` | Pagina di login |
| `register.html` | Pagina di registrazione |
| `welcome.html` | Pagina visualizzata dopo il login |
| `style.css` | Stili dell'interfaccia |

## Requisiti

Python 3.10 o una versione successiva. Non sono richieste librerie esterne.