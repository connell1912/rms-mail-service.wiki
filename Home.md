![Revature Logo](https://revature.com/wp-content/uploads/2017/12/revature-logo-600x219.png)
1. [What is mail-service?](#What-is-Mail-Service)
2. [How it works](#How-it-works)


![Flow Chart for Mail Service](https://docs.google.com/drawings/d/1GQqjXz1hYzk7sGZ2vWMTmzk217eKh7_8XGetfOdGhdc/edit?usp=sharing)

# What is Mail Service

The Revature rms mail service is the heartbeat of Revature communication. This service gathers trainers, associates, and building managers all together. Due to the complexity of the organization, communication must be streamlined and modularized such that our servers dont crash. 





# How it works

The implementation of a mail service does not always require access to a server as well as a client browser. It can be accessed exclusively through the browser, in fact. For our application, we:
1. registered an AWS SES service
2. installed emailjs 
3. connected SES to emailjs
4. created email template
5. sends emails to user via SES 
6. user receives an email with a link to a form to modify password
7. updated password persists to DB


