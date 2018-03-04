***STILL A WORK IN PROGRESS, WILL REMOVE THIS COMMENT WHEN MERGED WITH SANDBOX***

From the perspective of the front-end, include the following lines wherever the payment will be collected:
```
  <form action="/process/" method="POST">{% csrf_token %}
    <script
      src="https://checkout.stripe.com/checkout.js" class="stripe-button"
      data-key="pk_test_MKfo1zMYDA0i0ITx5kjkAcwK"
      data-amount={{ cost }}
      data-zip-code="true"
      data-name="Demo Site"
      data-description="Widget"
      data-image="https://stripe.com/img/documentation/checkout/marketplace.png"
      data-locale="auto">
    </script>
  </form>
```

You can assign a value to "data-amount" from anywhere (front or back end) as this is not where the actual value charged is pulled from, but this is what will show the price being charged to the customer. That chunk completely takes care of the front-end.

From the back-end, you will need to call the "processPayment" function from "payment/functions.py" to serve the next page and pass it the token of the pre-authorized charge and the server-side cost. It will return the status of the transaction. Example usage in your "views.py":
```
from payment.functions import *

# Your views #

def someView(request):
    cost = arr['cost']
    token = request.POST['stripeToken']

    # Your other view code #

    chargeFlag = processPayment(token,cost)
    if chargeFlag:
        render(request, thePage, chargeFlag)
```

Relevant help docs from Stripe:
* Command to install Stripe - https://stripe.com/docs/libraries
* Test card numbers - https://stripe.com/docs/testing
* Front-end code - https://stripe.com/docs/checkout
* Back-end code - https://stripe.com/docs/api#create_charge