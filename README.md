# Gestionale Rivenditori D’Errico

App responsive pubblicata da GitHub Pages. Database e login su Supabase con RLS, export Excel locale dal browser.

## Pubblicazione
In repository Settings > Pages seleziona Deploy from a branch, main, /(root). Il file index.html è già configurato con URL e chiave publishable del progetto Supabase; nessuna chiave segreta è salvata qui.

## Accesso
Registrare l'account amministratore dal sito (con conferma email). L'amministratore deve essere abilitato nella tabella public.memberships solo dopo la registrazione. I collaboratori si registrano e sono autorizzati dall'admin nella sezione Dati & sicurezza.

## Sicurezza
Non caricare backup, Excel, SQL di inizializzazione o dati privati sul repository pubblico. Il frontend è pubblico ma i dati nel database sono protetti da Supabase RLS.
