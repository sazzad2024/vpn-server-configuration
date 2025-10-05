# OpenVPN Troubleshooting Guide

## 🔍 Common Issues and Solutions

### 1. OpenVPN Service Won't Start

**Symptoms:**
- `sudo systemctl status openvpn@server` shows failed
- Service fails to start

**Solutions:**
```bash
# Check configuration syntax
sudo openvpn --config /etc/openvpn/server.conf --test-crypto

# Check if certificates exist
ls -la /etc/openvpn/

# Check logs
sudo journalctl -u openvpn@server --no-pager -n 20

# Restart service
sudo systemctl restart openvpn@server
```

### 2. Client Can't Connect

**Symptoms:**
- Client connection times out
- "Connection refused" errors

**Solutions:**
```bash
# Check if OpenVPN is listening
sudo ss -ulnp | grep 1194

# Check firewall
sudo ufw status

# Check server IP
ip addr show

# Test from client
telnet SERVER_IP 1194
```

### 3. DNS Not Working

**Symptoms:**
- Can't resolve domain names
- DNS queries timeout

**Solutions:**
```bash
# Check DNS configuration on server
sudo cat /etc/openvpn/server.conf | grep -E "(push|dns)"

# Disable systemd-resolved
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved

# Set static DNS
sudo nano /etc/resolv.conf
# Add: nameserver 8.8.8.8

# Restart OpenVPN
sudo systemctl restart openvpn@server
```

### 4. Client Can't Access Internet

**Symptoms:**
- VPN connects but no internet access
- Can ping VPN server but not external sites

**Solutions:**
```bash
# Check IP forwarding
cat /proc/sys/net/ipv4/ip_forward
# Should return 1

# Enable IP forwarding
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Check NAT rules
sudo iptables -t nat -L -n -v

# Add NAT rules
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o ens33 -j MASQUERADE
sudo iptables -A FORWARD -i tun0 -o ens33 -s 10.8.0.0/24 -j ACCEPT
sudo iptables -A FORWARD -i ens33 -o tun0 -d 10.8.0.0/24 -j ACCEPT
```

### 5. Certificate Issues

**Symptoms:**
- "Certificate verification failed"
- "TLS handshake failed"

**Solutions:**
```bash
# Check certificate validity
openssl x509 -in /etc/openvpn/ca.crt -text -noout
openssl x509 -in /etc/openvpn/server.crt -text -noout

# Regenerate certificates
cd ~/openvpn-ca
./easyrsa build-ca nopass
./easyrsa build-server-full server nopass

# Copy new certificates
sudo cp pki/ca.crt pki/issued/server.crt pki/private/server.key /etc/openvpn/
```

### 6. Firewall Blocking Connections

**Symptoms:**
- Can't connect from external clients
- Port 1194 not accessible

**Solutions:**
```bash
# Check firewall status
sudo ufw status

# Allow OpenVPN port
sudo ufw allow 1194/udp

# Check if port is open
sudo ufw status | grep 1194

# Test port accessibility
sudo ss -ulnp | grep 1194
```

### 7. HMAC Authentication Errors

**Symptoms:**
- "packet HMAC authentication failed"
- "TLS Error: incoming packet authentication failed"

**Solutions:**
```bash
# Check HMAC key
sudo cat /etc/openvpn/ta.key

# Regenerate HMAC key
cd ~/openvpn-ca
openvpn --genkey secret pki/ta.key
sudo cp pki/ta.key /etc/openvpn/

# Update client config with new HMAC key
# Regenerate client configuration
```

### 8. Client Configuration Issues

**Symptoms:**
- Client config not working
- "Unsupported options" errors

**Solutions:**
```bash
# Check client config syntax
sudo openvpn --config client1.ovpn --test-crypto

# Simplify client config
# Remove unsupported options like:
# - resolv-retry
# - persist-key
# - persist-tun

# Add key-direction
echo "key-direction 1" >> client1.ovpn
```

### 9. Network Interface Issues

**Symptoms:**
- TUN interface not created
- Network routing problems

**Solutions:**
```bash
# Check TUN interface
ip addr show tun0

# Check network interfaces
ip addr show

# Check routing table
ip route show

# Restart OpenVPN
sudo systemctl restart openvpn@server
```

### 10. Performance Issues

**Symptoms:**
- Slow connection speeds
- High latency

**Solutions:**
```bash
# Check server load
top
htop

# Check network usage
sudo nethogs

# Optimize OpenVPN config
# Add to server.conf:
# sndbuf 0
# rcvbuf 0
# push "sndbuf 0"
# push "rcvbuf 0"
```

## 🔧 Diagnostic Commands

### Check Service Status
```bash
sudo systemctl status openvpn@server
sudo systemctl is-active openvpn@server
sudo systemctl is-enabled openvpn@server
```

### Check Logs
```bash
# Systemd logs
sudo journalctl -u openvpn@server -f

# OpenVPN logs
sudo tail -f /var/log/openvpn.log

# Status log
sudo cat /var/log/openvpn-status.log
```

### Check Network
```bash
# Check listening ports
sudo ss -tulnp | grep 1194

# Check network interfaces
ip addr show

# Check routing
ip route show

# Test connectivity
ping 10.8.0.1
```

### Check Certificates
```bash
# Verify CA certificate
openssl x509 -in /etc/openvpn/ca.crt -text -noout

# Verify server certificate
openssl x509 -in /etc/openvpn/server.crt -text -noout

# Check certificate chain
openssl verify -CAfile /etc/openvpn/ca.crt /etc/openvpn/server.crt
```

### Check Firewall
```bash
# Check UFW status
sudo ufw status verbose

# Check iptables rules
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v

# Check if port is open
sudo ufw status | grep 1194
```

## 🚨 Emergency Recovery

### If You're Locked Out
```bash
# If SSH is blocked, access server directly
# Reset firewall rules
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 1194/udp
sudo ufw --force enable
```

### If OpenVPN Won't Start
```bash
# Stop service
sudo systemctl stop openvpn@server

# Check configuration
sudo openvpn --config /etc/openvpn/server.conf --test-crypto

# Start in foreground for debugging
sudo openvpn --config /etc/openvpn/server.conf
```

### If Certificates Are Corrupted
```bash
# Backup current certificates
sudo cp -r /etc/openvpn/ ~/openvpn-backup-$(date +%Y%m%d)/

# Regenerate all certificates
cd ~/openvpn-ca
./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa build-server-full server nopass
./easyrsa gen-dh
openvpn --genkey secret pki/ta.key

# Copy new certificates
sudo cp pki/ca.crt pki/issued/server.crt pki/private/server.key pki/dh.pem pki/ta.key /etc/openvpn/

# Restart service
sudo systemctl restart openvpn@server
```

## 📞 Getting Help

### Useful Resources
- [OpenVPN Documentation](https://openvpn.net/community-resources/)
- [OpenVPN Community Forum](https://forums.openvpn.net/)
- [Ubuntu OpenVPN Guide](https://help.ubuntu.com/community/OpenVPN)

### Log Analysis
When asking for help, provide:
1. Server logs: `sudo journalctl -u openvpn@server --no-pager -n 50`
2. Client logs (if available)
3. Network configuration: `ip addr show`
4. Firewall status: `sudo ufw status`
5. Service status: `sudo systemctl status openvpn@server`

### Common Error Messages
- **"TLS Error: incoming packet authentication failed"** - HMAC key mismatch
- **"Certificate verification failed"** - Certificate issues
- **"Connection refused"** - Firewall or service not running
- **"No route to host"** - Network routing issues
- **"DNS resolution failed"** - DNS configuration problems
