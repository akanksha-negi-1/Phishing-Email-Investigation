# Phishing Email Investigation – Sample 1

**Original Email Sample:** [View Sample 1](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-1003.eml)

The email impersonates Mashreq Bank and asks the recipient to update their KYC details through a link. It threatens temporary card/account restrictions if the recipient does not complete the verification.

## Email Header Analysis

The email header was examined using Google Admin Toolbox Messageheader to review sender information and authentication results.

![email-header.png](evidence/email-header.png)

**1. Mismatch between Display Name and From Address**

The display name is `MashreqAlert`, but the From address is `postmaster@mg.demo-salon.ru`, which does not belong to the official Mashreq Bank domain.

**2. Mismatch between Sender and From Addresses**

The Sender field contains `postmaster=mg.demo-salon.ru@mail.red-collar.ru`, whereas the visible From address is `postmaster@mg.demo-salon.ru`. This indicates that a different domain is identified as the transmitting sender. The headers do not establish whether this sender was authorised by Mashreq.

**3. Email Authentication Results**

The email header shows the following authentication results:

- SPF: `none`
- DKIM: `fail`
- DMARC: `none`
- Composite Authentication: `fail`

**4. From Domain Investigation**

The domain `mg.demo-salon.ru`, used in the From address, was checked using VirusTotal to examine its security reputation.

![from-domain.png](evidence/from-domain.png)

## Email Body Analysis

The email body was decoded using CyberChef and examined to identify suspicious content and inconsistencies.

![email-body.png](evidence/email-body.png)

**1. Generic Greeting**

The email addresses the recipient as `Dear Customer` instead of using their name.

**2. Threat of Account Restriction**

The email claims that the recipient's Mashreq Bank card/account will be temporarily blocked unless KYC details are updated.

**3. Date Inconsistency**

The email was sent on 16 August 2023 but claims that the card/account will be blocked on 15 August 2023.

**4. Urgent and Threatening Language**

The email warns that transactions will be interrupted if the recipient does not initiate the requested action, creating pressure to respond.

**5. Unusual Wording**

The email contains awkward and repetitive wording, including `below KYC Mandate link below`.

**6. Suspicious Call-to-Action URL**

The email contains an `UPDATE HERE` button that directs the recipient to the following URL:

`https://tiktok.com/link/v2?aid=1180&lang=en&scene=bio_url&target=https://bit.ly/3s9UpOq`

The CTA URL was analysed using VirusTotal.

![cta-url.png](evidence/cta-url.png)

The URL uses TikTok's `/link/v2` endpoint, with a Bitly URL (`https://bit.ly/3s9UpOq`) embedded in its `target` parameter. This structure suggests that the TikTok endpoint is being used to pass the recipient to another URL through its target parameter. The actual final destination cannot be established from the email content alone.

The embedded Bitly URL was also analysed using VirusTotal.

![embedded-url.png](evidence/embedded-url.png)

## Conclusion

The email is classified as a phishing attempt impersonating Mashreq Bank. The findings establish that the message uses a misleading sender identity, account restriction threats, and a suspicious verification link to deceive recipients.
