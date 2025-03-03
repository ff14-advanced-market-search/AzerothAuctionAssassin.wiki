## Python

First open a terminal (think of it like a macro for your computer).

- [Windows](https://www.youtube.com/watch?v=Sv38GGoPcoI)
- [Mac](https://www.youtube.com/watch?v=i21v35DqAYs)

Required software (with guides on installation):
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Python](https://www.python.org/downloads/)
- [Python Pip](https://pip.pypa.io/en/stable/installation/)

To install open a command line and run: 

```
git clone https://github.com/ff14-advanced-market-search/AzerothAuctionAssassin.git
cd AzerothAuctionAssassin
pip install -r requirements.txt
```

Then you can run the code with:

```
python AzerothAuctionAssassin.py
```

You can update to the latest versions by running the following inside your `AzerothAuctionAssassin` folder:

```
git pull
```

You can also run the mega-alerts directly for free if you want to set up your files manually.

```
python mega_alerts.py
```

_______

If you still get errors about not having python packages or not being able to import packages install them directly:

```
python -m pip install certifi
python -m pip install charset-normalizer
python -m pip install idna
python -m pip install PyQt5
python -m pip install PyQt5-Qt5
python -m pip install PyQt5-sip
python -m pip install requests
python -m pip install tenacity
python -m pip install urllib3
python -m pip install pandas
```

## Docker

You can also run this on a linux server with docker using the container `cohenaj194/azerothauctionassassin`, we will update the guides soon but they are similar to the legacy mega alerts tool: 


https://github.com/ff14-advanced-market-search/mega-alerts?tab=readme-ov-file#different-ways-docker