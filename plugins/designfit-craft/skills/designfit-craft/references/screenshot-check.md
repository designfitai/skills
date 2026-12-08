# Screenshot check

A small Node script that takes a full-page screenshot at phone (375px), tablet (768px) and desktop (1440px) width, and lists elements wider than the screen and text that spills out of its box. It finds broken layouts, not dull ones, so look at the screenshots afterwards and go through review.md.

The skill ships it here as text. To use it, save the code below in the project you are working on as `design-check.mjs`, then:

```sh
npm i -D playwright && npx playwright install chromium
node design-check.mjs http://localhost:3000 [out-dir]
```

It needs Node 18+ and Playwright. It opens only the address you pass it, in a headless browser on your own machine, saves PNGs to a local folder (`design-check/` by default) and prints the problems it finds. It sends nothing anywhere and installs nothing itself. It exits with 2 when it finds problems, 0 when it doesn't.

```js
#!/usr/bin/env node
/**
 * DesignFIT craft: screenshot check.
 *
 *   npm i -D playwright && npx playwright install chromium
 *   node design-check.mjs http://localhost:3000 [out-dir]
 *
 * Takes a full-page screenshot at phone, tablet and desktop width, and reports
 * elements wider than the viewport (sideways scrolling) and text that spills
 * out of its box. Look at the screenshots afterwards: the script finds broken
 * layouts, not dull ones.
 */
import { mkdir } from "node:fs/promises"
import { join } from "node:path"

const url = process.argv[2]
const out = process.argv[3] ?? "design-check"
if (!url) {
  console.error("Usage: node design-check.mjs <url> [out-dir]")
  process.exit(1)
}

let chromium
try {
  ;({ chromium } = await import("playwright"))
} catch {
  console.error("Playwright isn't installed. Run: npm i -D playwright && npx playwright install chromium")
  process.exit(1)
}

const widths = [
  { name: "phone", width: 375, height: 812 },
  { name: "tablet", width: 768, height: 1024 },
  { name: "desktop", width: 1440, height: 900 },
]

await mkdir(out, { recursive: true })
const browser = await chromium.launch()
let problems = 0

for (const vp of widths) {
  const page = await browser.newPage({ viewport: { width: vp.width, height: vp.height } })
  await page.goto(url, { waitUntil: "networkidle" })
  await page.evaluate(() => document.fonts?.ready)
  const file = join(out, `${vp.name}-${vp.width}.png`)
  await page.screenshot({ path: file, fullPage: true })

  const report = await page.evaluate((vw) => {
    const label = (el) => {
      const id = el.id ? `#${el.id}` : ""
      const cls = typeof el.className === "string" && el.className.trim() ? `.${el.className.trim().split(/\s+/).slice(0, 2).join(".")}` : ""
      const text = (el.textContent || "").trim().replace(/\s+/g, " ").slice(0, 40)
      return `${el.tagName.toLowerCase()}${id}${cls}${text ? ` "${text}"` : ""}`
    }
    const wide = []
    const spill = []
    for (const el of document.body.querySelectorAll("*")) {
      const s = getComputedStyle(el)
      if (s.display === "none" || s.visibility === "hidden" || s.position === "fixed") continue
      const r = el.getBoundingClientRect()
      if (r.width === 0 || r.height === 0) continue
      if (r.right > vw + 1 || r.left < -1) wide.push(label(el))
      const hasText = [...el.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim())
      const clipped = s.overflow !== "visible" || s.textOverflow === "ellipsis"
      if (hasText && !clipped && (el.scrollWidth > el.clientWidth + 1 || el.scrollHeight > el.clientHeight + 1) && el.clientWidth > 0)
        spill.push(label(el))
    }
    return { sideways: document.documentElement.scrollWidth > vw, wide: wide.slice(0, 10), spill: spill.slice(0, 10) }
  }, vp.width)

  console.log(`\n${vp.name} (${vp.width}px): ${file}`)
  if (report.sideways) {
    problems++
    console.log("  ✗ The page scrolls sideways.")
  }
  for (const w of report.wide) {
    problems++
    console.log(`  ✗ Wider than the screen: ${w}`)
  }
  for (const s of report.spill) {
    problems++
    console.log(`  ✗ Text spills out of its box: ${s}`)
  }
  if (!report.sideways && !report.wide.length && !report.spill.length) console.log("  ✓ No layout problems found.")
  await page.close()
}

await browser.close()
console.log(`\n${problems ? `${problems} problem(s) found.` : "All clear."} Now open the screenshots and go through references/review.md.`)
process.exit(problems ? 2 : 0)
```
