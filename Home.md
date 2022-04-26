# Abstract
 Before load view load the users and products and delivery stored in array list.
# Define the problem (DRAF):
* ask product
** If this product exist show this features (Price and ask de quantity) 

* ask quantity 
** this app check the stock
* user select one delivery 
** show price and time of delivery.
* Calculate total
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

