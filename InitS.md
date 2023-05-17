## LIBRERIE

Per prima cosa dovrai installare le librerie richieste per far sì che il bot funzioni correttamente.
Aprendo un terminale, esegui questi comandi:

```bat
pip install requests
pip install discord
pip install PyYaml
```

## TOKEN

Per prendere il token del bot, dovrai seguire tutto lo Step 1 di questa [Guida](https://discord.com/developers/docs/getting-started#step-1-creating-an-app)

## SERVER ID

Il server ID è un ID univoco che Minecraft-italia assegna ad ogni server nella lista.

Per sapere l'ID di un server, ti basterà eseguire questo script:

```py
import requests

srv = str(input("Nome server: "))

url = "https://minecraft-italia.net/lista/api/server/info"
params = {"name": srv}

response = requests.get(url, params=params)

if response.status_code == 200:
    data = response.json()
    print("Il valore 'id' è:", data.get("id"))
elif response.status_code == 404:
    print(f"\n\nIl server {srv} non è presente nella lista. Assicuarati di aver messo il nome corretto.")
    print("https://minecraft-italia.net/lista/")
else:
    print("Errore nella richiesta:", response.status_code)
```

## CHANNEL ID

Il Channel ID è l'ID del canale in cui vorrai far mandare al bot il messaggio di coloro che non hanno mai votato.
Per prendere questo ID ti basterà attivare la modalità sviluppatore su Discord

![Modalità sviluppatore](https://github.com/akaserra/mcita-votebot/assets/105589680/acab4534-d733-4e7c-aaa4-2427665445ae)

Dopodichè per prendere l'ID del canale ti occorrà fare click destro sul canale e premere il Bottone Copia ID Canale.

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/37a6c0f4-9f18-43d0-84a0-7196e3561e1e)

## USERNAME FILE

Qui dovrete semplicemente mettere il nome del file .json dove verranno registrati i nomi con il numero delle volte in cui essi non hanno votato.

**‼️Dopo il nome lasciare l'estensione ovvero .json‼️**

## STAFFER FILE

Anche qui dovrete mettere il nome del file .yaml dove verranno registrati i nomi da sottoporre al controllo.

**‼️Dopo il nome lasciare l'estensione ovvero .yaml‼️**

## REMINDER TIME

Qui dovrete inserire l'ora ed il minuto in vuoi che venga inviato il messaggio. Il messaggio, normalmente, verrà inviato una volta al giorno ma se riavvii il bot dopo l'ora prestabilita, il bot rimanderà il messaggio.

**‼️minecraft-italia.net resetta i voti dopo le 00:00, perciò inserisci un orario che venga prima di questo‼️**

## REMINDER MESSAGE

Il reminder message è il messaggio che verrà inviato dal bot all'orario prestabilito con la lista degli username non votanti. 
Consiglio di lasciare lo _\n_ per rendere il messaggio più leggibile.

![image](https://github.com/akaserra/mcita-votebot/assets/105589680/34ba9faa-e4fc-4920-bdb4-666cbedd9606)

Il numero 22 rappresenta il numero delle volte in cui l'utente non ha non votato il server. Potrai modificare i messaggi all'interno della funzione `controllo_auto`
