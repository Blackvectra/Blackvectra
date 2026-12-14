## Matthew Levorson

Security engineer at a managed service provider, specializing in Microsoft 365
and Entra ID security, email authentication, and incident response.

[Portfolio](https://mattlevorson.com) · [LinkedIn](https://linkedin.com/in/matthewlevorson) · [NextLayerSec](https://nextlayersec.io)

### Selected work

- **[Entra passkey readiness assessment](https://github.com/Blackvectra/entra-passkey-readiness)**\
  Read-only PowerShell 7 tool that finds which users still rely on SMS or voice
  MFA and which already have a passkey, ahead of Entra ID retiring
  Microsoft-provided SMS and voice authentication from February 2027. Every
  Graph call is a GET.
- **[Email security on a domain I run](https://github.com/Blackvectra/nextlayersec-email-security)**\
  SPF, DKIM, DMARC at `p=reject`, MTA-STS in enforce mode with TLS-RPT, and
  DNSSEC with DANE, with the published records and validation output.
- **[Hybrid identity lab](https://github.com/Blackvectra/hybrid-identity-lab)**\
  Active Directory to Entra ID through Entra Connect Sync: password hash sync,
  SSPR with writeback, and Seamless SSO, tested from the user side.

Each project has a full write-up on [mattlevorson.com](https://mattlevorson.com),
linked to the evidence in its repository.

### Technical focus

- **Identity:** Entra ID · Conditional Access · Intune
- **Email:** Exchange Online · SPF · DKIM · DMARC · MTA-STS · DNSSEC
- **Detection and response:** Microsoft Defender · Microsoft Sentinel · KQL
- **Automation:** PowerShell · Microsoft Graph
- **Frameworks:** NIST CSF 2.0 · CIS Controls

### Certifications

CompTIA CySA+ · CompTIA PenTest+ · CompTIA Security+ · [Full list](https://mattlevorson.com/certifications/)
