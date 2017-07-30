~~ Work in Progress ~~

1. Spin up a server at DigitalOcean

1. [Set up your firewall](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-16-04)

1. [Set up non-root user](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04)

1. [Set up PostgreSQL database](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-14-04)

1. Modify /etc/postgres.../pga_hba.conf file to allow MD5 authentication

1. Set up a database and database user

1. Install libpq-dev (needed for gem 'pg')

        $ sudo apt-get install libpq-dev

1. Install NodeJS as JS runtime

        $ sudo apt-get install nodejs

1. [Set up Nginx, rvm, and Rails](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma) up to step 6

1. Deploy environment variables

        $ cap production figaro_yml:setup

1. Install cerbot and get SSL certificates (may need temporary Nginx configuration for acme-challenge)

        $ sudo add-apt-repository ppa:certbot/certbot
        $ sudo apt-get update
        $ sudo apt-get install certbot
        $ sudo certbot certonly -a webroot --webroot-path /var/apps/upshift/shared/public -d <domain-name>

1. Update Diffie-Hellman Parameters

        $ sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048

1. [Set up certbot auto renewal](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04#step-5-%E2%80%94-setting-up-auto-renewal)

1. Now continue [Set up Nginx, rvm, and Rails up](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma) with step 7

1. Confirm that your site is live!

1. [Confirm that your SSL Rating is A+](https://www.ssllabs.com/ssltest)