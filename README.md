# Odoo-18-Installation-Guide-Using-Docker-on-Ubuntu-22.04-Desktop

## 1. Prepare Your Ubuntu 22.04 Desktop

- Open a terminal window on your Ubuntu 22.04 Desktop.

---

## 2. Update Your System

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 3. Install Docker & Docker Compose

```bash
# Install Docker
sudo apt install -y docker.io

# Start and enable Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Install Docker Compose
sudo apt install -y docker-compose

# Verify installations
docker --version
docker-compose --version
```

---

## 4. Create Directory Structure for Odoo 18

```bash
mkdir -p ~/odoo18-docker/addons ~/odoo18-docker/config ~/odoo18-docker/logs
```

---

## 5. Create Odoo Configuration File

```bash
nano ~/odoo18-docker/config/odoo.conf
```

Paste the following content:

```
[options]
admin_passwd = admin18
db_host = db
db_port = 5432
db_user = odoo
db_password = odoo
addons_path = /usr/lib/python3/dist-packages/odoo/addons,/mnt/extra-addons
logfile = /var/log/odoo/odoo.log
```

**Save and exit**:  
Press `Ctrl + O`, then `Enter`, then `Ctrl + X`.

---

## 6. Create Docker Compose File

```bash
nano ~/odoo18-docker/docker-compose.yml
```

Paste the following content:

```yaml
version: '3.1'
services:
  odoo:
    image: odoo:18
    container_name: odoo18
    depends_on:
      - db
    ports:
      - "8070:8069" # Maps host 8070 to Odoo's 8069 port (so it doesn't conflict with other Odoo instances)
    volumes:
      - odoo18-data:/var/lib/odoo
      - ./addons:/mnt/extra-addons
      - ./config/odoo.conf:/etc/odoo/odoo.conf
      - ./logs:/var/log/odoo
    environment:
      - HOST=db
      - USER=odoo
      - PASSWORD=odoo
      - POSTGRES_DB=postgres
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=odoo

  db:
    image: postgres:15
    container_name: odoo18-db
    environment:
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=odoo
      - POSTGRES_DB=postgres
    volumes:
      - db18-data:/var/lib/postgresql/data

volumes:
  odoo18-data:
  db18-data:
```

**Save and exit**:  
Press `Ctrl + O`, then `Enter`, then `Ctrl + X`.

---

## 7. Start Odoo 18 Containers

```bash
cd ~/odoo18-docker
sudo docker-compose up -d
```

---

## 8. Open Firewall Port 8070 (If Running on AWS Lightsail)

If you are on AWS Lightsail:
1. Go to the **Lightsail dashboard**.
2. Select your instance, then the **Networking** tab.
3. Under **Firewall** > click **Add rule**:
   - **Application**: Custom
   - **Port range**: 8070
   - **Source type**: Anywhere (or restrict as needed)

If you are running locally, ensure your firewall (if any) allows port 8070.

---

## 9. Access Odoo 18

Open your browser and go to:  
- **For AWS:** `http://<your-public-IP>:8070`
- **For local desktop:** `http://localhost:8070` or `http://127.0.0.1:8070`

You should see the Odoo 18 database setup screen.

---

## 10. Managing Odoo 18 Containers

- **Check running containers:**
  ```bash
  sudo docker ps
  ```

- **Stop containers:**
  ```bash
  sudo docker-compose down
  ```

- **Restart containers:**
  ```bash
  sudo docker-compose up -d
  ```

- **View running containers (from the odoo18-docker folder):**
  ```bash
  cd ~/odoo18-docker
  sudo docker ps
  ```

---

## 11. Important Notes

- The Docker Compose file maps port `8070` on your machine to Odoo's default port `8069`, so you can run multiple Odoo instances (e.g., Odoo 17 on 8069, Odoo 18 on 8070) without port conflicts.
- **To make Odoo accessible over the internet (AWS):**  
  You must open port `8070` in the AWS Lightsail firewall as described above.
- **Access Odoo:**  
  Use your public IP (for AWS) or `localhost` (for local desktop).

---

## 12. Next Steps

Let me know if you want to:
- Run Odoo 17 and 18 simultaneously
- Connect to a domain like `odoo18.yoursite.com`
- Add custom modules or themes

---

## Reference

- To access or manage containers, always go to your `odoo18-docker` directory first.
- If you need to view or stop containers, use the commands above.
- For multiple Odoo installations, just use different host ports in the Docker Compose file (e.g., 8069:8069 for Odoo 17, 8070:8069 for Odoo 18).

---

*This guide is refined for clarity and accuracy for Ubuntu Desktop. No steps were skipped!*
