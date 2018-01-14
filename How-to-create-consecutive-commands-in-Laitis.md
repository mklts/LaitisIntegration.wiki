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

Add the first command, which changes the variable `{OrderStep}`, thereby activating the next question.

Voice commands | Actions
-------------- | --------
I want pizza | _Say:_ "Okay, Which one?"
Order pizza | _Set the value of the variable:_ `{OrderStep}` = "1"

&nbsp;

The second command will only work when `{OrderStep}` = "1" and will take whatever the user says.

Voice commands | Actions
----------------- | --------
`{words}` | _If the value of the variable:_ `{OrderStep}` is "1"
&nbsp; | _Set the value of the variable:_ `{OrderDetails}` = `{words}`
&nbsp; | _Set the value of the variable:_ `{OrderStep}` = "2"
&nbsp; | _Say:_ "Want something else?"

&nbsp;

The third, fourth and fifth teams are similar to the second.

Voice commands | Actions
----------------- | --------
`{words}` | _If the value of the variable:_ `{OrderStep}` equals "2"
&nbsp; | _Set the value of the variable:_ `{OrderAdditionalDetails}` = `{words}`
&nbsp; | _Set the value of the variable:_ `{OrderStep}` = "3"
&nbsp; | _Say:_ "Where to deliver?"



Voice commands | Actions
----------------- | --------
`{words}` | _If the value of the variable:_ `{OrderStep}` equals "3"
&nbsp; | _Set the value of the variable:_ `{OrderAddress}` = `{words}`
&nbsp; | _Set the value of the variable:_ `{OrderStep}` = "4"
&nbsp; | _Say:_ "Your phone number?"



Voice commands | Actions
----------------- | --------
`{words}` | _If the value of the variable:_ `{OrderStep}` equals "4"
&nbsp; | _Set the value of the variable:_ `{OrderPhone}` = `{words}`
&nbsp; | _Set the value of the variable:_ `{OrderStep}` = "5"
&nbsp; | _Say:_ "To confirm the order, say "Confirm""

&nbsp;

If you want to open a website, add this command.

Voice commands | Actions
----------------- | --------
Confirm | _If the value of the variable:_ `{OrderStep}` equals "5"
Confirm the order | _Set the value of the variable:_ `{OrderStep}` = "0"
&nbsp; | _Open the website:_ https&#58;//mypizza.ru/orderpizza?order=`{OrderDetails}` &additionalorder=`{OrderAdditionalDetails}` &address=`{OderAddress}` &phone=`{OrderPhone}`
&nbsp; | _Say:_ "Order accepted"

&nbsp;

If you want to send a quiet request, then this one.

Voice commands | Actions
----------------- | --------
Confirm | _If the value of the variable:_ `{OrderStep}` equals "5"
Confirm the order | _Set the value of the variable:_ `{Order stage}` = "0"
&nbsp; | _Submit web request:_ "POST" https&#58;//mypizza.ru/orderpizza?order=`{OrderDetails}` &additionalorder=`{OrderAdditionalDetails}` &address=`{OderAddress}` &phone=`{OrderPhone}`
&nbsp; | _Say:_ "Order accepted"

&nbsp;

Do not forget to give the user a chance to cancel the order.

Voice commands | Actions
----------------- | --------
Cancel | _If the value of the variable:_ `{OrderStep}` is not equal to "0"
Forget it | _Set the value of the variable:_ `{OrderStep}` = "0"
Cancel Order | _Say:_ "Order canceled"

The logic of the commands can be more complex and more flexible.