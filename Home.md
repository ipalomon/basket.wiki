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
* Quantity
* Total

MODEL producto
* productId
* name
* description
* Double price

MODEL User
* userId
* name
* surname

# Define DOMINE 
For the general utilities and services stored in **com.company.serviceas and com.company.utils**
For each domine of problem define separate domines for example User have your domine with below estructure

### Package com.company.basket
 
* app.basket.controller
* app.basket.frontcontroller
* app.basket.model
* app.basket.services
* app.basket.util
* app.basket.test

### Package com.company.user
 
* app.user.controller
* app.user.frontcontroller
* app.user.model
* app.user.services
* app.user.util
* app.user.test

### Package com.company.shop
 
* app.shop.controller
* app.shop.frontcontroller
* app.shop.model
* app.shop.services
* app.shop.util
* app.shop.test

### Package com.company.product
 
* app.product.controller
* app.product.frontcontroller
* app.product.model
* app.product.services
* app.product.util
* app.product.test



