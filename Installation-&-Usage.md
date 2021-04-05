## Pre-Requisites

* A Mongo DB instance (self-hosted or Mongo Atlas) with a URI.
* Discord Bot Token [(Guide)](https://discordjs.guide/preparations/setting-up-a-bot-application.html#creating-your-bot)

## Local Installation

1. Clone the repo.
```sh
https://github.com/cnnor/Maya.git
cd Maya
```
2. Install dependencies.
```sh
npm install
```
3. Remove `-example` from `.env-example` and replace variables.
```
TOKEN=DISCORD BOT TOKEN
OWNER_ID=USER ID OF THE OWNER
MONGO_URI=URI TO YOUR MONGO DATABASE
```
4. Start using ts-node and Nodemon.
```sh
npm run start
```

