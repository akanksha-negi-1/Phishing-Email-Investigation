# Phishing Email Investigation – Sample 3

**Original Email Sample:** [View Sample 3](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-10095.eml)

The email impersonates Halley Investment and claims that the recipient has an outstanding unpaid invoice. It urges the recipient to download the invoice and settle the payment immediately to avoid disruption in service.

## Email Header Analysis

The email header was examined using Google Admin Toolbox Messageheader to review sender information and authentication results.

![email-header.png](evidence/email-header.png)

**1. Mismatch between Display Name and From Address**

The display name is `Halley Investment`, and the From address is `halley-investment@daywork123.co.uk`. The domain `daywork123.co.uk` does not match the name of the organisation being impersonated.

**2. Email Authentication Results**

The email header shows the following authentication results:

- SPF: `pass`
- DKIM: `pass`
- DMARC: `bestguesspass`
- Composite Authentication: `pass`

Although SPF and DKIM authentication checks passed, these results do not establish that the sender is genuinely associated with Halley Investment. The DMARC result is reported as `bestguesspass`, rather than a conventional `pass`.

**3. Spam Confidence Level**

The email has a Microsoft Spam Confidence Level (SCL) of `8` and was delivered to the Junk Email folder.

**4. From Domain Investigation**

The domain `daywork123.co.uk`, used in the From address, was checked using VirusTotal to examine its security reputation.

![from-domain.png](evidence/from-domain.png)

## Email Body Analysis

The email body was decoded using CyberChef. Both the plain-text and HTML versions were examined to identify suspicious content, inconsistencies, and external links.

![email-body-plain.png](evidence/email-body-plain.png)

![email-body-html.png](evidence/email-body-html.png)

**1. Generic Greeting**

The email begins with `Hi ,` without including the recipient's name.

**2. Urgent Payment Demand**

The email claims that a recent invoice remains unpaid and asks the recipient to settle the outstanding balance to avoid disruption in service.

It uses the statement `Please review and settle the outstanding balance immediately.` to create urgency and pressure the recipient into taking action.

**3. Missing Invoice Details**

The email does not provide an invoice amount, invoice number, payment due date, or description of the service associated with the alleged outstanding payment.

**4. No Invoice Attachment**

Despite presenting itself as an invoice reminder, the email does not contain an invoice attachment. Instead, the `Download Invoice` button directs the recipient to an external website to access the alleged invoice.

**5. Suspicious Call-to-Action URL**

The email contains a `Download Invoice` button that directs the recipient to the following URL:

`https://ankofort.com/start.php?invoice_number=phnsMjRM3JeF`

The URL was analysed using VirusTotal.

![invoice-url.png](evidence/invoice-url.png)

**6. Invoice Domain Investigation**

The destination domain `ankofort.com` was separately checked using VirusTotal to examine its security reputation.

![invoice-domain.png](evidence/invoice-domain.png)

## Conclusion

The email is classified as a phishing attempt impersonating Halley Investment. The findings include a From domain that does not match the claimed organisation, a generic greeting, an urgent payment demand, missing invoice details, and the absence of an actual invoice attachment. Instead, the recipient is directed to a suspicious external invoice link.
