# Wilton Medical Centre — Demo Homepage

Demo website built to pitch web design services to **Wilton Medical Centre (Dr Murnane's Surgery)**, Wilton, Gortlandroe, Nenagh, Co. Tipperary, E41 KR91.

- **Live demo:** https://wilton-medical-nenagh.vercel.app
- **Status:** UNAPPROVED DEMO — `noindex` meta + `robots.txt Disallow: /` are ON deliberately. Remove both only when the practice approves a real launch.
- **Local preview:** `powershell -ExecutionPolicy Bypass -File serve.ps1` → http://localhost:8083

## Verified facts used (public sources, July 2026)
| Fact | Source |
|---|---|
| Practice name "Wilton Medical Centre" / "Dr Murnane's Surgery" | Golden Pages (Hidden Hearing listing names the venue), irish-pages.ie |
| Address Wilton, Gortlandroe, Nenagh, E41 KR91 | irish-pages.ie |
| Phone 067 33033 | irish-pages.ie, CervicalCheck directory |
| Email murnanedoc@gmail.com | CervicalCheck (HSE) directory |
| Dr Urszula Jezewska practises here; wheelchair access | CervicalCheck (HSE) directory |
| Dr Brenda Murnane practises here | Doctify profile |
| CervicalCheck registered screening location | CervicalCheck (HSE) directory |
| Shannondoc out-of-hours 0818 123 500 | shannondoc.ie (regional service) |

## To confirm with the client before launch
- Full doctor list (other names appear in directories but could not be verified — NOT published)
- Opening hours (none published anywhere — omitted from the demo)
- Exact service list (generic GP services shown, with an on-page "to be confirmed" note)
- GMS/medical-card participation wording
- Real photography (no photos used — none available without permission)
- Preferred practice email (Gmail address is from the public HSE directory)

## Launch checklist
1. Client approves content and supplies corrections/photos.
2. Remove `<meta name="robots" content="noindex, nofollow">` from index.html.
3. Replace robots.txt with one that allows crawling + add sitemap.
4. Point their domain at Vercel; update canonical/og URLs.
