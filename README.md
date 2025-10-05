# OpenVPN Server Setup Guide

A comprehensive step-by-step guide to set up a secure OpenVPN server on Ubuntu 24.04 LTS.

## 📋 Prerequisites

- Ubuntu 24.04 LTS (Desktop or Server)
- Root/sudo access
- Internet connection
- Basic terminal knowledge

## 🏗️ Project Structure

```
openvpn-server/
├── README.md                    # This guide
├── server.conf                  # OpenVPN server configuration
├── create_client.sh             # Client generation script
├── openvpn_setup.sh             # Setup guide script
└── certificates/                # Certificate directory (created during setup)
    ├── ca.crt                   # Certificate Authority
    ├── server.crt               # Server certificate
    ├── server.key               # Server private key
    ├── dh.pem                   # Diffie-Hellman parameters
    └── ta.key                   # HMAC authentication key
```

## 🚀 Step-by-Step Setup

### Step 1: System Update and Package Installation

```bash
# Update system packages
sudo apt update

# Install required packages
sudo apt install openvpn easy-rsa ufw -y
```

**What we install:**
- `openvpn` - VPN server software
- `easy-rsa` - Certificate management tool
- `ufw` - Firewall management

### Step 2: Set Up Certificate Authority (CA)

```bash
# Create certificate directory
make-cadir ~/openvpn-ca
cd ~/openvpn-ca

# Initialize PKI structure
./easyrsa init-pki

# Build Certificate Authority (press Enter for all prompts)
./easyrsa build-ca nopass
```

**What happens:**
- Creates PKI (Public Key Infrastructure) structure
- Generates Certificate Authority (CA) certificate and private key
- CA will be used to sign all other certificates

### Step 3: Generate Server Certificate

```bash
# Generate server certificate and key
./easyrsa build-server-full server nopass

# Generate Diffie-Hellman parameters (takes a few minutes)
./easyrsa gen-dh

# Generate HMAC authentication key
openvpn --genkey secret pki/ta.key
```

**What we create:**
- Server certificate and private key
- Diffie-Hellman parameters for secure key exchange
- HMAC key for packet authentication

### Step 4: Copy Certificates to OpenVPN Directory

```bash
# Copy all certificates to OpenVPN directory
sudo cp pki/ca.crt pki/issued/server.crt pki/private/server.key pki/dh.pem pki/ta.key /etc/openvpn/
```

**Files copied:**
- `ca.crt` - Certificate Authority
- `server.crt` - Server certificate
- `server.key` - Server private key
- `dh.pem` - Diffie-Hellman parameters
- `ta.key` - HMAC authentication key

### Step 5: Create Server Configuration

```bash
# Create server configuration file
sudo nano /etc/openvpn/server.conf
```

**Add the following configuration:**

```bash
# OpenVPN Server Configuration
port 1194
proto udp
dev tun

# Certificate files
ca ca.crt
cert server.crt
key server.key
dh dh.pem
tls-auth ta.key 0

# Network settings
server 10.8.0.0 255.255.255.0
ifconfig-pool-persist ipp.txt

# Push routes to client
push "redirect-gateway def1"
push "dhcp-option DNS 8.8.8.8"
push "dhcp-option DNS 8.8.4.4"

# Client settings
keepalive 10 120
cipher AES-256-CBC
auth SHA256
comp-lzo

# User and group
user nobody
group nogroup

# Logging
status /var/log/openvpn-status.log
log-append /var/log/openvpn.log
verb 3

# Security
explicit-exit-notify 1
```

**Configuration explanation:**
- `port 1194` - Standard OpenVPN port
- `proto udp` - UDP protocol (faster than TCP)
- `server 10.8.0.0 255.255.255.0` - VPN network range
- `push "redirect-gateway def1"` - Route all client traffic through VPN
- `push "dhcp-option DNS 8.8.8.8"` - Use Google DNS

### Step 6: Configure Firewall

```bash
# Allow OpenVPN port
sudo ufw allow 1194/udp

# Allow SSH (important - don't lock yourself out!)
sudo ufw allow ssh

# Enable firewall
sudo ufw --force enable

# Check firewall status
sudo ufw status
```

### Step 7: Enable IP Forwarding

```bash
# Edit sysctl configuration
sudo nano /etc/sysctl.conf

# Find and uncomment this line (remove the #):
net.ipv4.ip_forward=1

# Apply changes
sudo sysctl -p
```

**What this does:**
- Allows the server to forward packets between network interfaces
- Required for VPN clients to access the internet

### Step 8: Start OpenVPN Service

```bash
# Start OpenVPN service
sudo systemctl start openvpn@server

# Enable OpenVPN to start on boot
sudo systemctl enable openvpn@server

# Check service status
sudo systemctl status openvpn@server
```

### Step 9: Generate Client Certificate

```bash
# Navigate to certificate directory
cd ~/openvpn-ca

# Generate client certificate (replace 'client1' with desired name)
./easyrsa build-client-full client1 nopass
```

### Step 10: Create Client Configuration

```bash
# Create client config directory
mkdir -p ~/client-configs/files

# Create client configuration file
nano ~/client-configs/files/client1.ovpn
```

**Add the following client configuration:**

```bash
client
dev tun
proto udp
remote YOUR_SERVER_IP 1194
resolv-retry infinite
nobind
persist-key
persist-tun
cipher AES-256-CBC
auth SHA256
comp-lzo
verb 3
key-direction 1

<ca>
```

**Then add the certificates:**

```bash
# Add CA certificate
cat pki/ca.crt >> ~/client-configs/files/client1.ovpn

# Add closing tag and client certificate
echo "</ca>" >> ~/client-configs/files/client1.ovpn
echo "" >> ~/client-configs/files/client1.ovpn
echo "<cert>" >> ~/client-configs/files/client1.ovpn
cat pki/issued/client1.crt >> ~/client-configs/files/client1.ovpn
echo "</cert>" >> ~/client-configs/files/client1.ovpn
echo "" >> ~/client-configs/files/client1.ovpn
echo "<key>" >> ~/client-configs/files/client1.ovpn
cat pki/private/client1.key >> ~/client-configs/files/client1.ovpn
echo "</key>" >> ~/client-configs/files/client1.ovpn
echo "" >> ~/client-configs/files/client1.ovpn
echo "<tls-auth>" >> ~/client-configs/files/client1.ovpn
cat pki/ta.key >> ~/client-configs/files/client1.ovpn
echo "</tls-auth>" >> ~/client-configs/files/client1.ovpn
```

**Important:** Replace `YOUR_SERVER_IP` with your actual server IP address.

### Step 11: Find Your Server IP

```bash
# Find your server's IP address
ip addr show
```

Look for your network interface (usually `ens33` or `eth0`) and note the IP address.

### Step 12: Update Client Configuration

```bash
# Edit client configuration
nano ~/client-configs/files/client1.ovpn

# Replace YOUR_SERVER_IP with your actual server IP
# Example: remote 192.168.1.100 1194
```

## 🔧 Troubleshooting

### Check OpenVPN Service Status

```bash
# Check service status
sudo systemctl status openvpn@server

# Check logs
sudo journalctl -u openvpn@server -f

# Check if OpenVPN is listening on port 1194
sudo ss -ulnp | grep 1194
```

### Check Firewall

```bash
# Check firewall status
sudo ufw status

# Check if port 1194 is open
sudo ufw status | grep 1194
```

### Check IP Forwarding

```bash
# Check if IP forwarding is enabled
cat /proc/sys/net/ipv4/ip_forward
# Should return 1
```

### Check Certificates

```bash
# Verify certificates are in place
ls -la /etc/openvpn/
# Should show: ca.crt, server.crt, server.key, dh.pem, ta.key
```

## 📱 Client Setup

### Windows
1. Download OpenVPN GUI from [openvpn.net](https://openvpn.net/client/)
2. Install and run as administrator
3. Copy `client1.ovpn` to OpenVPN config directory
4. Right-click OpenVPN GUI → Import file
5. Connect to VPN

### macOS
1. Download Tunnelblick from [tunnelblick.net](https://tunnelblick.net/)
2. Install and import `client1.ovpn`
3. Connect to VPN

### Linux
```bash
# Install OpenVPN client
sudo apt install openvpn

# Connect to VPN
sudo openvpn --config client1.ovpn
```

### Android/iOS
1. Install "OpenVPN Connect" from app store
2. Import `client1.ovpn` file
3. Connect to VPN

## 🔒 Security Features

### Encryption
- **AES-256-CBC** - Military-grade encryption
- **SHA256** - Secure hash algorithm
- **TLS** - Secure key exchange

### Authentication
- **Certificate-based** - Each client has unique certificate
- **HMAC** - Packet authentication
- **CA-signed** - All certificates signed by trusted CA

### Network Security
- **TUN interface** - Virtual network interface
- **IP forwarding** - Secure packet routing
- **Firewall rules** - Only necessary ports open

## 📊 Monitoring

### Check Connected Clients

```bash
# Check OpenVPN status log
sudo cat /var/log/openvpn-status.log

# Check systemd logs
sudo journalctl -u openvpn@server --no-pager -n 20
```

### Check Network Traffic

```bash
# Monitor VPN traffic
sudo tcpdump -i tun0

# Check network interfaces
ip addr show
```

## 🛠️ Maintenance

### Generate New Client Certificate

```bash
# Navigate to certificate directory
cd ~/openvpn-ca

# Generate new client certificate
./easyrsa build-client-full client2 nopass

# Create client configuration (follow Step 10)
```

### Revoke Client Certificate

```bash
# Navigate to certificate directory
cd ~/openvpn-ca

# Revoke client certificate
./easyrsa revoke client1

# Update CRL
./easyrsa gen-crl

# Copy CRL to OpenVPN directory
sudo cp pki/crl.pem /etc/openvpn/

# Add to server.conf
echo "crl-verify crl.pem" | sudo tee -a /etc/openvpn/server.conf

# Restart OpenVPN
sudo systemctl restart openvpn@server
```

### Backup Certificates

```bash
# Create backup directory
mkdir -p ~/openvpn-backup

# Backup certificates
sudo cp -r /etc/openvpn/ ~/openvpn-backup/
cp -r ~/openvpn-ca/ ~/openvpn-backup/
cp -r ~/client-configs/ ~/openvpn-backup/
```

## 📝 File Locations Summary

### Server Files
- `/etc/openvpn/server.conf` - Server configuration
- `/etc/openvpn/ca.crt` - Certificate Authority
- `/etc/openvpn/server.crt` - Server certificate
- `/etc/openvpn/server.key` - Server private key
- `/etc/openvpn/dh.pem` - Diffie-Hellman parameters
- `/etc/openvpn/ta.key` - HMAC key

### Certificate Management
- `~/openvpn-ca/` - Certificate Authority directory
- `~/openvpn-ca/pki/` - PKI structure
- `~/client-configs/files/` - Client configuration files

### Logs
- `/var/log/openvpn.log` - OpenVPN server logs
- `/var/log/openvpn-status.log` - Connection status
- `sudo journalctl -u openvpn@server` - Systemd logs

## 🎯 Testing Your Setup

### Server Tests

```bash
# Test OpenVPN service
sudo systemctl status openvpn@server

# Test port listening
sudo ss -ulnp | grep 1194

# Test IP forwarding
cat /proc/sys/net/ipv4/ip_forward

# Test firewall
sudo ufw status
```

### Client Tests

```bash
# Test VPN connection
ping 10.8.0.1

# Test internet access
ping 8.8.8.8

# Test DNS resolution
nslookup google.com

# Check your public IP
curl ifconfig.me
```

## 🚨 Security Considerations

### Best Practices
1. **Regular Updates** - Keep system and OpenVPN updated
2. **Strong Passwords** - Use strong passwords for all accounts
3. **Certificate Management** - Regularly rotate certificates
4. **Firewall Rules** - Only open necessary ports
5. **Log Monitoring** - Monitor logs for suspicious activity

### Network Security
- **Private Network** - Use private IP ranges (10.8.0.0/24)
- **DNS Security** - Use trusted DNS servers (8.8.8.8, 8.8.4.4)
- **Traffic Encryption** - All traffic encrypted with AES-256

## 📞 Support

If you encounter issues:

1. **Check logs** - `sudo journalctl -u openvpn@server -f`
2. **Verify configuration** - `sudo openvpn --config /etc/openvpn/server.conf --test-crypto`
3. **Check network** - `sudo ss -ulnp | grep 1194`
4. **Test certificates** - `openssl x509 -in /etc/openvpn/ca.crt -text -noout`

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

**🎉 Congratulations! Your OpenVPN server is now ready to provide secure, encrypted connections for your clients.**
