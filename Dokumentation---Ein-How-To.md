# Quick Start

***

Um das Docker Image zu starten muss `docker-compose` ausgeführt werden.

Da die Credentials nicht gesetzt sind wird als erstes vermutlich ein 401 Fehler geworfen. Daher muss als nächstes sichergestellt werden, dass die nötigen Parameter übergeben werden die die Access Token für eine Twitter Application beinhalten.

Diese werden im docker-compose.yml gesetzt

| **Parameter** | **Definition** |
|----------|:-------------:|------:|
| `CONSUMER_KEY` |Der Consumer Key der von Twitter bereitgestellt wird, im Default ist der Wert leer |
| `CONSUMER_SECRET` | Das Consumer Secret das von Twitter bereitgestellt wird, im Default ist der Wert leer |
| `ACCESS_TOKEN` | Der Access Token der von Twitter bereitgestellt wird, im Default ist der Wert leer |
| `ACCESS_TOKEN_SECRET` | Das Token Secret der von Twitter bereitgestellt wird, im Default ist der Wert leer |

