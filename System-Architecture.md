# Diagram

![Architecture](https://raw.githubusercontent.com/mdlincoln/printprob-db/master/docs/printprob-architecture.png)

Our app is deployed over 2 VMs on Bridges - VM012 and VM013.  

VM012 runs our App, Database and Nginx. VM013 only runs the IIIF server.

Nginx is responsible for proxy'ing all incoming calls to the right place.