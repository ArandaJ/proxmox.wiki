# Post-Install Optimization Script by [extremeshok](https://github.com/extremeshok/xshok-proxmox)
 - Download sample config file
````bash
wget https://raw.githubusercontent.com/extremeshok/xshok-proxmox/master/xs.env.sample -c -O xs-install-post.env
````
 - Edit config file variables (optional)
````bash
nano xs-install-post.env
````
 - Download Script
````bash
wget https://raw.githubusercontent.com/extremeshok/xshok-proxmox/master/install-post.sh -c -O install-post.sh
````
 - Run Script
````bash
bash install-post.sh
````