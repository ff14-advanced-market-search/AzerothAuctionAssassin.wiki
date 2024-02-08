# Installation

1. Download the App from our releases page: [Windows Releases](https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/releases/)

<img width="593" alt="image" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/5371a41d-4d93-4ff1-a876-e5f28c050516">

2. [Setup a discord channel with a webhook url for sending the alert messages](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks).

<img width="1042" alt="image" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/b611d07f-c9d3-4857-a707-ddbb491d498d">

3. Go to the [Saddlebag Exchange Discord](https://discord.gg/SYv8854Tbr) and generate a token with the command `/wow auctionassassintoken`.  Only available for Super Fancy and Elite [Patreon Supporters](https://www.patreon.com/indopan).

<img width="544" alt="Screenshot 2024-01-28 at 2 54 35 PM" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/87d38aeb-012b-4693-9a22-004a7de1ae11">

<img width="564" alt="Screenshot 2024-01-28 at 2 54 48 PM" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/256c05fd-1efe-4f82-add9-c8fa11169d6c">

4. Go to https://develop.battle.net/access/clients and create a client, get the blizzard oauth client and secret ids.  You will use these values for the `WOW_CLIENT_ID` and `WOW_CLIENT_SECRET` later on.

<img width="1304" alt="image" src="https://github.com/ff14-advanced-market-search/mega-alerts/assets/17516896/e954289a-ccbc-4afb-9f66-897bbc68f677">

<img width="633" alt="image" src="https://github.com/ff14-advanced-market-search/mega-alerts/assets/17516896/595fee57-e0db-4910-995d-5b5ae48190a2">

<img width="1396" alt="image" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/f1659009-e10a-4883-919e-89728164ebf5">

<img width="1395" alt="image" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/fc3cbecb-54e9-49ba-b63e-f7a8ee0efcd7">

# Note on upload times

Blizzard only sends out new AH data to the API one time per hour, the rest of the time AAA will sit and wait for new data to come out before sending more alerts. You can see what minute of each hour blizzard releases new data for your realm [here on our upload times page to find when new alerts will be sent to you.](https://saddlebagexchange.com/wow/upload-timers)
