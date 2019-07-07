*Note: take these instructions with a grain of salt. This is just how I'm running it in production.*

If you're curious on how to run the Bug Bounty in a Box (BBB) in production, here's how I'm doing it!

1. **Get a server**: I'm using a $5/mo Digital Ocean droplet running Ubuntu. You can probably use something more powerful but, to be honest, you shouldn't need a super expensive server.
1. **Configure that server**: You'll want to configure your server to your preferences; I _highly_ recommend configuring a firewall of some sort as well as installing `fail2ban`. I like this guide: https://plusbryan.com/my-first-5-minutes-on-a-server-or-essential-security-for-linux-servers
1. **Get a domain name**: Now that you've got a server, you need a domain! _Technically_ you could just use the IP address of the server but having your own domain is pretty cool. I don't really want to go into detail about _how_ to configure your IP address but your hosting provider should have a good guide on how to point your domain towards your server. If not, just add an `A` record for your domain where the value is the IP address for your server.
1. **Install nginx**: This varies by your operating system but it's _probably_ `sudo apt install nginx`.
1. **Install docker**: Again, this varies by your operating system but here's a guide for Ubuntu: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04
1. **Clone the BBB repo & update your configuration**: This is covered in [the README](https://github.com/andrewjkerr/bug-bounty-in-a-box#running-quickstart)!
1. **Switch to the `docker` user**: Since `docker` normally runs as `root` and that's pretty dangerous, you should use a `docker` user to run the docker container instead! You'll want to make sure that that user has access to read the app files & config file and read/write access to the logs directory.
1. **Build & run the BBB docker container**: This is also covered in [the README](https://github.com/andrewjkerr/bug-bounty-in-a-box#whale-docker-quickstart)! Make sure that you're passing in a valid config file and a valid log directory!
1. **Configure nginx as a reverse proxy to `localhost:4567`**: Edit `/etc/nginx/sites-enabled/default` (you'll need `sudo`!) to have a config to match https://gist.github.com/andrewjkerr/3c5dca6545d8e6f1a437a0d1ca74cdcb.
1. **Generate a TLS certificate with certbot**: This _definitely_ varies by your operating system but, if you're on Ubuntu like me, follow this guide: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04
    1. To whomever got certbot to work with a reverse proxy nginx config, thank you! 🙇
1. **Check out your new BBB instance**: This is where the fun comes in: test out your instance! Hit up `https://bbb.example.com/callback?target=www.example.com&payload=testing` and see if you've got logs & a Slack message!

Hopefully this lil' guide helps! If there's something that could be improved or if you have a question, please open up a new issue [here](https://github.com/andrewjkerr/bug-bounty-in-a-box/issues/new) and I'll be in touch! 😄 