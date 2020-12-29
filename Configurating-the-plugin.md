# Editing buy and sale price
Item prices are located in the `shops.yml` file. Open it using by downloading it, or right-clicking the file and click "view/edit" (FileZilla). You can see each shop here. Each item should have something that looks like this  
 '14':  
                  type: SHOP  
                  id: IRON_AXE  
                  buy-price: 100.0    
   
The type tells us what the type of store this is. "SHOP" means that you can buy this item. "COMMAND" means that after you buy it, it runs a certain command. This is explained later on.  
To change the price that someone has to pay, you can edit the number after "buy-price: " (make sure there is a space after the colon). You can set any price you want. Make sure to put a ".0" or any other decimal.  
The sale price is a little more complicated. Many items, like the one in the example, do not have a sale price. You can add it though. Press enter after the buy-price line. Make sure that is the same number of spaces in front (AKA alined with the previous line). Now type "sell-price: " (again, with a space). You can enter the sale price here. Remember to follow the same format as before.

