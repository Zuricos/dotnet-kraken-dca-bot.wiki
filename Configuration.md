### Configuration
Here are the configuration explained. For deployment set them to your liking in the docker compose and the secrets json files. For development set them in a .env file in the root directory of the repo and for the secrets use the tool dotnet user-secrets. As explained in the page for development.

```json
"Secrets": {
        // the public key generated on kraken pro
        "ApiKey": "<kraken api public key>", 
        // the private key generated on kraken pro
        "ApiSecret": "<kraken api private key>"

    }
"MailSecrets": {
        // the 16 char google application password whithout whitespaces
        "GoogleAppPassword": "<google app password 16 chars (without whitespace)>",
        // email adress of the sending google account
        "SenderEmail": "<sender mail>@gmail.com", 
        // your email adress where you want to receive the mail
        "ReceiverEmail": "<receiver email>"
    }
```

```bash
OrderOptions__Type=Limit # Limit or Market supported
OrderOptions__Fee=0.4   # in percent
OrderOptions__MinOrderVolume=0.00005 # Order Size of the Crypto to buy, 0.00005 is min. order size for bitcoin on kraken
OrderOptions__AskMultiplier=1.00001 # Multiplier for the current ask price. When using limit order.
OrderOptions__CryptoPair=XBTCHF # crypto pair to buy on kraken see https://docs.kraken.com/api/docs/rest-api/get-tradable-asset-pairs/

BalanceOptions__DefaultTopupDayOfMonth=26 # default day where you top up your kraken portfolio
BalanceOptions__ReserveFiat=100 # amount of fiat you'd like to not have the bot automatically invested

WaitOptions__MinWaitTime=00:00:10 # min wait time between check intervals
WaitOptions__MaxWaitTime=01:00:00 # max wait time between check intervals

CultureOptions__CultureString=de-CH # your culture code. Use it for the region where you live. -> is used to determine holidays for calculating the next top up
CultureOptions__CountyCode=CH-ZH # same as above but for the county look up on date.nager.at
CultureOptions__Fiat=CHF # your currency for logging and potential other features

MailOptions__HourOfDay=6 # At which time you like to get the mail (24h format UTC) Default to 6 o'clok if not set
MailOptions__CryptoPair=XBTCHF #same as in OrderOptions
MailOptions__Crypto=BTC # the crypto your bying (for Mail stuff)
MailOptions__Fiat=CHF # same as in CultureOptions
MailOptions__HistoryStartDate # from which date the mail service should fetch closed orders from kraken. Format: yyyy-MM-dd -> if not this format service wont start

```