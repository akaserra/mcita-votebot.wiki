Il comando `rmvstaffer` serve per rimuovere dalla lista degli staffers o un staffer.

### Sintassi

`Prefisso`rmvstaffer *args

Esempio: **.rmvstaffer akarta bob godo**

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/451e10c0-5476-442c-ab80-9e151c8747c9)

### Permessi

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/d028ed9e-f633-499c-8861-1a9e2758a9bd)

In questo caso ho dato l'accesso all'esecuzione del comando a due ruoli _Head Staff_ e _Owner_

Se invece vorresti dare l'accesso a solamente un ruolo, sostituisci quella stringa con questa:

```py
@commands.has_role("Ruolo")
```

**‼️ Ricorda di mettere le maiuscole e minuscole corrette al nome del ruolo ‼️**

### Messaggi

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/2e88d4d1-6283-4722-ab90-c8e604838d18)

Il messaggio soprastante verrà inviato nel caso lo staffer venga rimosso con successo dalla lista.

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/393c0ff9-9191-4684-999c-ba0313240caf)

Il messaggio soprastante verrà inviato nel caso lo staffer non esista nella lista perciò non può essere rimosso.