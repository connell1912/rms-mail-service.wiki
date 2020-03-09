[Revature Logo](https://revature.com/wp-content/uploads/2017/12/revature-logo-600x219.png)
1. [What is mail-service?](#What-is-Mail-Service)
2. [How it works](#How-it-works)


![Data Flow of Mail Service](https://docs.google.com/drawings/d/1GQqjXz1hYzk7sGZ2vWMTmzk217eKh7_8XGetfOdGhdc/edit)!


[Data Flow of Mail Service](![Data Flow of Mail Service](https://docs.google.com/drawings/d/1GQqjXz1hYzk7sGZ2vWMTmzk217eKh7_8XGetfOdGhdc/edit)!  https://docs.google.com/drawings/d/1GQqjXz1hYzk7sGZ2vWMTmzk217eKh7_8XGetfOdGhdc/edit)


# What is Mail Service

The Revature rms mail service is the heartbeat of Revature communication. This service gathers trainers, associates, and building managers all together. Due to the complexity of the organization, communication must be streamlined and modularized such that our servers dont crash. 



# How it works

The implementation of a mail service does not always require access to a server as well as a client browser. It can be accessed exclusively through the browser, in fact. For our application, we:
1. registered an AWS SES service
2. installed emailjs 
3. connected SES to emailjs
4. created email template
5. sent emails using typescript in react 


