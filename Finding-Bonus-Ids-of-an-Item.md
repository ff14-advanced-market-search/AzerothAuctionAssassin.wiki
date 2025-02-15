
https://github.com/user-attachments/assets/da0ec3b1-cbe7-4454-be52-630ffe05398c

to speed up the process

```
import requests
import os
import json
WOW_CLIENT_ID = os.getenv("WOW_CLIENT_ID")
WOW_CLIENT_SECRET = os.getenv("WOW_CLIENT_SECRET")

def get_access_token():
    response = requests.post(
        "https://oauth.battle.net/token",
        data={"grant_type": "client_credentials"},
        auth=(WOW_CLIENT_ID, WOW_CLIENT_SECRET),
    )
    if response.status_code != 200:
        raise Exception(
            f"Failed to get blizzard oauth access token. Try again at: https://develop.battle.net/access/clients . Status code: {response.status_code}, Response: {response.text}"
        )
    access_token_raw = response.json()
    if "access_token" not in access_token_raw:
        raise Exception(f"No access token in response. Response: {access_token_raw}")
    return access_token_raw["access_token"]

def download_realm_to_json_to_file(realm_id):
    access_token = get_access_token()
    response = requests.get(
        f"https://us.api.blizzard.com/data/wow/connected-realm/{str(realm_id)}/auctions?namespace=dynamic-us&locale=en_US",
        headers={"Authorization": f"Bearer {access_token}"},
    )
    
    with open(f"test.realm_data.json", "w") as f:
        json.dump(response.json(), f)

def find_matching_item_id_and_price(item_id, price):
    with open(f"test.realm_data.json", "r") as f:
        data = json.load(f)
    matching_auctions = []
    for auction in data["auctions"]:
        if auction["item"]["id"] == item_id:
            if auction["buyout"] == price*10000:
                matching_auctions.append(auction)
    return matching_auctions

def construct_ilvl_data(auctions):
    ilvl_data_format = {
        "ilvl": 545,
        "buyout": 1000000000000,
        "sockets": False,
        "speed": False,
        "leech": False,
        "avoidance": False,
        "item_ids": [],
        "required_min_lvl": 70,
        "required_max_lvl": 70,
        "max_ilvl": 545,
        "bonus_lists": []
    }
    formatted_data = []
    for auction in auctions:
        temp_data = ilvl_data_format.copy()
        temp_data["item_ids"] = [auction["item"]["id"]]
        temp_data["bonus_lists"] = auction["item"]["bonus_lists"]
        formatted_data.append(temp_data)
    return formatted_data

def get_desired_ilvl_list():
    with open(f"AzerothAuctionAssassinData/desired_ilvl_list.json", "r") as f:
        data = json.load(f)
    return data

def add_ilvl_data_to_desired_ilvl_list(desired_ilvl_list, new_ilvl_data):
    new_entry = True
    for item in new_ilvl_data:
        if item not in desired_ilvl_list:
            desired_ilvl_list.append(item)
            new_entry = False
    if new_entry:
        print("No new entries found")
    # sort by item_ids
    desired_ilvl_list.sort(key=lambda x: x["item_ids"][0])
    return desired_ilvl_list

def write_ilvl_data_to_file(ilvl_data):
    with open(f"AzerothAuctionAssassinData/desired_ilvl_list.json", "w") as f:
        # with indent 2
        json.dump(ilvl_data, f, indent=2)

def main():
    # get bonus data of new items

    # download_realm_to_json_to_file(3678)
    new_auctions = find_matching_item_id_and_price(224591, 399999)
    # print as json
    print(json.dumps(new_auctions, indent=2))
    if len(new_auctions) == 0:
        print("No matching entries found")
        return
    new_ilvl_data = construct_ilvl_data(new_auctions)

    # get desired ilvl list
    desired_ilvl_list = get_desired_ilvl_list()

    # add ilvl data to desired ilvl list
    desired_ilvl_list = add_ilvl_data_to_desired_ilvl_list(desired_ilvl_list, new_ilvl_data)

    # write ilvl data to file
    write_ilvl_data_to_file(desired_ilvl_list)

if __name__ == "__main__":
    main()
```