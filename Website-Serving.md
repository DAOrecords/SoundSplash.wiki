# Website Serving

We are using nginx to serve the front end.

## Nginx Config Files
The nginx config files are stored at this path:
`/etc/nginx/conf.d/`
After creating a new config file by copying one of the existing file and changing the subdomain everywhere in the file, reload nginx.
`nginx -s reload`

## The Website Files
The website files are in the traditional `/var/www/html/` folder, we have a folder for each sub-domain, usually, a new drop is a new sub-domain.

## HTTPS

We are using Let's Encrypt for SSL. We need to run `certbot certonly --nginx` to add https for a newly created sub-domain. `certbot` will only see the site if the config file exist, but if the config file contains the (non-existent) SSL certificate, there will be an error. So, you need to comment out the SSL/HTTPS parts from the config file, run `certbot`, and then add the SSL part.