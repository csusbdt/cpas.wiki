Create a Web application that publishes the markdown from a GitHub wiki when a user clicks on a REFRESH button that is part of the published website.

Whenever a user clicks the REFRESH button, the Web application server pulls the markdown from a GitHub wiki,
runs the wiki.py script, and then publishes changes to the public website that you created in [[Experiment with Web Publishing]].

Maybe [Web Services](https://wiki.python.org/moin/WebServices) contains the information needed to solve this problem.

Another possibility is to use [21.21. socketserver — A framework for network servers](https://docs.python.org/3/library/socketserver.html#module-socketserver).