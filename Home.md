# Meeting rules
* Time - 20 minutes
* Resume the progress and status of previous tasks
* Define new tasks
* For each task assign a responsible person
* Set a due date for each task
* Determine object of the next meeting
* Make resumen of the meeting:
  1. Date and time of the meeting
  2. Persons present at the meeting
  3. list of tasks:
     task - responsible person - due date - status


# Abstract
 Before load view load the users and products and delivery stored in array list.
# Define the problem (DRAF):

Menu with products list and option exit this program
When user choice one product the list product the app show price and one fielt input quatity
when user type this quantity the program show total amunt.

# NOTE
The user and products are defined by dummy data.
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

# Define DOMINE 
For the general utilities and services stored in **com.company.serviceas and com.company.utils**
For each domine of problem define separate domines for example User have your domine with below estructure

### Package com.company.basket
 
* com.company.basket.controller
* com.company.basket.frontcontroller
* com.company.basket.model
* com.company.basket.services
* com.company.basket.util
* com.company.basket.test

### Package com.company.user
 
* com.company.user.controller
* com.company.user.frontcontroller
* com.company.user.model
* com.company.user.services
* com.company.user.util
* com.company.user.test

### Package com.company.shop
 
* com.company.shop.controller
* com.company.shop.frontcontroller
* com.company.shop.model
* com.company.shop.services
* com.company.shop.util
* com.company.shop.test

### Package com.company.product
 
* com.company.product.controller
* com.company.product.frontcontroller
* com.company.product.model
* com.company.product.services
* com.company.product.util
* com.company.product.test



