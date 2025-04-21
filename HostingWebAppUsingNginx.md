# Hosting an Angular application using Nginx

> Check out our [article on Medium](https://medium.com/@team29gangstas/serving-your-angular-app-from-a-raspberry-pi-a-practical-guide-74aa10f1c287) for more information about this!

## Initial setup ⚙️ 

### Installing Nginx

Nginx can be installed on a Raspberry Pi 3B+ operating on Raspberry Pi OS Bookworm by running:

`sudo apt install nginx`

After installing, an nginx directory should appear under `/etc/nginx`.

### Hosting Angular App

Given an Angular app exists, this app first needs to be built, with the build files then hosted by Nginx.

1. Navigate to the Angular App build directory (in this case `~/frontend/dist/`)
2. Move the `guitar-trainer-angular-app` directory (contains the build files) to `/var/www/`. Therefore use `sudo cp -r * /var/www/`
3. Edit `/etc/nginx/nginx.conf`, to comment out the line `include /etc/nginx/sites-enabled/*;`
4. Create a new file `/etc/nginx/conf.d/guitar-trainer-angular-app.conf` and add the following code:
    ```nginx
    server {
        listen 80;
        server_name _;  # Or localhost

        location / {  # Serve Angular from the root path
            root /var/www/guitar-trainer-angular-app/browser;
            index index.html;
            try_files $uri $uri/ /index.html;
        }
    }
    ```
5. Restart Nginx if needed using `sudo systemctl restart nginx`

***

## Running Nginx server 🏃‍♂️ 

- Start: `sudo systemctl start nginx`
- Stop: `sudo systemctl stop nginx`
- Restart: `sudo systemctl restart nginx`
- Check Status: `sudo systemctl status nginx`

***

## Accessing hosted Angular Web App 💻 

- Open your browser and enter: `http://your-raspberry-ip/`
   - This could e.g. be `http://192.168.52.229/`
   - If the IP is unknown, type `hostname -I` in your Raspberry Pi console
