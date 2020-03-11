![Revature Logo](https://revature.com/wp-content/uploads/2017/12/revature-logo-600x219.png)
1. [What is mail-service?](#What-is-Mail-Service)
2. [How it works](#How-it-works)


# What is Mail Service

The Revature rms mail service is the heart of Revature communication. This service gathers trainers, associates, and building managers all together. Due to the complexity of the organization, communication must be streamlined and modularized such that our servers dont crash. 





![](https://images-ext-1.discordapp.net/external/OcqvQKse6DziLEQkECtTzzkRb9CykBle-T7Pdy_S-RI/https/lh3.googleusercontent.com/SSvvMAsPypZZqwHXASft8bQrlVsL-NKQPFX0oFQ76EwhnDrhmODpotXptTgr_tM5uWN9mo_dWA%3Dw1200-h630-p?width=240&height=126)





# How it works

The implementation of a mail service does not always require access to a server as well as a client browser. It can be accessed exclusively through the browser, in fact. For our application, we:
1. registered an AWS SES service
2. installed emailjs 
3. connected SES to emailjs
4. created email template
5. sends emails to user via SES 
6. user receives an email with a link to a form to modify password
7. updated password persists to DB

## See Others: 
* [RMS - Meta](https://github.com/connell1912/rms-meta/wiki)
* [RMS - UI](https://github.com/connell1912/rms-ui/wiki)
* [RMS - Discovery - Service](https://github.com/connell1912/rms-discovery-service/wiki)
* [RMS - Gateway - Service](https://github.com/connell1912/rms-gateway-service/wiki)
* [RMS - Config - Service](https://github.com/connell1912/rms-config-service/wiki)
* [RMS - Employee - Service](https://github.com/connell1912/rms-employee-service/wiki)
* [RMS - Batch - Service](https://github.com/connell1912/rms-batch-service/wiki)
* [RMS - Work - Order - Service](https://github.com/connell1912/rms-work-order-service/wiki)
* [RMS - Campus - Service](https://github.com/connell1912/rms-campus-service/wiki)

