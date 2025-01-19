# Prerequisites
- Kraken Pro API Keys
    - DCA - Service: 
        - Funds Permission: Query
        - Orders and Trades: Create & Modify orders
    - Mail - Service:
        - Funds Permission: Query
        - Orders and Trades: Query open orders & trades
        - Orders and Trades: Query closed orders & trades
- Google Account with 16 char Application Password. (Required for mail-service)

# Installation

## Portainer
1. Copy the docker.*.secrets.json and the stack.env files to a directory on your server, where portainer can reach it. Like "/home/server_user/dca-bot"

2. Fill the docker.*.secrets.json files with your secrets.

3. Open the stack.env and set the environment variable to your liking. Look [Configuration](#configuration) for explanation of the configs.

    a. If mail-service bot is not what you want, removed it from the yaml file as it is optional also the postgre is then not needed.

4. In Portainer add a new stack if you not already have one.

5. Copy the content of compose.yaml or carefully update your compose code to the new version. Make sure you set the path to your secrets file correctly.

6. Upload the stack.env

7. Deploy the stack

8. Make a standing order to kraken for the topup day of month you have set.

## Local Docker Compose
1. Copy the compose.yaml, the docker.*.secrets.json and the stack.env files to a directory.

2. In the shell go to this directory.

3. Open the stack.env and set the environment variable to your liking. Look [Configuration](#configuration) for explanation of the configs.

    a. If mail-service bot is not what you want, removed it from the yaml file as it is optional also the postgre is then not needed.

4. Fill the docker.*.secrets.json files with your secrets.

5. Run 
    ```bash
    docker compose up --detached
    ```

6. Make a standing order to kraken for the default topup day of month.