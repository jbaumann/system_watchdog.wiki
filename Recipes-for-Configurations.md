# Recipes for Configurations

This page contains recipes for the different configuration types that you can use as a template to write your own configurations. These recipes have been tested, but always check and verify that they work in your environment as well.

## Logging the Internet Connectivity
```
[internet connectivity]
type = command
command = /bin/ping -c 1 -t 10 8.8.8.8
repair = sh -c '/bin/date >> /home/pi/connectivity.txt'
fallback action = sh -c '/bin/date >> /home/pi/connectivity.txt'
sleep time = 20
timeout = 30
```
To check the internet connectivity we use a ping to the Google DNS server 8.8.8.8 with a timeout of 10 seconds. As command for both repair and fallback action we call a shell that appends the current date to the file `/home/pi/connectivity.txt`. We choose a sleep time of 20 seconds. This, together with the 10 second timeout, adds up to 30 seconds. Two times this interval is the interval for calling first the repair action, and then the fallback action.

This means that as long as the ping is not successful, every minute will be logged with an entry in the file connectivity.txt.

