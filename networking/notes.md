# Networking Notes

Core networking concepts, with examples from my [EC2 and NGINX project](README.md).

## IP addressing

An IP address identifies a device on a network, so other devices can find it and communicate with it.

| Type | Used for | Example |
|---|---|---|
| Public IP | Reaching a server from the internet | `18.170.74.11` |
| Private IP | Communication inside a private network, such as an AWS VPC | `172.31.19.246` |

The number after the slash (CIDR notation) sets the size of the range. A smaller number means a bigger range:

- `/32` is one exact address
- `/20` is 4,096 addresses
- `/16` is 65,536 addresses

## DNS

DNS translates a domain name into an IP address, so browsers can find the correct server.

- An **A record** connects a domain name to an IPv4 address
- `@` represents the root domain, such as `hamzadevops.co.uk`

Cloudflare can handle a record in two ways:

| Mode | What happens | What `dig` returns |
|---|---|---|
| Proxied | Traffic goes through Cloudflare first, which hides the server's IP | Cloudflare's IP |
| DNS only | Visitors connect directly to the server | The server's IP |

## Routing

- A **route table** decides where network traffic goes, based on its destination
- An **internet gateway** connects a VPC to the internet
- A subnet is **public** when its route table has a route to an internet gateway. Resources in it also need a public IP to be reached from the internet

## Firewalls and security groups

A security group is a virtual firewall in AWS. It controls which traffic can reach a server and leave it.

- Port 22 should be limited to known IP addresses, because SSH gives access to the server itself
- Port 80 is open to everyone on a public website, because anyone should be able to visit

Security groups are **stateful**: when an incoming connection is allowed, the return traffic is allowed automatically, without a separate outbound rule.

## Ports and protocols

| Port | Protocol | Used for |
|---|---|---|
| 22 | SSH | Managing a server remotely |
| 80 | HTTP | Web traffic, not encrypted |
| 443 | HTTPS | Encrypted web traffic |

**TCP** delivers data reliably and in order. It is used for websites and SSH.

**UDP** is faster but does not guarantee delivery. It is used for gaming, live streaming and most DNS lookups.

## Troubleshooting connectivity

When a site won't load, start with DNS and work towards the server:

1. **DNS:** does the domain resolve to the right IP? `dig +short hamzadevops.co.uk`
2. **HTTP:** does the server respond? `curl -I http://hamzadevops.co.uk`
3. **EC2:** is the instance running, and is the public IP still the same?
4. **Security group:** is port 80 allowed in?
5. **Routing:** does the subnet have a route to the internet gateway?
6. **NGINX:** is the service running? `sudo systemctl status nginx`

The error message narrows it down:

- **Connection timed out:** nothing came back. Look at the security group, routing, or whether the instance is running
- **Connection refused:** the server was reached, but nothing accepted the connection on that port. Look at NGINX
