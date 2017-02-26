The following is for the [`apache`](https://github.com/charliebritton/website-placeholder/wiki/Installation-on-Linux/_edit#apache) and [`nginx`](https://github.com/charliebritton/website-placeholder/wiki/Installation-on-Linux/_edit#nginx) webservers.

## Apache

Tutorial coming soon.

## Nginx

To install the website-placeholder on your system, use the following command:
`git clone https://github.com/charliebritton/website-placeholder.git /var/www/website-name/public_html`, remembering to change `website-name` to the actual folder the website's code is stored in.

Then, in terminal, type `sudo nano /etc/nginx/conf.d/virtual.conf/` and enter your password, then go down to the bottom of the configuration and paste the following code, making sure to change `website-name.com` to the url of your website **NOT** including the `http://` or any `/` after.
```
server {
    listen 80;
    server_name website-name.com;

    location / {
        root var/www/website-name/public_html/;
        index index.html index.htm;
    }
}
```

Finally, make sure to modify your DNS settings to point to the IP of your server (looks like `012.345.678.910`). You should also modify the firewall to allow connections at port `80`.