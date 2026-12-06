---
title: "Domain, Hosting, DNS and SSL Setup — ChairLine"
subtitle: "Milestone 2 Project Report"
---

**Student name:** Theophilus Amo  
**Index number:** 2425405029  
**Proposed business:** ChairLine  
**Live website:** [https://thechairline.com](https://thechairline.com)

# Business overview

ChairLine is a mobile-friendly web application for independent barbershops in Accra, Ghana. Customers get a live view of the shop's queue and an estimated service window, and they can take a place in line before travelling. Barbers update the list as each haircut starts and ends, and shop owners pay a monthly subscription.

# Task 1: Domain name selection and registration

## Choosing the domain

The business name is ChairLine, but the plain name is short and widely used. **thechairline.com** keeps the brand name and is easy to say aloud in a barbershop ("the chair line dot com"). The `.com` extension is the one most customers try first.

## Checking availability

The name was searched on GoDaddy's domain search page, which showed **thechairline.com** as available for registration.

## Comparing registrars

| Registrar | .com first-year price | Renewal price | Notes |
|---|---|---|---|
| GoDaddy | ~US$11.99 (promo) | ~US$22.99/yr | Large registrar, easy DNS manager, local payment options |
| Namecheap | ~US$11.28 | ~US$16.98/yr | Free WHOIS privacy included |
| Cloudflare Registrar | ~US$10.44 | ~US$10.44/yr | At-cost pricing; requires Cloudflare DNS |

*Prices are approximate .com prices seen at the time of research and may vary by promotion and currency.*

## Selected registrar

**GoDaddy** was chosen. The first-year price was competitive, the checkout accepted my payment method, and its DNS management screen is straightforward for adding the records the hosting provider needs.

## Evidence of registration

![GoDaddy order confirmation / My Products page showing thechairline.com](screenshots/01-domain-registration.png){width=95%}

# Task 2: Web hosting provisioning and configuration

## Choosing a hosting provider

| Option | Cost | SSL | Fit for a landing page |
|---|---|---|---|
| GoDaddy shared hosting | ~US$6–10/month | Paid or plan-dependent | Works, but costs more than a static page needs |
| AWS S3 + CloudFront | Pay-as-you-go | Free via ACM | Powerful but more set-up for a single page |
| **GitHub Pages (cloud)** | **Free** | **Free (Let's Encrypt)** | **Built for static sites, custom domains and HTTPS** |

**GitHub Pages** was selected. It is a cloud static-hosting service served from GitHub's global CDN, it supports custom domains, and it issues and renews a free SSL certificate automatically. The ChairLine homepage is static HTML, so this matches what the site needs now. When the full web application is built, it can move to a cloud platform such as AWS or Azure.

## Provisioning and configuring the environment

1. Created the GitHub repository `thechairline-site`.
2. Added the homepage file `index.html` and a `CNAME` file containing `thechairline.com`.
3. Enabled GitHub Pages under **Settings → Pages**, publishing from the `main` branch, root folder.
4. Set the custom domain to `thechairline.com`.

![GitHub Pages settings showing the custom domain thechairline.com](screenshots/02-hosting-dashboard.png){width=95%}

# Task 3: DNS configuration

DNS for the domain is managed in GoDaddy (**My Products → thechairline.com → DNS**). GoDaddy's default parking record was replaced with GitHub Pages' records:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | @ | 185.199.108.153 | 600 s |
| A | @ | 185.199.109.153 | 600 s |
| A | @ | 185.199.110.153 | 600 s |
| A | @ | 185.199.111.153 | 600 s |
| CNAME | www | mccamo51.github.io | 1 hour |

The four A records point the root domain at GitHub Pages' servers. The CNAME record sends `www.thechairline.com` to the same site.

![GoDaddy DNS management showing the A and CNAME records](screenshots/03-dns-records.png){width=95%}

## Verifying resolution

The domain was checked with `dig` from the command line:

```
$ dig +short thechairline.com A
185.199.109.153
185.199.110.153
185.199.111.153
185.199.108.153

$ dig +short www.thechairline.com
mccamo51.github.io.
185.199.110.153
185.199.109.153
185.199.111.153
185.199.108.153
```

The domain resolves to GitHub Pages' IP addresses, which confirms that DNS points to the hosting environment.

# Task 4: SSL configuration

GitHub Pages requested a free **Let's Encrypt** certificate for `thechairline.com` once DNS pointed to its servers. **Enforce HTTPS** was then switched on in **Settings → Pages**, so every `http://` request is redirected to `https://`.

Verification from the command line:

```
$ curl -sI http://thechairline.com
HTTP/1.1 301 Moved Permanently
Location: https://thechairline.com/

$ curl -sI https://thechairline.com
HTTP/2 200

$ openssl s_client -connect thechairline.com:443 -servername thechairline.com | openssl x509 -noout -subject -issuer -dates
subject=CN=thechairline.com
issuer=C=US, O=Let's Encrypt, CN=YR1
notBefore=Dec  6 14:21:27 2026 GMT
notAfter=Mar  6 14:21:26 2027 GMT
```

The first request returns a **301** redirect from HTTP to HTTPS. The certificate details show a valid certificate for `thechairline.com` issued by Let's Encrypt.

![GitHub Pages showing "Enforce HTTPS" enabled](screenshots/04-ssl-enforce-https.png){width=95%}

![Browser padlock / certificate viewer showing a valid certificate](screenshots/05-ssl-certificate.png){width=95%}

# Task 5: Homepage

The homepage at [https://thechairline.com](https://thechairline.com) displays the business name (ChairLine), my full name, my index number and a short description of the business idea.

![Live homepage at https://thechairline.com](screenshots/06-live-homepage.png){width=95%}

# Conclusion

The domain **thechairline.com** was registered with GoDaddy and connected to GitHub Pages cloud hosting through A and CNAME records. A free Let's Encrypt certificate secures the site, and HTTP requests redirect to HTTPS. The live homepage confirms that the domain, hosting, DNS and SSL configuration all work.
