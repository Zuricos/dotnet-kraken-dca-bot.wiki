Here are Installation Guides of older versions.
# V1.0.1
## Prerequisites
- Kraken Pro API Keys
    - DCA - Service: 
        - Funds Permission: Query
        - Orders and Trades: Create & Modify orders
    - Mail - Service:
        - Funds Permission: Query
        - Orders and Trades: Query open orders & trades
        - Orders and Trades: Query closed orders & trades
- Google Account with 16 char Application Password. (Required for mail-service)

## Installation
1. Copy the compose.yaml and the docker.*.secrets-template.json files to a directory.

2. In the shell go to this directory.

3. Open the compose.yaml and set the environment variable to your liking. Look [Configuration](#configuration) for explanation of the configs.

    a. If mail-service bot is not what you want, removed it from the yaml file as it is optional also the postgre is then not needed.

4. Copy each docker.*.secrets-template.json like:

    ```bash
    cp docker.dca.secrets-template.json docker.dca.secrets.json
    ```
    
    And fill them with your secrets. 
    Note: As long as a file ends with *secrets.json it is ignored in git.

5. Run 
    ```bash
    docker compose up --detached
    ```

6. Make a standing order to kraken for the default topup day of month.