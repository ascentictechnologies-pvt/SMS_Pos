# Ascentic Relay releases

Installation packages for Ascentic Relay (SMS Manager). This repository holds release packages only, not source code.

Download these files from the [latest release](../../releases/latest):

| File | Purpose |
|---|---|
| `smsmanager-release-<version>.tar.gz` | The application |
| `smsmanager-release-<version>.tar.gz.sha256` | Checksum of the application package |
| `install.sh` | Installer, for both new installations and upgrades |

## Requirements

- Ubuntu 20.04+ or Debian 11+, with root or sudo access
- A domain name that points to the server
- Internet access from the server
- For a new installation: SMTP details, because Platform Admin sign-in needs a code sent by email

Copy the three files to the same folder on the server, then check the package:

```bash
sha256sum -c smsmanager-release-v1.9.71.tar.gz.sha256
chmod +x install.sh
```

## New installation

```bash
sudo ./install.sh \
  --archive ./smsmanager-release-v1.9.71.tar.gz \
  --domain <your-domain> \
  --admin-email <your-email> \
  --connection-string "Host=localhost;Port=5432;Database=SMSManager;Username=smsmanager_app;Password=<strong-password>"
```

The installer asks for the Platform Admin account and SMTP details.

## Upgrade

1. Choose a time when no bulk SMS batch is running. The service restarts during the upgrade.
2. Back up the database and the settings file. The installer does not undo database changes.

   ```bash
   sudo -u postgres pg_dump -Fc SMSManager | sudo tee /var/backups/SMSManager-$(date +%Y%m%d-%H%M%S).dump > /dev/null
   sudo cp /opt/Ascentic/Relay/Server/appsettings.Production.json /var/backups/appsettings.Production.json.$(date +%Y%m%d-%H%M%S)
   ls -la /var/backups
   ```

3. Run the installer with the domain already in use. Leave out `--connection-string` and `--jwt-key` so the existing settings are kept.

   ```bash
   sudo ./install.sh --archive ./smsmanager-release-v1.9.71.tar.gz --domain <your-domain>
   ```

**When upgrading from an older version, check first:**

- **Before v1.9.56:** Platform Admin sign-in needs working SMTP and a real email address on the account.
- **Before v1.9.62:** Admin sign-ins now use license seats. Make sure each organization has enough seats for its Admins and Agents.
- **Before v1.9.64:** the External SMS API returns `Sent` instead of `Pending` for messages the gateway has accepted.
- **Before v1.9.66:** every user must accept the End User License Agreement at the next sign-in.

## Check the installation

```bash
systemctl status smsmanager
curl -fsS https://<your-domain>/smsmanager/Config/public
```

The second command must show the version you installed. Then open `https://<your-domain>/sms/` and sign in.
