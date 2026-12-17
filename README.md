# Phishing Email Investigation

## Overview

This project documents the investigation of phishing email samples to identify suspicious email characteristics, analyse email headers and body content, and extract Indicators of Compromise (IOCs).

The investigations focus on identifying impersonation, deceptive content, suspicious email addresses and domains, and potentially malicious URLs.

## Objectives

- Analyse email headers to identify suspicious email characteristics.
- Examine email content for phishing indicators.
- Investigate suspicious domains and URLs.
- Extract and document Indicators of Compromise (IOCs).
- Understand common techniques used in phishing emails.

## Tools Used

| Tool | Purpose |
|---|---|
| Google Admin Toolbox – Messageheader | Email header analysis |
| CyberChef | Email body decoding and analysis |
| VirusTotal | Domain and URL reputation checks |

## Investigated Samples

| Sample | Impersonated Organisation | Phishing Scenario |
|---|---|---|
| [Sample 1](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-1003.eml) | Mashreq Bank | KYC verification |
| [Sample 2](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-10006.eml) | Facebook | Login alert |
| [Sample 3](https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-10095.eml) | Halley Investment | Outstanding invoice |

## Disclaimer

This project is intended for educational and cybersecurity learning purposes. The investigations are based on publicly available phishing email samples. Findings reflect the information available during analysis and should not be treated as a guarantee of the current reputation or safety of an indicator.

## Data Source

Email samples were obtained from the [Phishing Pot repository](https://github.com/rf-peixoto/phishing_pot).
