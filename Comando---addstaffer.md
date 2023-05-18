Il comando `addstaffer` serve per aggiungere alla lista degli staffers o un staffer.

**Per far sì che le aggiunte abbiano effetto, è necessario riavviare il bot**

### Sintassi

`Prefisso`addstaffers *args

Esempio: **.addstaffer akarta bob godo**

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/34661070-4c86-4328-a7bd-859bec1f0279)

### Permessi

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/c7a75f74-c3bc-48c5-ac97-91cea016ce55)

In questo caso ho dato l'accesso all'esecuzione del comando a due ruoli _Head Staff_ e _Owner_

Se invece vorresti dare l'accesso a solamente un ruolo, sostituisci quella stringa con questa:

```py
@commands.has_role("Ruolo")
```

**‼️ Ricorda di mettere le maiuscole e minuscole corrette al nome del ruolo ‼️**

### Messaggi

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/dd495d40-386f-4957-8362-1e4515f06c7d)

Il messaggio soprastante verrà inviato nel caso uno staffer sia già presente nella lista.

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/f992fccc-12eb-4f3a-b75f-dbe5383ecaa2)

Il messaggio soprastante verrà inviato nel caso uno staffer venga aggiunto con successo alla lista.