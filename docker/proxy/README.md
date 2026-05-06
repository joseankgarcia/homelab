# Self-Hosted Docker Proxy Stack

## This Stack Contains:

* [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager) a reverse proxy with a web-based UI for managing Nginx hosts, SSL certificates (via Let's Encrypt), and routing to internal services.

* [PiHole](https://github.com/pi-hole/pi-hole) a self-hosted DNS, DHCP, and network-wide ad blocker with a web-based UI for filtering unwanted content. 

* [NetBird](https://github.com/netbirdio/netbird) a secure, self-hosted WireGuard-based mesh network that creates encrypted peer-to-peer connections between devices. All of this without requiring port forwarding or exposing your network to the public.

---

## 📦 Setup Instructions

#### 🔗 Networks

Create a network named proxy.
```bash 
docker network create proxy
```
> 'proxy' (external) network
* All of these services are on the "proxy" network as labeled in the docker compose file.  
* Shared external Docker network that allows NPM to connect to services in other stacks.
* "proxy" must already exist, or a Proxy_default will get made.

#### 📁 Volumes

* NPM Data ```./nginx/data``` : ```/data```
* NPM Let's Encrypt ```./nginx/letsencrypt``` : ```/etc/letsencrypt```
* Pihole ```./pihole/etc-pihole``` : ```/etc/pihole```
* Pihole ```./pihole/etc-dnsmasq.d``` : ```/etc/dnsmasq.d```
* NetBird ```./netbird/netbird-client``` : ```/etc/netbird```
* Ensure these folders exist and are writable.

Create a suitable directory for the docker proxy stack:
```bash
cd
sudo mkdir /opt/docker/proxy
cd /opt/docker/proxy
```

Create volume paths for docker proxy stack:
```bash
sudo mkdir nginx
sudo mkdir pihole
sudo mkdir netbird
```

Create the docker-compose.yml:
```bash
cd /opt/docker/proxy
sudo nano docker-compose.yml
```
> refer to docker-compose.yml

Retrieve the NetBird Setup Key:
```bash
https://docs.netbird.io/how-to/register-machines-using-setup-keys
```

#### 🔑 Environment
Create .env file to contain the environment variables
```bash
cd /opt/docker/proxy
sudo nano .env
# refer to .env_example
```

Start the Docker Stack:
```bash
docker compose up -d
```

---

## 🌍 Access the Web UI's

### [Nginx Proxy Manager UI](https://localhost:81)
* Default User: ```admin@example.com```
* Default Pass: ```changeme```

#### Adding Proxy Hosts to NPM:
<img src="https://github.com/Craqve/media-stack/blob/main/images/Proxy%20Host%20NPM.png" alt="App screenshot" width="600">

#### Select a New Proxy Host:
<img src="https://github.com/Craqve/media-stack/blob/main/images/Proxy%20Host%20Info.png" alt="App screenshot" width="600">

#### Basic Nginx Proxy Manager Example Records:
* Domain Name: ```npm.local```
* IP Address: ```192.168.1.10```
* Network Port: ```81```



### [PiHole UI](https://localhost:9081) 
* Pass: ```FTLCONF_webserver_api_password``` ```# refer to .env specified pass```

#### Direct to Local DNS Records on PiHole:
<img src="https://github.com/Craqve/media-stack/blob/main/images/PiHole%20Start.png" width="600">

#### Add Local DNS Records:
<img src="https://github.com/Craqve/media-stack/blob/main/images/PiHole%20DNS%20Record.png" width="600">

#### Basic PiHole Local DNS Example Records:
* Domain: ```npm.local```
* IP Address: ```192.168.1.10```





### [NetBird UI](app.netrbird.io/peers) 
#### Login Via Email (Same as Initial Login)


## 🔐 Security Notes 

#### Test changes before implementing in production ####

### General
- Avoid using ```:latest``` tags in production, instead use a pinned version. 
- Restrict exposed ports to only what is required:
- - Keep NPM Admin UI ```:81``` private on localhost
- - Never expose Pi-Hole DNS ```:53``` to the internet, local use only. 
- Use strong credentials and rottate secrests on a regular basis. 

### Least Privilege
- Only grant container capabilities that are strictly required (```NET_ADMIN```, ```SYS_TIME```, ```SYS_NICE```, etc.)\
- Prefer to enable read-only file mounts and resrict volumes permissions (600/700)
- Avoid running containers as root if the image supports a non-root user. 

### Secrets & Environment
- Do not commit ```.env``` files to version control.
- Store credentials using encrypted secrets rather than storing directly in plain env var text.

### Service Security
- Nginx Proxy Manager 
- - Restrict admin access to trusted networks
- - Enforce strong TLS settings (disable TLS 1.0/1.1, enable HSTS)
- Pi-Hole
- - Disable  open resolver behavior
- - Limit UI to trusted hosts
- NetBird
- - Host networking grants high privilges, ensure peer trust and key rotation. 

### Network & Firewall
- Block NPM admin port ```:81``` and Pi-Hole UI from WAN traffic
- Use host firewall rules to enforce zero-trust access
- Keep internal Docker networks private

### Maintenance 
- Patch regularly and implementn upstream image advisories. 
- Montitor logs and DNS traffic for suspicious activity.
- Review peer/devices lists for NetBird  regularly.
