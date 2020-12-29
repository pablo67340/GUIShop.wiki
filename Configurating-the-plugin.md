# Editing buy and sale price
Item prices are located in the `shops.yml` file. Open it using by downloading it, or right-clicking the file and click "view/edit" (FileZilla). You can see each shop here. Each item should have something that looks like this  
```
 '14':  
                  type: SHOP  
                  id: IRON_AXE  
                  buy-price: 100.0    
```
   
The type tells us what the type of store this is. `SHOP` means that you can buy this item. `COMMAND` means that after you buy it, it runs a certain command. This is explained later on.  
To change the price that someone has to pay, you can edit the number after `buy-price: ` (make sure there is a space after the colon). You can set any price you want. Make sure to put a `.0` or any other decimal.  
The sale price is a little more complicated. Many items, like the one in the example, do not have a sale price. You can add it though. Press enter after the buy-price line. Make sure that is the same number of spaces in front (AKA aligned with the previous line). Now type `sell-price: ` (again, with a space). You can enter the sale price here. Remember to follow the same format as before. Here is an example result:
```
'14':  
                  type: SHOP  
                  id: IRON_AXE  
                  buy-price: 55.0   
                  sell-price: 30.0  
```
# Adding an item
You may want to add an item. This is not too hard either. after the last item in a certain shop, press enter and type `'15'` or whatever number come next. Make sure that this number is NOT aligned with the text, but aligned with the previous number. Now press enter and press space two times to align the text with the previous text (not the number). Now type `type: ` and add the type of shop this is. For an item, type `SHOP`, for a command type `COMMAND`. If you are adding an item, press enter (and make sure the cursor is aligned with the previous text) and type `id: `. You can find the id for all the items in Minecraft here: [Minecraft id list](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)  
After entering the id, follow the instructions from the section above to add the price.  
If you are adding a command type shop, follow this outline: 
```
'0':
                  type: COMMAND
                  id: COMPARATOR #this is the item that represent the command
                  buy-price: 200.0 #price (no sell-price here)
                  shop-lore: #you can add the text/ad below
                  - '&aInstand Health' 
                  - '&bNOW'
                  shop-name: '&4Heal Command' #the name that appears in the shop
                  commands: #type the output commands below
                  - effect give {PLAYER_NAME} minecraft:instant_health 2 10 #{PLAYER_NAME} will be replaced with the name of the player who bought this item
                  - say {PLAYER_NAME} purchased {ITEM_SHOP_NAME} for {BUY_PRICE}. #same here
```


