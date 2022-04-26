# Abstract
 Before load view load the users and products and delivery stored in array list.
# Define the problem (DRAF):

Menu with products list and option exit this program
When user choice one product the list product the app show price and one fielt input quatity
when user type this quantity the program show total amunt.

# NOTE
The user and product are defined by dummy data.
# Define core of problem MODEL
MODEL Basket
* basketId
* userId
* Object producto
* Object VAT 
* Object delivery


MODEL Delivery

* company (SEUR, TXT ....)
* price
* typeDelivery (Express 24h, Normal 2 days ...)

MODEL producto

* Integer quantity
* Double price
* Double discount
* Integer Stock.

MODEL Vat

* vatId 
* typeVat (21, 10, 4, 6)

MODEL Paiment

* TypePay (Tranferencia, Tarjeta)

MODEL User
* id
* name
* surname
* cardId

