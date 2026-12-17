# Phishing Email Investigation – Sample 2

**Original Email Sample:** [View Sample 2](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-10006.eml)

The email impersonates Facebook and claims that someone attempted to log in to the recipient's account from a new device. It asks the recipient to confirm whether the login was legitimate.

## Email Header Analysis

The email header was examined using Google Admin Toolbox Messageheader to review sender information and authentication results.

![email-header.png](evidence/email-header.png)

**1. Empty From Address**

The display name is `Facebook`, but the From field contains an empty email address.

**2. Suspicious Reply-To Address**

The Reply-To address is `solutionteam-recognizd23@hotmail.com`, which does not belong to Facebook's official domain.

**3. Unrelated Return-Path**

The Return-Path contains `bounce@inventorecfety.co.uk`, an unrelated domain that does not match Facebook.

**4. Email Authentication Results**

The email header shows the following authentication results:

- SPF: `none`
- DKIM: `none`
- DMARC: `none`

**5. Sending Domain Investigation**

The domain `inventorecfety.co.uk` was checked using VirusTotal to examine its security reputation.

![sending-domain.png](evidence/sending-domain.png)

## Email Body Analysis

The email body was decoded using CyberChef and examined to identify suspicious content and inconsistencies.

![email-body.png](evidence/email-body.png)

**1. Unexpected Login Alert**

The email claims that someone logged into the recipient's Facebook account from a new device, identified as a Samsung S21, and asks the recipient to verify the login.

**2. Suspicious Email Action Buttons**

The email contains two buttons:

- `Report the user`
- `Yes, me`

Both buttons use `mailto:` links that open an email to `solutionteam-recognizd23@hotmail.com`, rather than directing the recipient to Facebook's official account security process.

**3. Suspicious Unsubscribe Link**

The unsubscribe link in the footer also uses a `mailto:` link associated with the same unrelated Hotmail address.

**4. External Tracking Image**

The email contains a hidden 1×1 tracking image embedded in its HTML. The image is loaded from an external domain, `thebandalisty.com`, rather than a Facebook domain.

The domain `thebandalisty.com` was checked using VirusTotal to examine its security reputation.

![tracking-domain.png](evidence/tracking-domain.png)

The URL `http://thebandalisty.com/track/o36845Apifd18708448SHLH1821750Sga33636mLOQ176` was also checked using VirusTotal.

![tracking-url.png](evidence/tracking-url.png)

## Conclusion

The email is classified as a phishing attempt impersonating Facebook. The strongest indicators are the empty From address, unrelated Reply-To address, and action buttons that direct recipients to an unrelated Hotmail address instead of Facebook's account security process. The external tracking resource also has suspicious reputation indicators.
