## Matthew Levorson

Security engineer at a managed service provider, securing identity, endpoint,
and email across 35 Microsoft 365 client tenants. I roll out and tune the
controls, investigate detections, and build tooling that verifies what is
actually enforced.

[Portfolio](https://mattlevorson.com) · [LinkedIn](https://www.linkedin.com/in/matthew-l-116776227)

### Selected work

- **[Hybrid identity lab: Active Directory to Microsoft Entra ID](https://github.com/Blackvectra/hybrid-identity-lab)**\
  VMware lab connecting on-premises Active Directory to Entra ID with Entra
  Connect Sync. Tests password hash sync, self-service password reset with
  writeback, and Kerberos Seamless SSO from the user side, with an evidence
  register that separates captured results from operator-confirmed ones.
- **[Email security build on my own domain](https://github.com/Blackvectra/nextlayersec-email-security)**\
  SPF, DKIM, DMARC at `p=reject` with strict alignment, MTA-STS in enforce mode
  with TLS-RPT, and DNSSEC with DANE on Exchange Online, written up as a
  repeatable framework with the records, the PowerShell, and the validation
  output.
- **[Entra SMS and voice retirement and passkey readiness assessment](https://github.com/Blackvectra/entra-passkey-readiness)**\
  Read-only PowerShell 7 assessment that finds which Entra ID users are exposed
  to the retirement of Microsoft-provided SMS and voice authentication, starting
  February 2027, and which already have a passkey. Every Microsoft Graph call is
  a GET.

Each project has a full write-up on [mattlevorson.com](https://mattlevorson.com/projects/),
linked to the evidence in its repository.

### Technical focus

- **Identity:** Entra ID · Conditional Access · MFA and passwordless · Privileged Identity Management
- **Endpoint:** Intune · Microsoft Defender for Endpoint · Attack Surface Reduction
- **Email:** Exchange Online · SPF · DKIM · DMARC · MTA-STS · TLS-RPT · DNSSEC · DANE
- **Detection and response:** Microsoft Defender · Cortex XDR
- **Automation:** PowerShell 7 · Microsoft Graph · Pester
- **Frameworks:** NIST SP 800-53 · CIS Controls · CISA SCuBA · HIPAA Security Rule

### Certifications

[Microsoft SC-900](https://learn.microsoft.com/api/credentials/share/en-us/LevorsonMatthew-4235/8B1E20D7F90F7D4A?sharingId=F7EE74BFABDEEC7B) ·
[CompTIA PenTest+](https://www.credly.com/badges/1a42e7fc-9311-4973-88c8-8d695a88ee65) ·
[CompTIA CySA+](https://www.credly.com/badges/47c5c89d-18aa-41e3-8d9b-02f7a3944119) ·
[CompTIA Security+](https://www.credly.com/badges/71b5d8a6-a3ec-4847-974a-83f28655862e) ·
[Full list](https://mattlevorson.com/certifications/)
