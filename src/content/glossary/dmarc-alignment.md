---
term: DMARC alignment
description: DMARC alignment matches a passing SPF or DKIM domain to the visible From domain. See relaxed vs strict matching and why raw passes can still fail DMARC.
aliases: ["SPF alignment", "DKIM alignment", "identifier alignment"]
related: ["spf", "dkim", "dmarc", "arc"]
---

**DMARC alignment** — *identifier alignment* in [RFC 9989](/rfc/9989/) —
requires the domain authenticated by SPF or DKIM to match the domain in the
visible `From:` address. A raw authentication pass for an unrelated domain
does not satisfy that rule.

- **SPF alignment** compares the `From:` domain with the envelope
  `MAIL FROM` domain. If the reverse path is empty (`MAIL FROM:<>`), SPF uses
  the HELO/EHLO domain to construct that identity. A HELO-only pass does not
  count for DMARC when the reverse path is nonempty.
- **DKIM alignment** compares the `From:` domain with the `d=` signing domain,
  not the selector or the `i=` identity. A message can carry several signatures;
  one that both verifies and aligns is enough for DMARC, even if others fail
  or use unrelated domains.

DMARC passes if **either** SPF or DKIM passes *and* aligns under the applicable
DMARC record. Alignment concerns domains, not the display name or the part
before `@`, and a DMARC pass does not guarantee delivery or a trustworthy message.

## Relaxed vs strict

Set `aspf=` for SPF and `adkim=` for DKIM independently: `r` means relaxed,
`s` means strict, and both default to `r`. Domain comparisons ignore letter case.

For a visible `From:` domain of `yourdomain.com`:

| Authenticated domain | Relaxed (`r`) | Strict (`s`) |
|---|---|---|
| `yourdomain.com` | Aligns | Aligns |
| `mail.yourdomain.com` | Aligns, if both share the organizational domain `yourdomain.com` | Does not align |
| `sender.example` | Does not align | Does not align |

Relaxed alignment compares **organizational domains**, not just text endings.
A subdomain can have its own organizational domain under DMARC's discovery
rules, so sharing a parent name alone does not prove alignment. Strict mode
requires the authenticated domain to match the `From:` domain exactly.

## What breaks alignment in practice

A forged message can pass SPF and DKIM for the attacker's own domain. Your
legitimate mail can have the same mismatch when a provider authenticates under
its domain instead of yours.

- **Bulk senders using their own envelope domain.** An SPF pass for a
  platform's domain does not align with your unrelated `From:` domain. If the
  platform supports it, configure a custom return path that passes SPF, or a
  verifying DKIM signature, using a domain that aligns under your chosen mode.
  Adding the platform to your apex SPF record does not change its envelope domain.
- **Google Workspace signing with a Google domain.** If a signature's `d=`
  ends in `.gappssmtp.com`, that signature does not align with `yourdomain.com`.
  Check a delivered message before generating another key: some setups already
  enable custom signing. [Google Workspace DKIM setup](/dmarc-for/google-workspace/#2-dkim--sign-with-your-domain)
  covers publishing the key and enabling signing for your domain.
- **Microsoft 365 before custom DKIM.** A signature for the tenant's initial
  `<prefix>.onmicrosoft.com` domain does not align with your unrelated custom
  `From:` domain. It can align when `From:` uses the initial tenant domain.
  [Microsoft 365 DKIM setup](/dmarc-for/microsoft-365/#2-dkim--publish-two-cnames-then-enable-signing)
  covers custom-domain signing; test mail outside your organization.
- **Forwarding and mailing lists.** SPF can fail when the forwarding IP is
  unauthorized for the unchanged envelope domain. Rewriting the envelope can
  make SPF pass for the forwarder's domain while losing alignment. DKIM can
  preserve a DMARC pass if a verifying aligned signature survives changes to
  signed content. [ARC](/glossary/arc/) can inform a receiver's local handling;
  it does not create a DMARC pass.

Aggregate reports from participating receivers separate raw results in
`auth_results` from the DMARC SPF and DKIM verdicts in `policy_evaluated`.
Those verdicts require authentication **and** alignment: a `fail` alone does
not tell you which condition failed. Compare the reported authenticated domains
with `header_from` and the reported alignment modes.
[Reading an aggregate report](/guides/how-to-read-a-dmarc-aggregate-report/)
explains the fields; reports do not cover every message or receiver.

Across client domains, [DMARC Analyzer](/) groups reported `From:`, SPF and
DKIM domains by sending source in its [domain view](/docs/domain-detail/#sending-sources).
The source view shows the 15 highest-volume DKIM result groups; use the
original report XML to inspect omitted groups or compare domains within a
specific report row.
