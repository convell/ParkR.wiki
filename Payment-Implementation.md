***STILL A WORK IN PROGRESS, WILL REMOVE THIS COMMENT WHEN MERGED WITH SANDBOX***

### Pre-requisites
Put the following at the top of any "views.py" that will be handling payments.
IS MY VIEW FILE ACCESSIBLE BY OTHER FOLDERS ALREADY?

Ensure your local machine has the Stripe API library. The following uses "pip" to install it: `pip install --upgrade stripe`

### Developer use
From the perspective of the front-end, call the "createPayment" function when rendering the view you want to start a payment from, passing it the price ("1000" is $10). This creates a string to be output on the actual template. The cost passed to it is only for the user to confirm the price they're paying and is not the actual billed to them (to prevent the user from modifying the price).
Example usage in your "views.py":
```
def someView(request):
    out = createPayment("10000")

    # Some code #

    return render(request,"page.html",out)
```

You will need to place the "out" variable wherever you want the button for processing the payment. Including it should look like the following:
`{{ out }}`

That is all you should need to do to process a payment on your page. It uses AJAX to update the user on the fly of success or failure.


### Relevant help docs from Stripe
* Command to install Stripe - https://stripe.com/docs/libraries
* Test card numbers - https://stripe.com/docs/testing
* Front-end code - https://stripe.com/docs/checkout
* Back-end code - https://stripe.com/docs/api#create_charge