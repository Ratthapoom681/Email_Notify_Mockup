# Wazuh Gmail Relay

Wazuh already has a built-in email notification feature. The missing piece for Gmail is SMTP authentication, because Wazuh does not authenticate directly to Gmail. This project runs a Dockerized Postfix relay that accepts mail from Wazuh locally and forwards it to Gmail over port `465`.

## Architecture

`Wazuh manager -> local Docker Postfix relay -> Gmail SMTP:465 -> your team inboxes`

Use this when:

- You want to keep Wazuh's native notification feature
- You want Gmail to be the actual sender
- You need SMTP authentication handled by Docker instead of by Wazuh

## Quick start

1. Copy `.env.example` to `.env`
2. Set your Gmail address and Gmail app password
3. Start the relay:

```powershell
docker compose up -d
```

4. Check container logs:

```powershell
docker compose logs -f
```

The relay binds host `127.0.0.1:25` to container port `587`, so Wazuh can use `127.0.0.1` as its `smtp_server`. The relay itself then forwards outbound mail to Gmail on port `465`.

## Mock SMTP test first

If you want to test the Wazuh Notifications flow without sending any real email, use the mock SMTP server in [docker-compose.mock.yml](C:/Users/ifilm/Downloads/Webhook/docker-compose.mock.yml).

Start it with:

```powershell
docker compose -f docker-compose.mock.yml up -d
```

This starts Mailpit with:

- SMTP on `127.0.0.1:1025`
- Web UI on `http://127.0.0.1:8025`

Then create the SMTP sender in the Wazuh Notifications UI with:

- Sender name: `mock-smtp`
- Email address: `alerts@company.test`
- Host: `127.0.0.1`
- Port: `1025`
- Encryption: `None`

Add your test recipient in the channel, trigger a notification, and then open:

`http://127.0.0.1:8025`

You will see the captured email in the Mailpit web UI instead of it being delivered externally.

After the mock test works, switch the SMTP sender to the real Docker relay on `127.0.0.1:25`.

## Gmail settings

- `RELAYHOST=[smtp.gmail.com]:465`
- `RELAYHOST_USERNAME=your-account@gmail.com`
- `RELAYHOST_PASSWORD=your-16-digit-app-password`
- `ALLOWED_SENDER_DOMAINS=gmail.com`
- `POSTFIX_SMTP_TLS_WRAPPERMODE=yes`

## Wazuh configuration

Add the example in [wazuh/ossec.conf.example.xml](wazuh/ossec.conf.example.xml) to your Wazuh manager `/var/ossec/etc/ossec.conf`.

Important settings:

- `<email_notification>yes</email_notification>` enables Wazuh email notifications
- `<smtp_server>127.0.0.1</smtp_server>` sends mail to the Docker relay on the same host
- Repeat `<email_to>` for each team recipient
- `<email_alert_level>10</email_alert_level>` sets the minimum alert severity
- `<email_alerts>` lets you filter specific groups for team notifications

Example:

```xml
<global>
  <email_notification>yes</email_notification>
  <smtp_server>127.0.0.1</smtp_server>
  <email_from>your-account@gmail.com</email_from>
  <email_to>soc@example.com</email_to>
  <email_to>secops@example.com</email_to>
  <email_maxperhour>100</email_maxperhour>
</global>

<alerts>
  <email_alert_level>10</email_alert_level>
</alerts>

<email_alerts>
  <email_to>soc@example.com</email_to>
  <email_to>secops@example.com</email_to>
  <group>authentication_failed,|syscheck,|windows,</group>
  <do_not_delay/>
</email_alerts>
```

Restart the Wazuh manager after editing `ossec.conf`.

## Notes

- If Wazuh is on another host, change the port binding in [docker-compose.yml](docker-compose.yml) from `127.0.0.1:25:587` to your server IP or `0.0.0.0:25:587`
- If you are testing with Mailpit on another host, change [docker-compose.mock.yml](C:/Users/ifilm/Downloads/Webhook/docker-compose.mock.yml) and use that host's IP instead of `127.0.0.1`
- Gmail usually requires a 16-digit app password for SMTP relays
- `email_from` in Wazuh should match the Gmail account or a sender Gmail accepts
