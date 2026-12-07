# Express (frontend) + Flask (backend) on AWS EC2

Browser -> Express (port 3000) -> Flask (127.0.0.1:5000, private)

## 1. Launch EC2
- Ubuntu 22.04/24.04, t2.micro/t3.micro is fine
- Security group inbound: SSH (22) from your IP, Custom TCP 3000 from 0.0.0.0/0
  (Do NOT open 5000. Flask is only reachable from Express on localhost.)

## 2. Install dependencies
```bash
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
sudo apt update
sudo apt install -y python3-venv python3-pip curl
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

## 3. Copy the project
From your local machine:
```bash
scp -i your-key.pem -r myapp ubuntu@<EC2_PUBLIC_IP>:~/
```

## 4. Set up backend
```bash
cd ~/myapp/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate
```

## 5. Set up frontend
```bash
cd ~/myapp/frontend
npm install
```

## 6. Run both as services (auto-start, auto-restart)

Backend:
```bash
sudo tee /etc/systemd/system/flask-backend.service <<'UNIT'
[Unit]
Description=Flask backend
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/myapp/backend
ExecStart=/home/ubuntu/myapp/backend/venv/bin/gunicorn -w 2 -b 127.0.0.1:5000 app:app
Restart=always

[Install]
WantedBy=multi-user.target
UNIT
```

Frontend:
```bash
sudo tee /etc/systemd/system/express-frontend.service <<'UNIT'
[Unit]
Description=Express frontend
After=network.target flask-backend.service

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/myapp/frontend
ExecStart=/usr/bin/node server.js
Environment=PORT=3000
Restart=always

[Install]
WantedBy=multi-user.target
UNIT
```

Start them:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now flask-backend express-frontend
sudo systemctl status flask-backend express-frontend
```

## 7. Open it
http://<EC2_PUBLIC_IP>:3000

## Useful commands
```bash
journalctl -u flask-backend -f      # backend logs
journalctl -u express-frontend -f   # frontend logs
curl http://127.0.0.1:5000/api/health
```

## Optional: serve on port 80
Either open port 80 in the security group and run `sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000`,
or put Nginx in front of Express (and add a domain + HTTPS via certbot).
