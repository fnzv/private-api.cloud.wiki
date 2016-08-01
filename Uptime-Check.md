## Uptime Check
This simple API allows anyone to check if their site is reachable from an external network and will send you an email if the host is not reachable by ICMP.

***

Example:

> http://private-api.cloud/up-check.php?host=example.com&email=youremail@address.here


***


You can insert this into a crontab checking constantly ( every hour\day\week ) and if the host is down will trigger and alert to your mailbox from alert@private-api.cloud .

Autenticated custom API will be available asap to allow saving Alert history, HTTP Checks,Saving checks and executing them directly on private-api.cloud server.

