---
title: Send your site's email through Mailjet
tags: email, mailjet, mail provider, smtp, sending, deliverability
page: admin/settings/mailjet
---

**Mailjet** sends your site's email, such as order confirmations and sign-in codes, through Mailjet's service instead of SMTP. It is useful where your hosting blocks outbound SMTP.

## Set it up

1. In your Mailjet account, get the details below.
2. Open **Mailjet Settings** and enter your **API Key** and **Secret Key**.
3. Press **Save Settings**.
4. Open the **Email** settings page and choose **Mailjet** as the **Provider**. The **From Address** and the **Send test email to** button are on that page.

Mailjet only sends from a verified sender or domain, so the From address must be verified in your Mailjet account.

Use **Run diagnostics** on the Email settings page if mail does not arrive.
