At the start of the project, I decided to host my frontend and backend on Heroku. Heroku is a platform as a service that enables developers to build, run, and operate applications entirely in the cloud. 

I managed to host my database through MongoDB Atlas onto AWS provider using their free plan, which was quite a simple process. Then I hosted my backend API on heroku and managed to connect to the hosted database after some configuration of IP address whitelisting and tweaking number of workers allocated.

The backend API was served on green unicorn (gunicorn), a python web server gateway interface HTTP server.

## Concept: WSGI

Flask supports WSGI, WSGI is a communication protocol, between client web application and also server.

## Concept: Web server

A web server like NGINX communicates with the outside world.

When the browser generates html pages, nginx passes it to gunicorn and flask, then flask will generate another page and send it to gunicorn, and sends it back to nginx which sends it back to browser.

browser -> web server (nginx) --> application server (gunicorn) -(wsgi protocol)-> flask

some browser requests (like html forms) dont have simple responses, so the browser needs to invoke an external script to process the html form input to get a response. in reality, the browser tells the web server that it wants to process a html form, then the web server forks a process (which inherits parent's environment variables, and executes the process to process a html form). Its hard to have a standardized script because everyone names environment variables differently, so cannot just fetch based on env variable name.

Hence Common Gateway Interface (CGI) was born, it standardizes the environment variables names and their purpose.

