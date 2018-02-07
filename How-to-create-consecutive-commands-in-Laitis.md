## The explanation will be on an example of a pizza order:

**User:** I want a pizza

**Laitis:** Okay, which one?

**User:** Margarita on a thin dough with the addition of olives

**Laitis:** What else?

**User:** No

**Laitis:** Where to deliver?

**User:** Heroes of War Street 25 entrance 1 apartment 42

**Laitis:** Your phone?

**User:** 8 800 555 35 35

**Laitis:** To confirm the order, say "Confirm".

**User:** Confirm

**Laitis:** Opens the website with a message that the order is accepted, or simply send the order to the server and say that the order is accepted.




## Solution Options

* Send each response to the server. It requires the development of logic from the server side (for details see the article "[[Server processing web requests from Laitis]]")
* Record the answers in user variables and execute a query on the server or open the site in the last action. Does not require significant development on the server, the logic is open, the server is not DDOS'ed. This option looks better, so it will be explained below.



## Solution

Create a new collection of commands "Order pizza".

Voice commands | Actions
-------------- | --------
I want pizza | _Say:_ "Okay, Which one?"
Order pizza | _Wait Next Command:_ `{OrderDetails}`
&nbsp; | _Say:_ "Want something else?"
&nbsp; | _Wait Next Command:_ `{OrderAdditionalDetails}`
&nbsp; | _Say:_ "Where to deliver?"
&nbsp; | _Wait Next Command:_ `{OrderAddress}`
&nbsp; | _Say:_ "Your phone number?"
&nbsp; | _Wait Next Command:_ `{OrderPhone}`
&nbsp; | _Say:_ "To confirm the order, say "Confirm". To cancel order say "Cancel""
&nbsp; | _Set the value of the variable:_ `{IsOrderSet}` = "Yes"

If you want to open a website, add this command.

Voice commands | Actions
----------------- | --------
Confirm | _If the value of the variable:_ `{IsOrderSet}` equals "Yes"
Confirm the order | _Set the value of the variable:_ `{IsOrderSet}` = "No"
&nbsp; | _Open the website:_ https&#58;//mypizza.ru/orderpizza?order=`{OrderDetails}` &additionalorder=`{OrderAdditionalDetails}` &address=`{OderAddress}` &phone=`{OrderPhone}`
&nbsp; | _Say:_ "Order accepted"

&nbsp;

If you want to send a quiet request, then this one.

Voice commands | Actions
----------------- | --------
Confirm | _If the value of the variable:_ `{IsOrderSet}` equals "Yes"
Confirm the order | _Set the value of the variable:_ `{IsOrderSet}` = "No"
&nbsp; | _Submit web request:_ "POST" https&#58;//mypizza.ru/orderpizza?order=`{OrderDetails}` &additionalorder=`{OrderAdditionalDetails}` &address=`{OderAddress}` &phone=`{OrderPhone}`
&nbsp; | _Say:_ "Order accepted"

&nbsp;

Do not forget to give the user a chance to cancel the order.

Voice commands | Actions
----------------- | --------
Cancel | _If the value of the variable:_ `{IsOrderSet}` equals "Yes"
Forget it | _Set the value of the variable:_ `{IsOrderSet}` = "No"
Cancel Order | _Say:_ "Order canceled"

The logic of the commands can be more complex and more flexible.