# Install WireGuard:
sudo apt update && sudo apt install wireguard -y

# Key Generation
On both servers, generate private/public keys and a pre-shared key:
sudo mkdir -p /etc/wireguard/keys
sudo chmod 755 /etc/wireguard
cd /etc/wireguard/keys
umask 077  # Restrictive permissions

# Generate private/public keys
sudo wg genkey | sudo tee privatekey
sudo cat privatekey | sudo wg pubkey | sudo tee publickey

# Generate pre-shared key
sudo wg genpsk | sudo tee presharedkey


# Server Configuration
# Serever 1
Hetzner Server (/etc/wireguard/wg0.conf)
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <HETZNER_PRIVATE_KEY>

[Peer]
PublicKey = <LIGHTSAIL_PUBLIC_KEY>
PresharedKey = <PRESHARED_KEY>
AllowedIPs = 10.8.0.2/32
Endpoint = 203.0.113.10:51820
PersistentKeepalive = 25

# Server 2
Lightsail Server (/etc/wireguard/wg0.conf)
[Interface]
Address = 10.8.0.2/24
ListenPort = 51820
PrivateKey = <LIGHTSAIL_PRIVATE_KEY>

[Peer]
PublicKey = <HETZNER_PUBLIC_KEY>
PresharedKey = <PRESHARED_KEY>
AllowedIPs = 10.8.0.1/32
Endpoint = 203.0.113.20:51820
PersistentKeepalive = 25


# Enable IP Forwarding
On both servers, edit /etc/sysctl.conf and add:

net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1


# Apply changes
sudo sysctl -p


# Start WireGuard
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0

# Verify configuration
sudo wg show


# Verify Connectivity

Ping the other server:

ping 10.8.0.1  # From Hetzner to Lightsail
ping 10.8.0.2  # From Lightsail to Hetzner


Test port connectivity:

# On Lightsail
sudo apt install netcat-openbsd
nc -lvkp 8001

# On Hetzner
nc -vz 10.8.0.2 8001
