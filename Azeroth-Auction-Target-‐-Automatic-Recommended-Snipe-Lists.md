<details>
<title>depreciated</title>


# Automatic Recommended Snipe Lists

<img width="550" alt="image" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/e3edb31c-4a5a-41c6-a73b-46d9e0adda0f">

# Description

This works like our [Marketshare Overview](https://saddlebagexchange.com/wow/marketshare) which uses TSM data to find the highest gold earning items for you to snipe.  We then add a discount percent so you get it at a good price.

# Install

Requires git, python3 and python3-pip

```
git clone https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin.git
cd AzerothAuctionAssassin
pip install -r requirements.txt
python AzerothAuctionTarget.py
```

# How to use

Go to the **Recommendations** page and select what you want to snipe.  Here we look for recipes and formulas worth at least 2k at 50% less than the normal price. 

<img width="1491" alt="image" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/f345754f-5021-4905-a13c-46bb1df529d7">

This will then create a list of items and prices that match that.  Click the `Save Data` button to **overwrite** your `desired_items.json` and make a new snipe list!  Then just start up your AAA app and it will find the new snipe list (you will need to close out and restart AAA when using AAT).

**Note:** This is for beginners who don't know what to snipe or for the start of an expansion.  It will erase your old `desired_items.json` for AAA, but your old item lists are automatically saved to the `AzerothAuctionAssassinData/backups` folder and you can find them all there.

<img width="711" alt="image" src="https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin/assets/17516896/3686ad37-b162-4adb-8c9b-40b76a0ac079">


</details>
