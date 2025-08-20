# Alchemy

1. Login to Alchemy.
2. Navigate to Apps.
3. Copy the key.
4. Contents of `CARTESI_BLOCKCHAIN_HTTP_AUTHORIZATION` will have the form: `Authorization:Bearer PROJECT_KEY_CONTENTS`

<img width="1255" height="288" alt="image" src="https://github.com/user-attachments/assets/6c101f99-fd9c-426e-98b2-babceca98946" />

ref. https://www.alchemy.com/docs/how-to-use-api-keys-in-http-headers

# Google

1. Login to Google cloud.
2. Access the project [credentials](https://console.cloud.google.com/apis/api/blockchain.googleapis.com/credentials) page.
3. Copy the key.
4. Contents of `CARTESI_BLOCKCHAIN_HTTP_AUTHORIZATION` will have the form: `X-goog-api-key:PROJECT_KEY_CONTENTS`

<img width="1021" height="610" alt="google-api-key-location" src="https://github.com/user-attachments/assets/3f8921dd-199f-4508-bddd-f64bc7ff12ac" />

# Metamask/Infura

1. Login to Metamask / Infura
2. Select the API key, then configure
3. Copy the key.
4. encode as base64. eg. `RESULT=$(echo -n ':PROJECT_KEY_CONTENTS' | base64)`.
4. Contents of `CARTESI_BLOCKCHAIN_HTTP_AUTHORIZATION` will have the form: `Authorization:Basic RESULT_CONTENTS`

<img width="1032" height="204" alt="image" src="https://github.com/user-attachments/assets/eba3fa16-641f-401e-afec-bfa69e88f451" />
