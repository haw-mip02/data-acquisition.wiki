# Quick Start
Um das Docker Image zu starten muss `docker-compose up` ausgeführt werden.

Da die Credentials standardmäßig nicht gesetzt sind wird nach dem Start ein Index_Error geworfen, da essentielle Parameter fehlen. Daher muss sichergestellt werden, dass die nötigen Parameter übergeben werden die die OAuth Access Token für eine Twitter Application beinhalten.

Diese werden im docker-compose.yml gesetzt

Alternativ kann das Image auch über ein langes Docker-Kommando gestartet werden:
```
docker run --rm -it \
    -e CONSUMER_KEY="myFabolousConsumerKey" \
    -e CONSUMER_SECRET="myFabolouseConsumerSecret" \
    -e ACCESS_TOKEN="myFabolouseAccessToken" \
    -e ACCESS_TOKEN_SECRET="myFabolouseAccessTokenSecret" \
    -e DATABASE_REST_URL="http://myFaboulousRESTServer"\
    my_image_name
```
# Verknüpfung mit notwendigen Modulen

Damit das Docker Image funktioniert muss dieser Container mit dem Container der Gruppe "Data Managemant" über Docker Links verknüpft werden. 

# Konfigurations-Parameter
Soll das Programm lokal gestartet werden müssen die folgenden Variablen im Aufruf eingegeben werden. Siehe Seite "Funktionsweise TwitterStream" unter dem Abschnitt "Aufruf des Skripts".

Dieses Image wird durch folgende Environment-Variablen konfiguriert:

| **Parameter** | **Required** | **Default** | **Definition** |
|---------------|:------------:|:----------:|:---------------:|
| `CONSUMER_KEY` | yes | '' |Der Consumer Key der von Twitter bereitgestellt wird, im Default ist der Wert leer |
| `CONSUMER_SECRET` | yes | '' | Das Consumer Secret das von Twitter bereitgestellt wird, im Default ist der Wert leer |
| `ACCESS_TOKEN` | yes | '' | Der Access Token der von Twitter bereitgestellt wird, im Default ist der Wert leer |
| `ACCESS_TOKEN_SECRET` | yes | '' | Das Token Secret der von Twitter bereitgestellt wird, im Default ist der Wert leer |
| `TWEET_THRESHOLD` | no | 20 | Die Anzahl der Tweets die intern gebuffert und dann gebündelt an die Persistenz weiter gegeben werden. Diese Variable wird im Dockerfile auf 20 gesetzt |
| `DATABASE_REST_URL` | yes | '' | Die Host URL an der die REST-Schnittstelle der Datenbank gehostet und angesprochen wird. (z.B https://myDomain.com) |

