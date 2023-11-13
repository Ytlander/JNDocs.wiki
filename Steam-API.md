### Steam API anteckningar

## Vecka 1
För att se dokumentation över alla interfaces gå till http://api.steampowered.com/ISteamWebAPIUtil/GetSupportedAPIList/v0001/?key=<your key here>

Localhost funkar bra som domännamn

För att komma åt spelnamn måste include_appinfo läggas till i API anropet. Detta är en bool och behöver därför har värde 1 för att vara aktiverad.

Väldigt smidigt att surfa till API anropet för att kunna titta på JSON objektet som returneras och förstå strukturen.

Hittar inte anrop i Steam API för hur långa spelen är eller vilken score de har. Hittade följande anrop för att komma åt reviews
https://store.steampowered.com/appreviews/${appid}?json=1