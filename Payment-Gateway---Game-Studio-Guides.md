This article helps game studio easily to set up API credentials and deeply understand the response body from GToken Payment Gateway (GPG) callback after payment is processed completely.
这个文件是为了让游戏厂商了解GToken付费系统(GPG)，以及如何设立API证件和付费回传。


##I. API credentials API证件##

Regardless of how you connect your website or mobile application to GPG, at minimum you will be required to provide these values to process payments:
当你连接GToken付费系统时，你需要以下的数据：

* API Key: client-specific public identifier API 密钥:

* API Secret: client-specific secure identifier that should not be shared - even with us!

* Scope: specify which group of APIs client can access including

       + payment: being accessible for creating payment, checking out order

       + ipay: being accessible for Ipay callback

       + verify: being accessible for getting payment status, getting payment callback log 

Notes: You can choose multiple scopes in one API credential.

You can locate theses values by following these steps:

1. Log into admin dashboard

2. Navigate to **API Key** 

3. Choose one of **Studio Name** and click **Add key** button

4. You will be redirected to new page to choose Scopes and click **Create** button

5. The pop-up will be showed the API Key and API Secret, please save it secretly somewhere and click **OK**


Congratulation!!! You owned your first API credentials. 


##II. Payment Gateway Callback##

First of all, you need to setup you payment callback URL by following these steps

1. Log into admin dashboard

2. Navigate to **Studios** then find and edit your studio.

3. Enter your payment callback endpoint in the input next to **Payment Callback URL (POST method)** and click **Update** button


Once user did the payment successfully, GPG will send a request to your defined endpoint (above steps) by  **POST** method. The request body contains the following keys and values:


|   | Key        | Value           | Note    |
| --------------- | ------------- | ----- | ---- |
| payment_response      | short_description | Description about ordered items | |
|      | playtoken | total playtoken user pays for items | |
|      | payment_id | The identifier of payment | |
|      | created_date | The payment's created date| |
|      | status | Payment status | <ul><li>completed_error (Payment has completed successfully but callback to game studio server failed)</li><li>completed_ok (Payment has completed successfully and callback to game studio server successful)</li></ul> |
|      | status_message| The status's message| |
| game_item_responses| transaction_id | The identifier of transaction| |
|      | game_id | The identifier of game in GToken system| |
|      | amount | The playtoken user pays for this transaction| |
|      | item_name | Then item's name | |
|      | created_date | The transaction's time span | |
|      | item_id | The identifier of item in GToken system | |
|      | exchange_option_identifier | The identifier of item in game studio system | |
|   success   | | Is payment succeed or not | |
|   error_code   | | The error code | |
|   message   | | The error message | |

Json Format

```javascript
{
  "payment_response": {
    "short_description": "",
    "playtoken": 0.0,
    "payment_id": "",
    "created_date": "2016-11-28 08:19:10Z",
    "status": "",
    "status_message": ""
  },
  "gameitem_responses": [
    {
      "transaction_id": 0000,
      "game_id": "",
      "amount": 0.0,
      "item_name": "",
      "created_date": 1480321150.8414428,
      "item_id": 0000000,
      "exchange_option_identifier": ""
    }
  ],
  "success": true,
  "error_code": "",
  "message": ""
}
```

In term of completed_error status, you can go to admin dashboard and navigate to Studios. After finding your studio then click ***View callback logs***.