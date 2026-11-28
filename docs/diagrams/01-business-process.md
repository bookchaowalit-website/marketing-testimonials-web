# 01 — Business process (As-Is / To-Be)

marketing-testimonials-web คือเว็บ Next.js ที่ให้ฟรีแลนซ์เก็บคำรับรองลูกค้า (testimonial) เป็นรายการในเบราว์เซอร์ของตัวเอง จัดสถานะ Featured / Review / Archive แล้วคัดลอก HTML ฝังของรายการ Featured ไปวางบนเว็บอื่น ไม่มีบัญชีผู้ใช้และไม่มีฐานข้อมูลฝั่งเซิร์ฟเวอร์ มีเพียง endpoint `/api/mcp` ที่ตอบข้อมูลแอปแบบ stateless

Last reviewed: 2026-11-28 · commit `cfb4b27`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor opens /"] --> LOAD["useStoredState: read localStorage testimonials-v2"]
  LOAD --> VALID{"parseQuotes result"}
  VALID -->|"null: nothing stored, bad JSON, not an array, or only the old Alex sample"| SEED["use SEED: one Sample client in Review"]
  VALID -->|"array, even empty (all rows deleted stays empty)"| KEEP["keep valid rows; drop bad shape, unknown state, duplicate id, legacy Alex sample"]
  SEED --> UI["list with search and filter All / Featured / Review / Archive"]
  KEEP --> UI
  UI --> ADD["add form: createQuote strips invisible chars, author max 80, quote max 600"]
  ADD -->|"blank after cleaning"| ERR["show form error, nothing saved"]
  ADD -->|ok| SAVE["setItem localStorage + notify other tabs via storage event"]
  UI --> EDIT["change state or remove row (Undo window)"]
  EDIT --> SAVE
  SAVE -->|"storage blocked or full"| MEM["keep in memory for this page view only"]
  UI --> EMBED["featuredEmbedHtml: escaped figure markup, Sample client excluded"]
  EMBED --> COPY["Copy embed HTML: navigator.clipboard.writeText"]
  COPY -->|"clipboard blocked"| MSG["show message instead"]
  MCP["POST /api/mcp (edge)"] --> RPC["handleRpc: initialize, ping, tools/list, tools/call get_app_info"]
  RPC -->|"bad JSON"| E1["400 Parse error"]
  RPC -->|"unknown tool or method"| E2["JSON-RPC error"]
  SENTRY["errors only; beforeSend drops request, user, breadcrumbs, extra; strips query and hash"] -.-> UI
```

Sources: `app/page.tsx`, `lib/testimonials.ts`, `lib/use-stored-state.ts`, `app/api/mcp/route.ts`, `lib/mcp.ts`, `lib/sentry.ts`, `instrumentation.ts`, `instrumentation-client.ts`, `lib/site.ts`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด:

- ข้อมูลทั้งหมดอยู่ใน `localStorage` ของเบราว์เซอร์ที่ใช้เท่านั้น ล้าง site data แล้วรายการหาย ไม่ sync ข้ามเบราว์เซอร์หรืออุปกรณ์ (แท็บอื่นของเบราว์เซอร์เดียวกันเห็นการเปลี่ยนแปลงผ่าน `storage` event)
- ตัวอย่างเริ่มต้นเป็น "Sample client" สถานะ Review (ไม่ใช่ quote ของ Alex ที่ `PRODUCT.md` ยังเขียนอยู่) และไม่เข้า embed
- ข้อมูลรายการไม่ออกจากเบราว์เซอร์ ยกเว้นรายงาน error ไป Sentry เมื่อมี `NEXT_PUBLIC_SENTRY_DSN` (`beforeSend` ลบ request, user, breadcrumbs, extra, ตัด query/hash ใน URL และข้อความ error, ไม่ส่ง performance transaction); ค่านี้ตั้งบน Vercel จริงหรือไม่ [ต้องยืนยัน]
- การ deploy: production = cfb4b27 ผ่าน Vercel Git (ตรวจกับ Vercel API 2026-11-28); main HEAD e537b76 นำหน้าเฉพาะ commit ใน docs/ (PRODUCT.md 2026-10-23 ที่ว่า Git link ชี้ repo เก่า ล้าสมัยแล้ว)

## To-Be (docs/UPGRADE-PLAN.md และ PRODUCT.md)

```mermaid
flowchart LR
  V["Visitor opens /"] --> LOAD["useStoredState: read localStorage testimonials-v2"]
  LOAD --> UI["list with search and filter"]
  UI --> ADD["add form with validation"]
  UI --> EDIT["edit quote text in place (P1)"]
  UI --> STATE["change state or remove"]
  ADD --> SAVE["localStorage"]
  EDIT --> SAVE
  STATE --> SAVE
  UI --> EMBED["copy embed HTML of Featured"]
  SMOKE["Playwright smoke: add, re-state, remove (P2)"] -.-> UI
  PUSH["push to main"] --> DEPLOY["Vercel Git deploy (owner action D9 done 2026-11-28)"]
```

Sources: `docs/UPGRADE-PLAN.md` §Backlog, `PRODUCT.md` §Live URL and deploy state

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | quote แก้ข้อความไม่ได้ (เพิ่ม/เปลี่ยนสถานะ/ลบเท่านั้น) → แก้ข้อความในที่เดิม | todo | claude | `docs/UPGRADE-PLAN.md` §Backlog P1 |
| G2 | ไม่มี Playwright smoke test (มี vitest + CI) → smoke add / re-state / remove | todo | claude | `docs/UPGRADE-PLAN.md` §Backlog P2 |
| G3 | push ไป main ไม่ deploy (Vercel Git link ชี้ repo เก่า ตาม PRODUCT.md 2026-10-23) → push = deploy | done | owner | `PRODUCT.md` §Live URL and deploy state, owner action D9; Vercel API 2026-11-28: project `bookchaowalit-testimonials-frontend` Git link → `bookchaowalit-website/marketing-testimonials-web`, production branch `main` |

## Open questions

- `PRODUCT.md` §What works today ข้อ 1 ยังเขียนว่ามี seed quote ของ Alex แต่โค้ดใช้ Sample client (Review) ควรแก้เอกสาร
