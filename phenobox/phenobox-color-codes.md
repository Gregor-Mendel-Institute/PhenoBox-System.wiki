# Color Codes

|Color|State|Meaning|Mitigations|
|---|---|----|---|
|![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Green|Solid|Ready|
|![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Blue| Solid | Working|
|![#f03c15](https://placehold.it/15/f49b42/000000?text=+) Orange|Solid| Unable to read QR code|Ensure QR code faces camera and is clean and visible|
|![#f03c15](https://placehold.it/15/f03c15/000000?text=+) Red| Solid | Unable to upload picture| Check server status.|
|||Unable to load data from server|Check server status.
|||Unable to authenticate to server|Check server status.
|||Unable to create snapshot on server| Check server status.
|||Unable to connect to server|Check connection to server. Check server status.
|![#f03c15](https://placehold.it/15/f49b42/000000?text=+) Orange; ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Blue| Blinking;Blinking| Door was opened unexpectedly| Close door and start again.
|![#f03c15](https://placehold.it/15/f49b42/000000?text=+) Orange|Blinking|Unable to capture image| Check camera focus settings. Restart camera
|||Unable to Connect to camera| Check connection to camera. Restart camera.
|||Unable to retrieve image from camera| Check connection to camera. Restart Camera.
|![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Blue| Blinking| Plant already processed for current timestamp| Complete current timestamp
|![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Green;![#1589F0](https://placehold.it/15/1589F0/000000?text=+) Blue|Blinking;Blinking| Shutting down | Wait