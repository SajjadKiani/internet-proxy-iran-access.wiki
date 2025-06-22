# Internet Proxy (Iran Access internet)

## Complete Setup Documentation

### Goal: Access International Internet from Laptop via Server B and Server A

### Prerequisites:

  * **Server A:** Ubuntu/Debian based (or similar), has international internet access.
  * **Server B:** Ubuntu/Debian based (or similar), has *no* international internet but is reachable by SSH from Server A.
  * **SSH Key-Based Authentication:**
      * You must be able to SSH from **Server A** to **Server B** without a password (using SSH keys). This is crucial for the reverse tunnel.
      * On **Server A** (as the user you'll run `autossh` as, e.g., `USER_ON_SERVER_A`):
        ```bash
        ssh-keygen -t rsa -b 4096 # Press Enter for defaults if no passphrase desired
        ssh-copy-id USER_ON_SERVER_B@SERVER_B_IP # Replace placeholders
        ```
        Test it: `ssh USER_ON_SERVER_B@SERVER_B_IP` should log in without asking for a password.

-----

### Part 1: Server A Setup (International Server)

This section sets up the SSH Dynamic SOCKS proxy and the persistent reverse SSH tunnel to Server B.

**1. Install `autossh` and `ssh` client (if not already installed):**
` bash sudo apt update sudo apt install autossh openssh-client  `

**2. Create Systemd Service for SSH Dynamic SOCKS Proxy:**
This service makes a SOCKS proxy available on Server A's `localhost:1080`.

* Open the service file:
    ```bash
    sudo nano /etc/systemd/system/ssh-socks-proxy.service
    ```
* Paste the following:
    ```systemd
    [Unit]
    Description=SSH Dynamic SOCKS Proxy (port 1080)
    After=network.target

    [Service]
    User=root # Recommended for binding to low port and simplicity.
    Group=root
    Type=simple
    ExecStart=/usr/bin/ssh -N -D 1080 -o "ServerAliveInterval 60" -o "ServerAliveCountMax 2" localhost
    Restart=always
    RestartSec=5
    StandardOutput=journal
    StandardError=journal

    [Install]
    WantedBy=multi-user.target
    ```
    *Note: `localhost` in `ExecStart` refers to Server A itself, so no external SSH key is needed for this specific command.*

* **Save & Exit:** `Ctrl+O`, Enter, `Ctrl+X`.


**3. Reload Systemd, Enable, and Start SSH SOCKS Proxy Service:**
```bash 
sudo systemctl daemon-reload 
sudo systemctl enable ssh-socks-proxy.service 
sudo systemctl start ssh-socks-proxy.service s
udo systemctl status ssh-socks-proxy.service # Verify it's active (running)   
```

**4. Create `autossh` Systemd Service for Reverse Tunnel to Server B:**
This service creates the tunnel from Server A to Server B, making Server A's `localhost:1080` proxy available on Server B's `localhost:1091`.

* Open the service file:
    ```bash
    sudo nano /etc/systemd/system/autossh-reverse-tunnel-to-b.service
    ```
* Paste the following:
    ```systemd
    [Unit]
    Description=AutoSSH Reverse Tunnel from Server A to Server B
    After=network.target ssh-socks-proxy.service # Ensure the SOCKS proxy starts first

    [Service]
    User=root # Recommended for simplicity and consistent behavior
    Group=root # Set the group to root as well
    Type=simple
    ExecStart=/usr/bin/autossh -M 0 \
      -o "ExitOnForwardFailure yes" \
      -o "ServerAliveInterval 30" \
      -o "ServerAliveCountMax 3" \
      -N -T \
      -R 1091:localhost:1080 USER_ON_SERVER_B@SERVER_B_IP
    Restart=always
    RestartSec=5
    StandardOutput=journal
    StandardError=journal

    [Install]
    WantedBy=multi-user.target
    ```
    **Crucial:** Replace `USER_ON_SERVER_B@SERVER_B_IP` with your actual username and IP for Server B.

* **Save & Exit:** `Ctrl+O`, Enter, `Ctrl+X`.


**5. Reload Systemd, Enable, and Start `autossh` Service:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable autossh-reverse-tunnel-to-b.service
sudo systemctl start autossh-reverse-tunnel-to-b.service
sudo systemctl status autossh-reverse-tunnel-to-b.service # Verify it's active (running) 
```

**Test Tunnel on Server B (Optional, but Recommended):**
* SSH to **Server B**.
* Check if port 1091 is listening locally:
    ```bash
    sudo ss -tulnp | grep 1091
    ```
    You should see `127.0.0.1:1091` (or `0.0.0.0:1091`) listening, usually by `sshd`.
* Test if it acts as a SOCKS proxy (requires `curl` with SOCKS support on Server B):
    ```bash
    # Ensure curl is installed (manual transfer if Server B is offline)
    curl --socks5 127.0.0.1:1091 https://www.google.com
    ```
    This should return HTML from Google, confirming your tunnel is working.

-----

### Part 2: Server B Setup (Local Server)

This section sets up V2Ray on Server B to receive connections from your laptop and forward them through the tunnel.

**1. Acquire and Transfer V2Ray Binaries to Server B:**
* **On Server A:**
```bash
# Replace v5.x.x with the actual version
wget https://github.com/v2fly/v2ray-core/releases/latest/download/v2ray-linux-64.zip 
unzip v2ray-linux-64.zip -d v2ray_binaries  
```
* **On Server A (transfer to Server B):**
```bash
scp -r v2ray_binaries/ USER_ON_SERVER_B@SERVER_B_IP:/tmp/  
```
* **On Server B:**
```bash 
sudo mkdir -p /opt/v2ray/ 
sudo cp -r /tmp/v2ray_binaries/* /opt/v2ray/ 
sudo chmod +x /opt/v2ray/v2ray /opt/v2ray/v2ctl  
```

**2. Generate a UUID (Universally Unique Identifier):**
* On Server B, generate a UUID:
`/opt/v2ray/v2ray uuid`
(Example: `f8a5f7d2-5a3e-4b6c-8d1e-9a0c7b2d5f1e`)

* **Copy this UUID.**

**3. Configure V2Ray (`/opt/v2ray/config.json`):**
This config sets up a VMess inbound (for your laptop) and a SOCKS outbound (to your `localhost:1091` tunnel).


* Open the config file on **Server B**:
    ```bash
    sudo nano /opt/v2ray/config.json
    ```
* Paste the following. **Remember to replace `YOUR_GENERATED_UUID_HERE` with the UUID you just generated.**
    ```json
    {
    "inbounds": [
        {
            "port": 1085,             
            "protocol": "vmess",
            "settings": {
              "clients": [
                {
                  "id": "YOUR_GENERATED_UUID_HERE", 
                  "alterId": 0,                   
                  "security": "auto"              
                }
              ],
              "disableInsecureEncryption": false 
            },
            "streamSettings": {
              "network": "tcp",
              "tcpSettings": {
                "header": {
                  "type": "none"                  
                }
              }
            },
            "sniffing": {
              "enabled": true,
              "destOverride": ["http", "tls"]
            },
            "udp": true,                         
            "listen": "0.0.0.0"                 
          }
    ],
    "outbounds": [
      {
        "protocol": "socks",
        "settings": {
          "servers": [
            {
              "address": "127.0.0.1",
              "port": 1091,
              "users": [
              ]
            }
          ]
        },
        "tag": "proxy_outbound"
      },
      {
        "protocol": "freedom",
        "settings": {},
        "tag": "direct"
      }
    ],
    "routing": {
      "rules": [
        {
          "type": "field",
          "outboundTag": "proxy_outbound",
          "port": "0-65535",
          "network": "tcp,udp"
        }
      ]
    }
  }
    ```
* **Save & Exit:** `Ctrl+O`, Enter, `Ctrl+X`.


**4. Create V2Ray Systemd Service:**
This sets up V2Ray to start automatically and restart if needed.

* Open the service file on **Server B**:
    ```bash
    sudo nano /etc/systemd/system/v2ray.service
    ```
* Paste the following:
    ```systemd
    [Unit]
    Description=V2Ray Service
    Documentation=https://www.v2fly.org/
    After=network.target nss-lookup.target

    [Service]
    Type=simple
    User=root
    Group=root # Set the group to root as well
    WorkingDirectory=/opt/v2ray/ # Crucial: V2Ray needs this to find its data files
    ExecStart=/opt/v2ray/v2ray run -config /opt/v2ray/config.json
    Restart=on-failure
    LimitNPROC=500
    LimitNOFILE=100000

    [Install]
    WantedBy=multi-user.target
    ```
* **Save & Exit:** `Ctrl+O`, Enter, `Ctrl+X`.


**5. Reload Systemd, Enable, and Start V2Ray Service:**
```bash 
sudo systemctl daemon-reload 
sudo systemctl enable v2ray.service 
sudo systemctl start v2ray.service 
sudo systemctl status v2ray.service # Verify it's active (running) 
```

**6. Configure Firewall on Server B:**
Allow incoming connections to V2Ray's port (1085) from your laptop.

* **If using UFW (Uncomplicated Firewall - common on Ubuntu/Debian):**
    ```bash
    sudo ufw allow 1085/tcp
    sudo ufw allow 1085/udp # For UDP traffic (DNS, etc.)
    sudo ufw reload
    ```

* **If using FirewallD (common on CentOS/RHEL/Fedora):**
    ```bash
    sudo firewall-cmd --permanent --add-port=1085/tcp
    sudo firewall-cmd --permanent --add-port=1085/udp
    sudo firewall-cmd --reload
    ```


-----

### Part 3: Laptop Setup (V2Ray Client)

**1. Install a V2Ray Client:**
* **Windows:** V2RayN, Qv2ray, Clash for Windows
* **macOS:** Qv2ray, V2RayX, ClashX
* **Android:** V2RayNG
* **iOS:** Shadowrocket, Quantumult X
* **Linux:** Qv2ray, Clash for Linux

**2. Configure the V2Ray Client:**
* Open your chosen V2Ray client.
* Add a new server/connection.
* **Protocol:** `VMess`
* **Address (or Server IP):** The public IP address of **Server B** (e.g., `SERVER_B_IP`).
* **Port:** `1085` (the inbound port you configured for V2Ray on Server B).
* **User ID (UUID):** **Paste the exact UUID you generated in Part 2, Step 2.**
* **Alter ID:** `0`
* **Security/Encryption:** `auto`
* **Network (or Transport Protocol):** `TCP`
* **Header Type:** `None` (or `default`).
\ **UDP Enabled:** Ensure UDP is enabled in your client if you want UDP traffic (e.g., DNS, some games) to go through the tunnel.

**3. Activate the connection:**
* Save the configuration and activate this new server profile in your client.

**4. Test Internet Connectivity:**
* Open a web browser on your laptop and go to `https://www.google.com` or `https://www.whatismyip.com`.
* Your displayed public IP address should now be the public IP address of **Server A**, confirming your traffic is routing correctly.

