# Hosting NGINX on AWS EC2 with a Custom Domain

A web server running on AWS EC2, reachable over the internet at my own domain, `hamzadevops.co.uk`.

![My page loading on hamzadevops.co.uk](images/nginx-domain.png)

## Setup

- An Ubuntu server on AWS EC2 (`t3.micro`, London region)
- NGINX serving a custom HTML page over HTTP
- A security group controlling who can reach the server, and on which ports
- A domain registered with Cloudflare, with a DNS A record pointing to the server

## Architecture

![Architecture diagram: a user, Cloudflare DNS, and an EC2 instance inside a security group, public subnet and VPC](images/architecture.png)

1. The browser asks Cloudflare DNS for `hamzadevops.co.uk`
2. Cloudflare returns the server's public IPv4 address
3. The browser sends an HTTP request on port 80. It enters the VPC through the internet gateway, and the security group allows it through to NGINX

## Design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Ubuntu | Popular for servers, reliable and well supported on AWS | I manage updates and patching myself |
| Cloudflare set to DNS only | The domain points directly to the EC2 public IP, with no proxy in between | The server's IP address is public |
| HTTP only | Gets the server and domain working first | Traffic is not encrypted until HTTPS is added |

## Steps

### 1. Register a domain

I registered `hamzadevops.co.uk` through Cloudflare.

![Domain registered in Cloudflare](images/domain-registered.png)

### 2. Launch an EC2 instance

| Setting | Value |
|---|---|
| Image | Ubuntu 26.04 LTS |
| Instance type | t3.micro |
| Region | eu-west-2 (London) |
| Public IPv4 | Enabled |

![EC2 instance running](images/ec2-running.png)

### 3. Configure the security group

| Port | Used for | Allowed from | Why |
|---|---|---|---|
| 22 | SSH | My IP only | Only I should be able to log in to the server |
| 80 | HTTP | Anywhere | Anyone should be able to visit the website |

![Security group inbound rules](images/security-group.png)

### 4. Connect over SSH

```bash
chmod 400 ~/.ssh/nginx-key.pem
ssh -i ~/.ssh/nginx-key.pem ubuntu@<EC2_PUBLIC_IP>
```

`chmod 400` makes the key readable only by me. SSH refuses to use a private key that other users can read.

![Connected to the server over SSH](images/ssh-connected.png)

### 5. Install and start NGINX

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
systemctl status nginx --no-pager
```

`enable --now` starts NGINX straight away and also starts it whenever the server reboots.

![NGINX active and running](images/nginx-running.png)

Before touching DNS, I checked that the default page loaded using the server's IP address:

![NGINX page loading on the server's IP](images/nginx-ip.png)

### 6. Create the DNS record

| Type | Name | Value | Proxy |
|---|---|---|---|
| A | `@` | EC2 public IPv4 | DNS only |

An A record maps a domain name to an IPv4 address. `@` means the root domain. I turned Cloudflare's proxy off so the domain resolves directly to the EC2 server.

![DNS A record in Cloudflare](images/dns-record.png)

### 7. Replace the default page

I copied my own page, [`index.html`](index.html), to the server and put it in NGINX's web root:

```bash
scp -i ~/.ssh/nginx-key.pem index.html ubuntu@<EC2_PUBLIC_IP>:/tmp/
ssh -i ~/.ssh/nginx-key.pem ubuntu@<EC2_PUBLIC_IP> "sudo install -m 644 /tmp/index.html /var/www/html/index.html"
```

NGINX looks for `index.html` first, so it serves this instead of its default page. No restart is needed.

### 8. Test it

```bash
dig +short hamzadevops.co.uk
curl -I http://hamzadevops.co.uk
```

- `dig` confirms the domain resolves to the server's IP address
- `curl -I` confirms NGINX answers with `200 OK`

![DNS and HTTP tests](images/dns-test.png)

## Challenges and solutions

### The SSH rule used the wrong type of IP address

**Problem:** I chose "My IP" for the SSH rule, and AWS filled in my home IPv6 address. The server only had a public IPv4 address, so I would be connecting over IPv4. The rule would not have matched, and SSH would have timed out.

**Fix:** I looked up my public IPv4 address and entered it as a custom source, with `/32` so it matches that one address only.

```bash
curl -4 https://checkip.amazonaws.com
```

### The wrong web port was selected

**Problem:** I had allowed HTTPS (port 443) instead of HTTP (port 80). NGINX was only going to serve HTTP, so the page would not have loaded.

**Fix:** I allowed port 80 and removed port 443 before launching the instance.

## Key takeaways

- A security group rule has to match the port, the source address and the IP version
- Testing one layer at a time (NGINX, then the IP, then DNS) makes it clear where a problem is
- SSH access should be limited to known addresses, while a public website has to be open to everyone
- An EC2 public IP changes if the instance is stopped and started, which would break the A record. An Elastic IP would keep it fixed

## Next steps

- Add HTTPS with a Let's Encrypt certificate
- Use an Elastic IP so the address stays the same
- Build the same setup with Terraform instead of the AWS console
