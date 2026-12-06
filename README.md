# PT STUDIO — pacchetto di avvio

Questa cartella contiene una prima base applicativa collegabile a Firebase:
- accesso email/password tramite Firebase Authentication;
- ruoli PT e atleta;
- programmi separati per atleta;
- registrazione risultati serie per serie;
- aggiornamento live tramite Firestore `onSnapshot`;
- regole Firestore per separare i dati dei singoli atleti.

## Importante
Non è ancora un servizio online attivo. Per attivarlo servono un progetto Firebase e una pubblicazione su un hosting HTTPS. Non inserire qui password o credenziali personali. La configurazione Firebase lato web contiene identificativi di progetto, non una password segreta; la sicurezza è demandata alle regole Firestore.

## 1. Crea il progetto Firebase
1. Apri https://console.firebase.google.com/ e crea un progetto chiamato `pt-studio`.
2. Aggiungi una Web App e copia la configurazione Firebase.
3. In Authentication > Sign-in method abilita Email/Password.
4. In Firestore Database crea il database in modalità produzione.

## 2. Crea l'account PT
1. In Authentication > Users crea l'utente con la tua email e una password robusta.
2. L’UID dell’account PT è già stato inserito nei file `index.html` e `firestore.rules`.

Non condividere mai l'UID come se fosse una password; è comunque importante non pubblicare regole permissive.

## 3. Configura Firebase nel file index.html
La configurazione web del progetto `pt-studio-93103` è già inserita in `index.html`. Non devi sostituire i valori di `firebaseConfig`.
Se in futuro ricrei l’app Web, aggiorna questi valori dalle impostazioni del progetto Firebase > Le tue app > Configurazione SDK.

## 4. Pubblica le regole
Apri Firestore > Rules, incolla il contenuto di `firestore.rules` dopo aver sostituito l'UID PT, quindi fai clic su Pubblica.

## 5. Pubblica il sito
Carica `index.html` e `manifest.webmanifest` su un hosting statico HTTPS, ad esempio Firebase Hosting, Netlify o Vercel. Il file `gym-background.jpg` può essere aggiunto nella stessa cartella per applicare la foto palestra scelta come sfondo. In assenza del file, resta lo sfondo scuro.

## 6. Primo accesso atleta
Gli atleti possono creare un account con email e password dal pulsante "Crea account atleta". Dopo la registrazione appariranno nell'elenco PT. Il PT seleziona un atleta e gli assegna la scheda.

## Modello dati
- `users/{uid}`: profilo e ruolo atleta.
- `programs/{athleteUid}`: scheda assegnata dal PT.
- `logs/{athleteUid}/entries/{exerciseId}`: risultati aggiornati dall'atleta.

## Limiti di questa prima base
- L'aggiunta degli esercizi e il salvataggio programma sono già impostati; va completato il flusso di inviti e approvazione degli account prima di un uso commerciale.
- La registrazione atleta è aperta: prima del lancio pubblico è consigliabile passare a inviti controllati.
- Non sono ancora implementati storico per data/sessione, misure corporee, notifiche, recupero password personalizzato, esportazioni e gestione pagamenti.
- Prima di usare dati reali, testare le regole con account PT e almeno due account atleta distinti.

## Sicurezza e privacy
Prima di inserire dati personali reali, pubblicare un'informativa privacy, definire tempi di conservazione e limitare i dati raccolti. Evitare di registrare informazioni sanitarie non necessarie. Le regole qui incluse impediscono all'atleta di leggere programmi e registri appartenenti ad altri UID.
