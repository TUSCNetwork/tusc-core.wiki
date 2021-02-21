Wallet software and other API connections on the TUSC network need to connect to API nodes. Anyone can run an API node as a service to the network. Here are instructions for getting your own API node up and running. These are written for using an EC2 instance on AWS but the steps are similar for any VPS running Ubuntu 18.04.

**Requirements**

* You must own a domain so that you can get an SSL certificate on the machine unless you don't want to run an HTTPS connection.

**Getting Started**

- Create a new Ubuntu 18.04 machine EC2 instance
- Give your new machine a static IP address (in AWS, it's an elastic IP).
    * https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-allocating
         - Choose amazon’s pool of ip addresses
    * Allocate ip address to instance: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-associating
* In your DNS manager, setup two A records that points to your domain to your new machine's static IP address, one with "www" in front of it like these:
    * api.tusc.network
    * www.api.tusc.network

**Setup Witness node:**

* **Copying files manually**
    * Download the latest binaries from the TUSC core repo:
        * https://github.com/TUSCNetwork/tusc-core/releases
    * Copy the tusc-genesis.json, witness_node files and the witness_node_data_dir folder and contents to your new machine running Nginx (we will do this in the next step) to the ~/tusc/ directory

* **Using wget**

    * Alternatively download it directly to your ubuntu instance and unzip by executing the following commands on the new instance starting in the root directory:
        * `wget https://github.com/TUSCNetwork/tusc-core/releases/download/1.0.0/TUSC.1.0.0.zip`
        * `sudo apt install unzip`
        * `unzip TUSC.1.0.0.zip`
        * `cd ‘TUSC 1.0.0’`

* **For both options**

    * Now that the files are copied, on the new machine, run the following commands in the directory where witness_node is located:
        * `screen -S node`
        * `sudo chmod 777 -R ~/'TUSC 1.0.0'/`
        * `./witness_node`
    * At this point, the node should be running. You should see "Chain ID is 5a64159ecf7214e8d072712ed9341cda01d9a8d9f8d6ac554decb41542497168" which is the mainnet chain Id. It will take a while for the node to fully sync with Mainnet, just watch the log, you can see what block it's currently on in the "Got block: #..." lines. You can see the current block that it has to sync to here:
        * https://tusc.network/wallet/explorer/blocks
    * Ctrl + A + D to go back to the normal screen and leave the witness running

**Setup Nginx and SSL cert**

* Run these commands on the new machine, they will install the SSL tool as well as Nginx:
    * `sudo apt-get install certbot`
    * `sudo apt-get update`
    * `sudo apt-get install python3-certbot-nginx`
* Run this command, replacing the "api.tusc.network" with your domain:
    * `sudo certbot --nginx -d api.tusc.network -d www.api.tusc.network`
* Follow the prompts (this will fail unless your dns changes have propagated and any firewall rules will allow a connection, see details in any errors you receive. http (port 80) and https (port 443) need to be open to the world)
* Run this command, replacing the "api.tusc.network" with your domain:
    * `sudo chown www-data /etc/letsencrypt/live/api.tusc.network`
* Assuming it was successful, you can ensure renewal will work with this:
    * `sudo certbot renew --dry-run` 
* Copy the below configuration information into your nginx config file at /etc/nginx/sites-available/default. Ensure you replace all the "api.tusc.network" with your domain. Leave everything that is there and add this to the end of the file. 

     <pre>server {
	    listen       443 default_server;
	    listen       [::]:443 default_server;
	    server_name  api.tusc.network;
	    root         /var/www/html;
	    index        index.html;
	    
    # Load configuration files for the default server block.
	    include /etc/nginx/default.d/*.conf;

	access_log                      /var/log/nginx/access.log;
	error_log                       /var/log/nginx/error.log;
	ssl                             on;
	ssl_certificate                 /etc/letsencrypt/live/api.tusc.network/fullchain.pem;
	ssl_certificate_key             /etc/letsencrypt/live/api.tusc.network/privkey.pem;
	ssl_session_cache               shared:SSL:5m;
	ssl_session_timeout             10m;
	ssl_protocols                   TLSv1 TLSv1.1 TLSv1.2;
	ssl_prefer_server_ciphers       on;
	ssl_ciphers                     'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256$DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
	ssl_buffer_size                 8k;

	location / {
		proxy_pass http://127.0.0.1:8095/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_set_header Host $host;
	}
    }

    server {
	listen                          80;
	listen                          [::]:80;
	server_name                     api.tusc.network;
	return                          301 https://$server_name/;
    }</pre>

**Test:**

You should be able to test it with the following curl command, again, replacing the "api.tusc.network" with your domain:

`curl --data '{"jsonrpc": "2.0", "method": "get_accounts", "params": [["1.2.0"]], "id": 1}' http://tuscapi.gambitweb.com:8095`



Provide TUSC developers the domain of your new API node so we can test and add it to the list of API nodes available. Telegram: t.me/TUSCNetwork. Discord: https://discord.gg/qWEhARtb
