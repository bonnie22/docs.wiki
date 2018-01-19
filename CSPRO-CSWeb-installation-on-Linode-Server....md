This is guide for CSPRO users

This guide is based on ubuntu 16.04.

# Prerequisites
Before you begin with this guide, you should have a separate, non-root user account with sudo privileges set up on your server.
# Step 1: Install Apache and Allow in Firewall
`sudo apt-get update`

`sudo apt-get install apache2`

## Set Global ServerName to Suppress Syntax Warnings
`sudo apache2ctl configtest`

Output

AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message

Syntax OK

Open up the main configuration file with your text edit:

`sudo vi /etc/apache2/apache2.conf`

Inside, at the bottom of the file, add a `ServerName` directive, pointing to your primary domain name. If you do not have a domain name associated with your server, you can use your server's public IP address:

`.......`

`ServerName server_domain_or_ip`
