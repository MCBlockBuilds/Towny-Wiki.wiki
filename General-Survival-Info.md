# General Survival Info and Commands 


Besides Towny, we also offer many other features such as jobs, chest shops, set homes, auction house, server shop, and many more to make the Towny Survival experience more fun. This page goes over these features and their related commands.

Jump To: 
* [Jobs](#jobs)
* [Chest Shops (Player Shops)](#chest-shops)
* [Sethomes](#sethomes)
* [Server Shop](#server-sell-and-buy-shop)
* [Auction House](#auction-house)


# Jobs 

Jobs allow you to make money from doing common tasks like farming or mining. They are a great way to make an easy income on the server.  

You can view available jobs by doing `/jobs browse`, this will open a GUI that you can choose and view info on jobs.  
To view info on a job **_left-click_** its icon  
To join a job **_right-click_** on its icon  
To leave a job **_middle-click_** its icon  

The jobs you can choose from include...
* Builder
* Miner
* Hunter
* Explorer
* Fisherman
* Farmer
* Brewer
* Crafter
* Enchanter
* Woodcutter  


# Chest Shops  

Chest shops are a great way to make money on the server. They work by allowing you to sell items inside a chest to other players. They can also be used to buy items from others that are willing to sell.  

To get started with chest shops you will need a sign and a chest. Place the chest and then place a sign on it.  

Chest shops can be configured to allow others to buy from the chest or allow others to sell to the owner of the chest.

**The following are different ways to configure a chest shop sign:**  

### Buy shop (You sell to the player and make money)  

![An example of a buy shop sign](https://media.mcblockbuilds.net/images/buy_diamond.png)  
**First Line:** Blank (Will be filled with your name if you don't put it)   
**Second Line:** Amount you want to sell per click of the sign  
**Third Line:** Price to sell items at. Formatted as `B 10` where 10 is the price **or** `B Free` which allows you to give away items for free  
**Fourth Line** Item name or ? (? makes it so an item in the chest already is set to the item to sell. You can also right-click the sign with an item to set it)  
After you finish editing the sign it should display the following:  
![An example of a sign after being placed](https://media.mcblockbuilds.net/images/buy_placed1.png)  
Q 1 shows that the chest is selling 1 item per click  
C 4 shows that there are 4 items available in the chest  
B 100 shows the buy price

***

### Sell shop (You buy from other players and the player selling to you makes money)  

![An example of a sell shop sign](https://media.mcblockbuilds.net/images/sell_diamond.png)  
**First Line:** Blank or your name (Will be filled with your name if you don't put it)  
**Second Line:** Amount you want to buy from a player per click of the sign  
**Third Line:** Price to buy items at. Formatted as `S 10` where 10 is the amount you will pay to the player selling **or** `S Free` which allows others to give items to you for free  
**Fourth Line** Item name or ? (? makes it so an item in the chest already is set to the item to sell. You can also right-click the sign with an item to set it)  
After you finish editing the sign it should display the following:  
![An example of a sign after being placed](https://media.mcblockbuilds.net/images/sell_placed.png)  
Q 1 shows that the chest is selling 1 item per click  
C 4 shows that there are 4 items available in the chest  
S 100 shows the sell price  

### Buy and sell shop (Identical to those above except it can sell and buy at the same time)  

![An example of a buy and sell sign](https://media.mcblockbuilds.net/images/buy_and_sell.png)  
These signs have identical fields except for the third line where instead of just `B 100` or `S 100` you can put `B 100 : S100` which allows for you to buy and sell with a chest.
# Sethomes
# Server Sell and Buy Shop


# Auction House
Along with the other shop systems above, we also support and auction house.  Players can buy and sell, as well as browse available items.  To view the listings on the Auction House do ``/ah``, and to list your own items do ``/ah sell <price>`` and hold the item you want to sell.  Auction house items will eventually expire after 30 days of being up.