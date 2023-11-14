### Steam API anteckningar

## Vecka 1
För att se dokumentation över alla interfaces gå till http://api.steampowered.com/ISteamWebAPIUtil/GetSupportedAPIList/v0001/?key=<your key here>

Localhost funkar bra som domännamn

För att komma åt spelnamn måste include_appinfo läggas till i API anropet. Detta är en bool och behöver därför har värde 1 för att vara aktiverad.

Väldigt smidigt att surfa till API anropet för att kunna titta på JSON objektet som returneras och förstå strukturen.

Hittar inte anrop i Steam API för hur långa spelen är eller vilken score de har. Hittade följande anrop för att komma åt reviews
https://store.steampowered.com/appreviews/${appid}?json=1


## Niklas anteckningar från Jacobs presentation 2023-11-14

### Documentation
- [https://steamcommunity.com/dev](https://steamcommunity.com/dev "https://steamcommunity.com/dev")
- https://developer.valvesoftware.com/wiki/Steam_Web_API

### API calls

Fetch with key and SteamID and adjust the URL according to the documentation to get what you need. This returns a JSON that you can parse and manipulate.

Get a user's owned games:
```code
http://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/?key=XXXXXXXXXXXXXXXXX&steamid=XXXXXXXXXXXXX&format=json
```

Get game data by AppID:
```code
https://store.steampowered.com/api/appdetails?appids=
```

### Filtering games

You can use the .filter function on an array.
``` js
arrayName.filter((game) => game.playtime_forever === 0)
```