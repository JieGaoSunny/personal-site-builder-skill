---
name: personal-site-builder
description: Build and deploy a static personal website with grid-based interactive animations. Use when creating portfolio sites, personal landing pages with animated door/card reveals, Azure Blob + Cloudflare Worker deployment, or iterating on single-page sites with live preview workflow. Covers the full lifecycle from design reference → implementation → deployment → iteration.
---

# Personal Site Builder

Build a single-page personal website with interactive grid animation, project showcase, and career highlights. Covers design, implementation, deployment, and the many pitfalls encountered.

## Architecture

```
Static HTML/CSS/JS (single file)
  ↓ upload
Azure Blob Storage ($web container, static website)
  ↓ proxy
Cloudflare Worker (custom domain routing)
  ↓ CDN
Cloudflare (DNS + caching)
```

**Why this stack:**
- Pure static = zero build step, instant iteration
- Azure Blob = free/cheap static hosting with CORS
- CF Worker = necessary because Azure Blob returns 400 when `Host` header doesn't match (can't just CNAME through CF proxy)
- Single HTML file = easiest to iterate, no bundler overhead for small sites

## Workflow

### 1. Design Phase
- Get a reference site (e.g. georgialyu.com) and extract the exact design language
- Scrape source code for CSS patterns, animations, grid math
- Define content: door personas, project cards, career highlights
- Prepare assets: character illustrations (crop to square JPEG 400×400), product screenshots

### 2. Implementation Loop
```
Edit local HTML → az storage blob upload → refresh browser → screenshot verify → repeat
```

**Key command (deploy):**
```powershell
az storage blob upload --account-name <account> --container-name '$web' --name "page.html" --file "local.html" --overwrite --content-type "text/html" --content-cache-control "no-cache" --auth-mode key
```

### 3. Screenshot Verification
After every deploy, self-verify by:
1. Navigate browser to URL with `?v=N` cache buster
2. Force all animations: `document.querySelectorAll('.fade-in').forEach(el => el.classList.add('visible'))`
3. Take full-page screenshot
4. Scroll to each section and verify

## Pitfalls & Lessons (Ordered by Pain)

### 🔴 Cloudflare CDN Cache (HIGH PAIN)
**Problem:** Updated images on Azure Blob, but CF serves stale cached versions indefinitely.
**Symptom:** BabbleBee screenshot showed old empty page instead of new bookshelf image.
**Fix:** Append `?v=<timestamp>` to ALL image URLs in HTML. Update the version on every deploy.
**Why purge doesn't work:** DNS-only CF API tokens lack cache purge permission. Need a separate token with Zone Cache Purge permission.
**Lesson:** Always use versioned URLs for assets behind CF proxy from day one.

### 🔴 Azure Blob 400 Error with Custom Domain (HIGH PAIN)
**Problem:** CNAME `custom.domain → storage.z13.web.core.windows.net` through CF proxy returns 400.
**Root cause:** CF sends `Host: custom.domain` header, Azure Blob expects its own hostname.
**Fix:** Must use a Cloudflare Worker to rewrite the request with correct Host/Origin headers.
**Worker format:** Use Service Worker syntax (`addEventListener('fetch'…)`), NOT ES modules (`export default`). ES modules didn't work in CF editor.

### 🔴 CSS 3D Door Animation Z-Index Hell (HIGH PAIN)
**Problem:** Door opens (rotateY) but character image behind door is invisible.
**Root cause:** `cell-fill` (the door surface) has z-index:3, blocks `cell-img` (z-index:1) even when rotated.
**Failed attempts:**
- `transform-style: preserve-3d` + `perspective` on parent → didn't work
- Animating z-index → unreliable
**Working solution:** Use CSS transition (not animation), rotate `cell-fill` to -85deg, set `overflow:visible` on the cell. The nearly-flat rotated door naturally reveals content behind it.

### 🟡 IntersectionObserver Not Triggering (MEDIUM)
**Problem:** First two project cards stay invisible (opacity:0) — fade-in never fires.
**Root cause:** `threshold:0.12` + `rootMargin:'0px 0px -40px 0px'` too strict. Cards were already partially visible on load but observer only fires on intersection *changes*.
**Fix:** Use `threshold:0.05` + `rootMargin:'200px 0px 0px 0px'` (generous top margin).

### 🟡 Bubble Positioning for Edge Cells (MEDIUM)
**Problem:** Door 9 (rightmost column) bubble extends right, gets clipped by viewport.
**Fix:** Detect edge doors and flip bubble direction: `bubble.style.left='auto'; bubble.style.right='96px'`.
**Also:** `grid-wrap` must have `overflow:visible` not `overflow-x:auto`, or bubbles get clipped.

### 🟡 Inline Style vs CSS Class Priority (MEDIUM)
**Problem:** Door bubble shows briefly then disappears. CSS `.cell.open .bubble{opacity:1}` should keep it visible, but JavaScript setTimeout sets inline `style="opacity:0"` which overrides.
**Fix:** For the last door, skip the fade-out timeout entirely so its bubble persists.

### 🟡 Screenshot Resolution (MEDIUM)
**Problem:** Product screenshots look blurry on the site.
**Root cause:** Screenshots taken at small browser viewport (e.g. 430px width) → low resolution when displayed larger.
**Fix:** Set browser viewport to 1440×900 before taking screenshots.

### 🟢 JavaScript Syntax Errors Break Silently (LOW but sneaky)
**Problem:** Grid doesn't render, no errors in console.
**Root cause:** Duplicate function body from incomplete edit — leftover old code after refactoring causes syntax error. The entire `<script>` block fails to parse, so `buildGrid()` is never defined.
**Fix:** After any JS refactor, validate with `node -e "new Function(scriptContent)"` before deploying.

### 🟢 Encoding Issues (LOW)
**Problem:** Chinese characters in project names show as garbled text (播客精读 → ????).
**Root cause:** PowerShell string replacement can corrupt UTF-8 if file encoding isn't handled correctly.
**Fix:** Always use `-Encoding UTF8` when writing files in PowerShell.

### 🟢 CF Worker Custom Domain Setup (LOW)
**Problem:** Can't bind custom domain via API if a DNS CNAME record already exists for that hostname.
**Fix:** Delete the existing DNS record first, then add Custom Domain in CF Dashboard (Workers → Settings → Custom Domains).

## Grid Layout Reference

### Desktop: 7×4 (28 cells = calendar month metaphor)
- 8 doors in main grid + 1 in extra row (5th row)
- Door positions specified as `[gridIndex, doorArrayIndex]` pairs
- Extra row: `grid-template-columns: repeat(7, 104px)`, rendered separately

### Mobile: 4×7
- Transpose grid columns/rows
- Extra row hidden (`display:none`)
- Reduce cell gap, font sizes, bubble size

### Animation Timing
- Door open: 1.2s cubic-bezier
- Sequential interval: 1.8s between doors
- Bubble visible: 8s then fade (except last door)
- Extension reveal: `1200 + totalDoors * 1800 + 800` ms after page load

## Project Card Structure

```html
<div class="project-card">
  <div class="project-img-wrap">
    <div class="project-img-bg project-img-default" style="background-image:url('screenshot.jpg?v=TS')"></div>
    <div class="project-img-bg project-img-hover" style="background-image:url('screenshot-2.jpg?v=TS')"></div>
  </div>
  <h3 class="project-name">English Name 中文名</h3>
  <p class="project-desc">One-line description</p>
  <div class="project-tech"><span>Tag1</span><span>Tag2</span></div>
</div>
```

**Hover effect:** Two absolutely-positioned background layers. Default at opacity:1, hover at opacity:0. On hover: swap opacities with 0.45s ease transition + subtle scale(1.04).

## Deployment Checklist

1. `az storage blob upload` the HTML file to `$web` container
2. Upload all new/changed images to `$web/public/screenshots/` with `--content-cache-control "no-cache, max-age=0"`
3. Update `?v=<timestamp>` in HTML for changed image URLs
4. Verify in browser with `?v=N` cache buster
5. If using CF Worker for routing: update worker code in CF Dashboard Quick Edit
6. For new custom domains: delete existing DNS record → add Custom Domain in Worker settings
