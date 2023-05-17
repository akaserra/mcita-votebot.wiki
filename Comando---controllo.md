Il comando `controllo` serve per controllare chi abbia votato. Il comando non influisce sul numero delle volte in cui un utente non abbia votato.

### Sintassi

`Prefisso`controllo

Esempio: **.controllo**

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/a9be5249-bb06-4b14-a5c0-304dd3f87163)

Il primo output vieni inviato nel caso ci fossero staffer che non hanno votato mentre il secondo nel caso tutti hanno votato.

### Permessi

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/05ba11aa-6314-4036-867c-14d9e40cf738)

In questo caso ho dato l'accesso all'esecuzione del comando a due ruoli _Head Staff_ e _Owner_

Se invece vorresti dare l'accesso a solamente un ruolo, sostituisci quella stringa con questa:

```py
@commands.has_role("Ruolo")
```

**‼️ Ricorda di mettere le maiuscole e minuscole corrette al nome del ruolo ‼️**

### Messaggi

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/a6bd5d3f-2d1d-451e-baa0-eff35d8488b2)

Il messaggio soprastante verrà inviato nel caso non ci siano staffers registrati al controllo.

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/1b1403bd-6e77-42f1-8d2e-d42605172710)

Il messaggio soprastante verrà inviato nel caso tutti gli staffers registrati al controllo hanno votato.

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/76d9a96a-346a-4f60-b00d-603a943db5a9)

Il messaggio soprastante verrà inviato nel caso tutti ci siano degli staffers registrati che non hann votato.