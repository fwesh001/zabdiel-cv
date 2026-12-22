# zabdiel.cv — remaining DNS + email steps (needs live browser / user)

Built 2026-12-20 night:
- Resume page live at https://www.zabdiel.tech/cv.html (200, verified)
- Vercel project `zabdiel-cv` (prj_z71f1HAWpWurXhcdRiiNIMgUZ6vy), production deployment READY
  (dpl_7jExrRcz6bEF5DcWjr58mWiXMBFs) with index.html + zabdiel-cv.pdf.
  Note: *.vercel.app URL is SSO-protected (team default, all_except_custom_domains);
  custom domain zabdiel.cv is exempt once DNS points to Vercel.
- Domains added in Vercel: zabdiel.cv + www.zabdiel.cv (308 → apex), both verified:true.
- Source commits in fwesh001/My-Portfolio: 74d2bbf (cv.html), df796c9 (PDF link fix).
  New repo creation via GitHub connector was 403, so source lives there for now.

## Blocker: DNS still at ola.cv forwarding
Current: NS ns1.hola.cv / ns2.hola.cv, no MX, https://zabdiel.cv 302 → https://www.zabdiel.tech/
(ola forwarding). Generic subagent cannot operate live browser, so parent must do
ola.cv panel in cloud browser (signed in Google) OR user does it.

### Option A (recommended, enables email): Cloudflare DNS + Email Routing
1. Connect Cloudflare connector: https://agent.meta.ai/connectors/connect/cloudflare
   (status checked 2026-12-20: not_connected) — or sign up cloudflare.com with Google.
2. Add site zabdiel.cv (Free plan). Cloudflare gives 2 nameservers.
3. In ola.cv dashboard → zabdiel.cv → Nameservers: replace ns1/ns2.hola.cv with
   Cloudflare's pair. Remove any forwarding/redirect to zabdiel.tech.
4. In Cloudflare DNS add:
   - A     @    76.76.21.21   (DNS only / grey cloud — Vercel apex)
   - CNAME www  cname.vercel-dns.com (DNS only)
   (Confirm exact values in Vercel project zabdiel-cv → Settings → Domains if it
   shows different records; newer Vercel may show a project-specific CNAME.)
5. Cloudflare → Email → Email Routing → Enable (adds MX + SPF automatically).
   Create address hello@zabdiel.cv → destination zabdielfwesh001@gmail.com.
   Verify destination email link in Gmail, then send test mail to hello@zabdiel.cv.
6. Verify https://zabdiel.cv serves resume (not redirect), PDF downloads.

### Option B (no Cloudflare): ola DNS records + forwarding service
1. ola.cv DNS: remove forwarding; A @ 76.76.21.21, CNAME www cname.vercel-dns.com.
2. Email: ola may offer email forwarding in panel — if yes hello@ → Gmail.
   Else ImprovMX free: sign up, add zabdiel.cv, alias hello → Gmail, add its
   MX (mx1.improvmx.com 10, mx2.improvmx.com 20) + SPF TXT at ola.
   (Verify current ImprovMX values in their dashboard before adding.)

Do NOT publish hello@ as working until a test email arrives in Gmail.
