# Tutorial de instalação Firebase 

Tutorial baseado no video [Tutorial](https://www.youtube.com/watch?v=yCBecuxzUuU)

Rode um `npm install` na pasta frontend para instalar as dependencias.

## Peça acesso ao projeto no firebase

[Firebase](https://console.firebase.google.com/u/0/project/remedius-68716/overview?hl=pt-br)

## Gere um nova conta de serviço (Chave privada)

Link em [Conta de Serviço](https://console.firebase.google.com/u/0/project/remedius-68716/settings/serviceaccounts/adminsdk?hl=pt-br)

Mova o arquivo json gerado para a raiz da pasta frontend

## Adicionando as credenciais

Rode o comando `eas credentials`

Escolha as opções 'Android > production > Google Service Account > Manage your Google Service Account Key for Push Notifications (FCM V1) > Set up a Google Service Account Key for Push Notifications (FCM V1)'

## Configure a google-service.json

Lá embaixo

[google-service](https://console.firebase.google.com/u/0/project/remedius-68716/settings/general/android:com.remedius.remedius?hl=pt-br)

Cole na raiz da pasta do frontend

## Configure o app.json

Crie um chave-valor dentro de android 

`"googleServicesFile": "./google-services.json",`