# Crontab Guru Dashboard on Amazon EC2

Install the self-hosted dashboard, access it through an SSH tunnel, and verify a scheduled job. The Linux cron daemon runs scheduled jobs. The dashboard lets you edit schedules, run jobs on demand, and inspect running jobs.

## 1. Launch and connect

Choose **Amazon Linux 2023** or **Ubuntu 24.04 LTS**. This lab assumes an EC2 instance reachable over SSH and outbound HTTPS access to download the installer. Allow inbound **TCP 22 from your public IP only**. Leave **TCP 9000** closed in every security group attached to the instance.

Run on your workstation. Replace `EC2_HOST` with the instance's reachable DNS name or IP and use the key pair selected at launch.

```bash
chmod 400 lab-key.pem
ssh -i lab-key.pem ec2-user@EC2_HOST  # Amazon Linux
ssh -i lab-key.pem ubuntu@EC2_HOST    # Ubuntu
```

Use only the SSH command for your AMI.

## 2. Install cron on EC2

| AMI | SSH user | Cron package | systemd unit |
| --- | --- | --- | --- |
| Amazon Linux 2023 | `ec2-user` | `cronie` | `crond.service` |
| Ubuntu 24.04 LTS | `ubuntu` | `cron` | `cron.service` |

**Amazon Linux 2023**

```bash
sudo dnf install -y cronie tar ca-certificates
command -v curl >/dev/null || sudo dnf install -y curl
sudo systemctl enable --now crond.service
systemctl is-active crond.service
```

**Ubuntu 24.04 LTS**

```bash
sudo apt-get update
sudo apt-get install -y cron curl tar ca-certificates
sudo systemctl enable --now cron.service
systemctl is-active cron.service
```

On either OS, check the instance time zone before scheduling jobs.

```bash
timedatectl status
```

For a lab that uses India Standard Time, set it explicitly with `sudo timedatectl set-timezone Asia/Kolkata`. Use UTC times when the instance is set to UTC.

## 3. Install and configure the dashboard

Run on EC2. Download and review the official installer before running it. The example opts out of installation telemetry.

```bash
curl -fsSL https://crontab.guru/install -o crontab-guru-install.sh &&
  less crontab-guru-install.sh &&
  sudo -H env TELEMETRY=off sh ./crontab-guru-install.sh
```

Set a dashboard username and a unique password when prompted. These are separate from the EC2 SSH credentials. If the installer launches the dashboard in the foreground, finish credential setup and press **Ctrl+C** before setting up systemd.

Continue from the original SSH login shell. The service uses the vendor's root service model so it can read and edit the selected user's crontab. Treat dashboard access as privileged access because the UI can run commands.

```bash
CRONITOR_BIN="$(sudo -H sh -c 'command -v cronitor')"
sudo test -x "$CRONITOR_BIN" && printf '%s\n' "$CRONITOR_BIN"
sudo -H "$CRONITOR_BIN" dash --help
sudo -H "$CRONITOR_BIN" configure \
  --users "$(id -un)" --allowed-ips 127.0.0.1
```

Confirm the first command block prints an absolute executable path before proceeding. The dashboard allowlist accepts the EC2 end of the SSH tunnel at `127.0.0.1`. If the installer did not prompt for credentials, run `sudo -H "$CRONITOR_BIN" dash --port 9000` interactively, complete the setup prompts, and stop it with **Ctrl+C**. Keep the same root context for configuration and systemd.

## 4. Start the dashboard at boot

Run in the same EC2 shell so `CRONITOR_BIN` is still available.

```bash
sudo test -x "$CRONITOR_BIN" &&
sudo tee /etc/systemd/system/crontab-guru-dashboard.service >/dev/null <<EOF
[Unit]
Description=Crontab Guru Dashboard
After=network.target

[Service]
Type=simple
User=root
ExecStart=$CRONITOR_BIN dash --port 9000
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now crontab-guru-dashboard.service
sudo systemctl status crontab-guru-dashboard.service --no-pager
sudo ss -ltnp 'sport = :9000'
```

Check the listener address shown by `ss`. If it shows a wildcard address, the process listens on network interfaces too. Keep TCP 9000 closed in the EC2 security groups and use the SSH tunnel below.

## 5. Open the dashboard through SSH

Open a **second terminal on your workstation** and run the command for your AMI.

```bash
# Amazon Linux 2023
ssh -i lab-key.pem -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9000:127.0.0.1:9000 ec2-user@EC2_HOST

# Ubuntu
ssh -i lab-key.pem -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9000:127.0.0.1:9000 ubuntu@EC2_HOST
```

Keep the tunnel terminal open. Visit [http://127.0.0.1:9000](http://127.0.0.1:9000) and sign in with the dashboard credentials. If local port 9000 is busy, use `-L 127.0.0.1:9001:127.0.0.1:9000` and open [http://127.0.0.1:9001](http://127.0.0.1:9001).

## 6. Practice with a cron job

On EC2, get the absolute path for a lab log file.

```bash
printf '%s\n' "$HOME/cron-demo.log"
```

In the dashboard, add a job under `ec2-user` or `ubuntu` as appropriate. Set the schedule to `* * * * *` (every minute). Use the command below with the absolute log path you just printed.

```bash
/bin/date -Is >> /home/ec2-user/cron-demo.log 2>&1
```

Save the job, wait until the next minute boundary, and verify the output from the original EC2 login shell. Then use **Run now** and check for an additional timestamp.

```bash
crontab -l
tail -n 5 "$HOME/cron-demo.log"
```

Delete the demo job in the dashboard after the lab to stop it writing every minute.

## Troubleshooting and maintenance

| Symptom | Check |
| --- | --- |
| Dashboard fails to start | Run `sudo journalctl -u crontab-guru-dashboard.service -n 50 --no-pager`. Check the executable path, credentials, and whether port 9000 is already in use. |
| Browser cannot connect | Keep the SSH tunnel open and check `sudo ss -ltnp 'sport = :9000'` on EC2. |
| Crontab is missing from the dashboard | Run `crontab -l` as the SSH user and confirm that user was selected in step 3. Restart the dashboard after changing its configuration. |
| Run now works but scheduled runs fail | Check `sudo journalctl -u crond.service -n 50 --no-pager` on Amazon Linux or `sudo journalctl -u cron.service -n 50 --no-pager` on Ubuntu. Check the schedule, absolute paths, and log file permissions. |

To update a CLI-based installation and restart the dashboard, run on EC2.

```bash
sudo -H cronitor update &&
  sudo systemctl restart crontab-guru-dashboard.service
```

## Optional Docker dashboard lab

Use a separate EC2 instance or stop the native dashboard before reusing port 9000. This variant requires Git, Docker with BuildKit, and the Docker Compose plugin. It uses the upstream Compose file with a loopback port mapping, named volumes, and credentials supplied at runtime.

Run on EC2 in Bash.

```bash
docker compose version
git clone https://github.com/cronitorio/cronitor-cli.git
cd cronitor-cli
read -r -p 'Dashboard username: ' CRONITOR_DASH_USER
read -r -s -p 'Dashboard password: ' CRONITOR_DASH_PASS
printf '\n'
export CRONITOR_DASH_USER CRONITOR_DASH_PASS
docker compose -f compose.dashboard.yml up -d --build
docker compose -f compose.dashboard.yml ps
unset CRONITOR_DASH_USER CRONITOR_DASH_PASS
```

Open the SSH tunnel from step 5. Docker administrators can inspect container environment variables. The bundled Compose service starts only the dashboard. Use the native EC2 lab above to practice scheduled execution with the host cron daemon.

## References

- [Crontab Guru dashboard deployment](https://crontab.guru/dashboard.html)
- [Cronitor CLI and optional Docker Compose deployment](https://github.com/cronitorio/cronitor-cli)
- [Amazon Linux 2023 cron support](https://docs.aws.amazon.com/linux/al2023/ug/cron.html)
- [AWS EC2 default login users](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/managing-users.html)
