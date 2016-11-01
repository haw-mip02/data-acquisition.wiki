Im Folgenden wird die Funktionsweise des Python-Skripts erklärt. Das Lesen dieser Seite ist nur nötig, falls man das Skript erweitern möchte. Zum produktiven Verwenden des Streams sollte auf das Docker-Image zurückgegriffen werden.

## Vorbereitung
Es wird benötigt:
* Python 3 (funktioniert vermutlich auch mit Python 2)
* `pip install -r requirements.txt`
* Twitter-OAuth-Credentials

## Aufruf des Skripts
Zum Starten des Skripts müssen 5-6 Parameter angegeben werden:
```
python twitter_stream.py 'CONSUMER_KEY' 'CONSUMER_SECRET' 'ACCESS_TOKEN' 'ACCESS_TOKEN_SECRET' 'TWEET_THRESHOLD' 'DATABASE_REST_URL' 
```

Die ersten vier Parameter repräsentieren die OAuth-Credentials, die zu einem Twitter-Account gehören. Der fünfte Parameter beschreibt die Anzahl der Tweets die gebufferd an die Persistenz übergeben werden. Die Database_Rest_URL ist der Hostteil der URL an der die REST Schnittstelle gehostet und angesprochen wird. (z.B https://myDomain.com)  
Zum Aktivieren des Debuggings kann nach der Database_Rest_URL noch eine `1` oder `True` übergeben werden.

## Was macht das Skript?
Mittels tweepy startet das Skript einen Twitter-Stream, der von der Twitter Streaming API bereitgestellt wird.

Für jeden Tweet, der erhalten wird, wird die Funktion `TweetListener.on_data` ausgeführt. Diese Funktion schreibt jeden erhaltenen Tweet in eine Sammel-Liste.
Sobald diese Liste eine bestimmte Größe erreicht hat, werden die Tweets der Sammel-Liste an das Persistenz-REST-Interface übergeben. Anschließend wird die Sammel-Liste geleert und das Sammeln beginnt von vorne.