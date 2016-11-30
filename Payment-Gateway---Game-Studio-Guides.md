This article helps game studio easily to set up API credentials and deeply understand the response body from GToken Payment Gateway (GPP) callback after payment is processed completely.

##I. API credentials##

Regardless of how you connect your website or mobile application to GPP, at minimum you will be required to provide these values to process payments:

* API Key: client-specific public identifier 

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

3. Enter your payment callback endpoint in the input next to **Payment Callback Url (POST method)** and click **Update** button





