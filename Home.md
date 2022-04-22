# Define the problem:
ask product The client ask for one producto. If this product exist show this features (Price and ask de quantity) 
 when ask quantity this app check the stock
 when the user select one delivery show price and time of delivery. MENU WHITCH THREE COMPANI AND SHOW DATA DELIVERI AN PRICE WEHEN THE USER SELECT ONE AAD TO TOTAL
 total
# Define core of problem MODEL
MODEL Basket
* basketId
* userId
* Object producto
* Object VAT 
* Object delivery

# NOTE
The user and product are defined by dummy data.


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

