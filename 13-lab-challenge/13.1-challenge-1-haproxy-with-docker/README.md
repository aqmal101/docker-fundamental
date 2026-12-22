# Challenge 1 - Haproxy With Docker
> Note: Execute in node01

#### 1. Create a Directory 
create a `challenge1` directory, and go into that directory

![create and enter directory](../../images/13/13.1/create_dir.png)

#### 2. Create 2 Container 
Create 2 container with name `web1` using image `registry.adinusa.id/btacademy/nginx:latest` and `web2` using image `registry.adinusa.id/btacademy/httpd:latest` and use container port 80
- Create Network `challenge1-net` to connect `web1` and `web2` first
![create network](../../images/13/13.1/docker_network.png)

- Run container `web1` and `web2` and connect with `challenge1-net`
![docker run web1 and web2](../../images/13/13.1/run_web1_web2.png)

- Check that two container is running
![check container web1 and web2](../../images/13/13.1/check_container.png)

#### 3. Save the Haproxy configuration file 
Save the Haproxy configuration file inside the `challenge1` folder with the name `haproxy.cfg`
- Create configuration
```powershell
vim haproxy.cfg
```
- Fill with this configuration
```
global
    log stdout format raw local0

defaults
    log global
    mode http
    option httplog
    timeout connect 5s
    timeout client 30s
    timeout server 30s

frontend http_front
    bind *:80

    acl is_web1 hdr(host) -i web1.username.id
    acl is_web2 hdr(host) -i web2.username.id

    http-request deny deny_status 404 if !is_web1 !is_web2

    use_backend web1_backend if is_web1
    use_backend web2_backend if is_web2

backend web1_backend
    server web1 web1:80 check

backend web2_backend
    server web2 web2:80 check
```
![create and enter directory](../../images/13/13.1/haproxy.cfg.png)

- `hdr(host)` : Membaca domain dari HTTP Host header
- `is_web1` : Memeriksa apakah domain adalah web1
- `is_web2` : Memeriksa apakah domain adalah web2
- `use_backend`	: Memilih backend sesuai domain
- `web1:80`	: Mengakses container web1 melalui Docker DNS
- `web2:80`	: Mengakses container web2 melalui Docker DNS



#### 4. Create 1 Container Haproxy 
Create 1 container haproxy with name `username-haproxy` using image `registry.adinusa.id/btacademy/haproxy-alpine:2.4`
- Create volume `haproxy-config` to save configuration\
![create volume](../../images/13/13.1/create_volume.png)

- Copy configuration from dir `challenge1` to volume\
```powershell
docker run --rm \
  -v haproxy-config:/config \
  -v "$(pwd)/haproxy.cfg:/tmp/haproxy.cfg:ro" \
  alpine:3.20 \
  cp /tmp/haproxy.cfg /config/haproxy.cfg 
``` 
![Copy configuration from local to vol](../../images/13/13.1/cp_conf_volume_alpine.png)
  - `haproxy-config:/config`: apply Docker volume.
  - `haproxy.cfg:/tmp/haproxy`.cfg:ro: apply local configuration file  with read-only mode.
  - `cp`: copy local file to volume.
- Run container Haproxy (`aqmal101-haproxy`)\
  ```powershell
  docker run -d \
   --name aqmal101-haproxy \
   --network challenge1-net \
   -p 80:80 \
   -v haproxy-config:/usr/local/etc/haproxy:ro \
   registry.adinusa.id/btacademy/haproxy-alpine:2.4 
  ```
   ![docker run](../../images/13/13.1/docker_run_aqmal101-haproxy.png)

- Check container `aqmal101-haproxy` is running\
![check container](../../images/13/13.1/docker_ps.png)

#### 5. Configure the Haproxy 
Configure the Haproxy so that it can access all web server container via haproxy container with domain `web1.username.id` and `web2.username.id`
- Check node1 IP\
![check node1 IP](../../images/13/13.1/hostname_i.png)

- Configure DNS use IP host\
add `HOST_IP web1.aqmal101.id web2.aqmal101.id` to `/etc/hosts`\
![check node1 IP](../../images/13/13.1/dns_conf.png)

- Browsing test with `curl`\
expected output\
- HAProxy internal, web1 :	Welcome to nginx!
- HAProxy internal, web2 :	It works! \
\
![browsing test](../../images/13/13.1/curl_test.png)


---

### Clue
- Do not point the container IP to /etc/hosts
- Pointing all domains to IP Node01
- Create a docker volume to save configuration haproxy
- This is not a loadbalancer


## Challenge Summary
This challenge is to configure two web servers to run on the same host IP address, so the HAProxy as `reverse proxy` route incoming HTTP requst as same IP based on the requested subdomain, `web1` for `nginx` and `web2` for `httpd`.

This Illustration show how the HAProxy works :
![illustration](../../images/13/13.1/how_haproxy_works.png)
