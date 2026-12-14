## Matthew Levorson

Security engineer at a managed service provider, focused on Microsoft 365 and
Entra ID security, email authentication, and incident response. I also run
[NextLayerSec](https://nextlayersec.io), which assesses Microsoft 365 and email
security for small and mid-sized organizations.

[Project write-ups](https://mattlevorson.com) · [LinkedIn](https://linkedin.com/in/matthewlevorson)

### Selected work

- **[Entra passkey readiness assessment](https://github.com/Blackvectra/entra-passkey-readiness)**\
  Read-only PowerShell 7 assessment of which users depend on Microsoft-provided
  SMS and voice MFA, which Entra ID retires from February 2027, and which already
  have a passkey. Every Graph call is a GET.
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
