# Install and Setup (Ubuntu)
## Installation
[Complete Guide](https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview) \
Install the application:
```
sudo apt update
sudo apt install nginx
```
After install nginx should automatically start. Curl your localhost to check, you should see output for a test page. \
<img width="537" height="362" alt="image" src="https://github.com/user-attachments/assets/1a182bf8-32ba-4268-860e-d99563885cd6" />

## Configuring
Normally, it's a good idea to set up virtual hosts - however we don't need to get that fancy today. Go to your `/var/www/html/` directory. Throw away the default index file and create your own named `index.html`. Add your content to it, mine looks like this: \
<img width="465" height="106" alt="image" src="https://github.com/user-attachments/assets/bbc80f14-5846-4353-994c-e3d1fa5c402d" /> \
Once you have finished editing, restart the server with: 
```
sudo service nginx restart
```
You should be all set. If you're having issues make sure the host firewall is allowing traffic or that it is disabled. Also keep in mind you will probably have to edit your vyos config to allow communication.