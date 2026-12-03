# reta24.co.uk redirect

Serves the bare domain **reta24.co.uk** (and www) outside Cloudflare and forwards every visitor to the same page on **https://shop.reta24.co.uk**.

Why: reta24.co.uk and www are still held by a stale Cloudflare-for-SaaS custom hostname from a taken-down Lovable project, which captures any traffic that reaches Cloudflare for them. Pointing them (DNS only) at GitHub Pages bypasses that. Remove this once the stale hostname is gone and the apex can be a Worker custom domain again.
