# Private Docker Registry on AWS (HTTPS + Authentication)

🚀 **Personal DevOps Project** – Secure Docker Registry using AWS EC2, Let’s Encrypt, HTTP Basic Authentication, and Cloudflare DNS.

---

## 📌 Project Overview

This project demonstrates how to deploy a **private Docker Registry** on an **AWS EC2 instance**, secured with:

* 🔐 **HTTPS (TLS)** using Let’s Encrypt
* 🔑 **HTTP Basic Authentication** using `htpasswd`
* 🌐 **Custom domain** managed via Cloudflare

The goal is to replicate a **real-world, production-style registry setup** suitable for learning DevOps fundamentals and container security.

---

## 🏗 Architecture

```
Client (Docker CLI)
        ↓
   Cloudflare DNS
        ↓
 AWS EC2 Instance
        ↓
 Docker Registry (HTTPS + Auth)
```

![Architecture](./images/architecture.png)

---

## ⚙️ Technologies Used

* **AWS EC2** – Compute
* **Docker** – Container runtime
* **Docker Registry** – Image storage
* **Let’s Encrypt** – TLS certificates
* **HTTP Basic Auth (htpasswd)** – Authentication
* **Cloudflare** – DNS management

---

## ✅ Prerequisites

* AWS account
* EC2 instance (Linux)
* Docker installed on EC2
* Domain name added to Cloudflare
* Ports **80** and **443** open in EC2 security group

---

## 🌐 DNS Setup (Cloudflare)

Create DNS records:

* **A record (@)** → EC2 public IP
* **A record (www)** → EC2 public IP
* Proxy status: **DNS Only** (gray cloud)

---

## 🔐 Create Authentication Credentials

Generate `htpasswd` credentials using the `httpd` image:

```bash
docker run -it --rm httpd htpasswd -Bn <username>
```

Save the output to a file named `htpasswd`.

![htpasswd generation](./images/http-auth-setup.png)
---

## 📁 Project Structure

```
private-docker-registry-aws/
├── htpasswd
├── README.md
```

---

## ▶️ Run the Docker Registry

```bash
docker run -d --name registry \
  -p 443:5000 \
  -e REGISTRY_HTTP_TLS_LETSENCRYPT_CACHEFILE=/tmp/registry-letsencrypt \
  -e REGISTRY_HTTP_TLS_LETSENCRYPT_EMAIL=admin@example.com \
  -e REGISTRY_HTTP_TLS_LETSENCRYPT_HOSTS=registry.example.com \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM="Private Docker Registry" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/htpasswd \
  -v $(pwd)/htpasswd:/htpasswd:ro \
  registry:2
```

![Docker Registry](./images/registry-running.png)


---

## 🧪 Test the Registry

### Login

```bash
docker login registry.example.com
```

### Push & Pull

```bash
docker tag myimage registry.example.com/myimage:latest
docker push registry.example.com/myimage:latest
docker pull registry.example.com/myimage:latest
```

![Login](./images/login.png)
![Push](./images/success-push.png)
![Pull](./images/success-pull.png)

---

## 🔒 Security Notes

* All traffic encrypted using HTTPS
* Passwords stored as bcrypt hashes
* Credentials mounted read-only
* Registry access restricted to authenticated users

---

## 🚧 Limitations & Improvements

* No high availability (single EC2 instance)
* No object storage backend
* Basic authentication only

**Future Improvements:**

* Use AWS ALB + ACM
* S3-backed registry storage
* Token-based authentication
* Kubernetes deployment

---

## 📚 What I Learned

* How HTTPS and TLS certificates work in practice
* How Docker Registry authentication works
* How DNS, security, and containers interact
* Real-world DevOps debugging and configuration

---

## 🧾 Disclaimer

This project is for **learning purposes**. Production deployments should use stable registry versions, monitoring, backups, and hardened security controls.

---

## 🙌 Author

**Neel Barvaliya**
Aspiring DevOps Engineer | Cloud & Container Enthusiast
