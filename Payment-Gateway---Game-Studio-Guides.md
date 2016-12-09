This article helps game studio easily to set up API credentials and deeply understand the response body from GToken Payment Gateway (GPG) callback after payment is processed completely.


##I. API credentials##

Regardless of how you connect your website or mobile application to GPG, at minimum you will be required to provide these values to process payments:

* API Key: client-specific public identifier

* API Secret: client-specific secure identifier that should not be shared - even with us!

* Scope: specify which group of APIs client can access including

       + payment: being accessible for creating payment, checking out order

       + ipay: being accessible for Ipay callback

       + verify: being accessible for getting payment status, getting payment callback log 

Notes: You can choose multiple scopes in one API credential.

You can locate these values by following these steps:

1. Log into admin dashboard

2. Navigate to **API Key** 

3. Choose one of **Studio Name** and click **Add key** button

4. You will be redirected to new page to choose Scopes and click **Create** button

5. The pop-up will be showed the API Key and API Secret, please save it secretly somewhere and click **OK**


Congratulations!!! You owned your first API credentials. 


##II. Payment Gateway Callback##

First of all, you need to setup your payment callback URL by following these steps

1. Log into admin dashboard

2. Navigate to **Studios** then find and edit your studio.

3. Enter your payment callback endpoint in the input next to **Payment Callback URL (POST method)** and click **Update** button


Once user did the payment successfully, GPG will send a request to your defined endpoint (above steps) by  **POST** method. The request body contains the following keys and values:


|   | Key        | Value           | Note    |
| --- | --- | --------- | --------- |
| payment_callback      |  |  | |
|      | payment_id | the identifier of payment | |
|      | total_amount | total amount user pays for items | |
|      | currency | currency that user pays for items | |
|      | status | payment status | * executed: success to execute payment |
|      | studio_callback_url| the studio callback url | |
|      | private_info | the customized information used by game studio to transfer information | |
|      | created_date | The payment created date in Unix timespan format | |
| transactions | | | |
|      | transaction_id | The identifier of transaction| |
|      | game_id | The identifier of game in GToken system| |
|      | amount | The playtoken user pays for this transaction| |
|      | item_name | The item's name | |
|      | created_date | The transaction's time span | |
|      | item_id | The identifier of item in GToken system | |
|      | exchange_option_identifier | The identifier of item in game studio system | |

Json Format

```javascript
{
  "payment_callback": {
    "payment_id": "",
    "total_amount": 0.0,
    "currency": "playtoken",
    "status": "executed",
    "studio_callback_url" : "",
    "private_info" : "",
    "created_date": 1480321150.8414428,
  },
  "transactions": [
    {
      "transaction_id": 0000,
      "game_id": "",
      "amount": 0.0,
      "item_name": "",
      "created_date": 1480321150.8414428,
      "item_id": 0000000,
      "exchange_option_identifier": ""
    }
  ]
}
```

In term of completed_error status, you can go to admin dashboard and navigate to Studios. After finding your studio then click ***View callback logs***.