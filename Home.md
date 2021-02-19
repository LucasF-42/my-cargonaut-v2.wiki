# MyCargonaut
![MyCargonaut](https://imgur.com/SXr5BiR.png)
## What is MyCargonaut
MyCargonaut is a community driven web app solution to private cargo delivery. Users will be given the opportunity to connect with each other to transport things to places they're already planning to drive to in the first place.

Out of the box, MyCargonaut offers the basis to host services, render web pages server-sided via Javalin and JTE.

## How to use MyCargonaut

MyCargonaut is still WIP; it is more a technical demo created by two college students than a real business product.
It still offers some features you might want to see before downloading/using it.

The user interface is entirely in German and we have alot of dummy date still present, like the name of the company 
owner, company adress etc.

### Landing page
![Landing page](https://imgur.com/djwzVcX.png)

### Create offer
![Create offer](https://imgur.com/Ul5DB9g.png)
As of now we only support offers, not requests.

### Search offer
![Search offer](https://imgur.com/KafbXgc.png)
You enter the query at the landing page, which will redirect you to this site. It'll show you every entry that matches your
query.

### Profile
![Profile](https://imgur.com/loupBRE.png)
Neither linking your PayPal nor uploading a new profile picture works right now.

### Deals
![Deals](https://imgur.com/KafbXgc.png)

### Carpool
![Carpool](https://imgur.com/nujFiCk.png)

We managed to add some sort persistency to the main version of MyCargonaut via Java serialisation (the heroku version does not contain this). Any accounts created and especially offers added, will remain after shutting down the host server. While database integration was on our minds and would have been a huge success, it was not meant to be. In the end we decided to go with serialisation, mainly in so we'd have an easier time setting up a state of our application for showcasing.