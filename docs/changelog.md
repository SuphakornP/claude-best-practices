# Changelog

All notable changes to this project will be documented in this file.

## [1.4.0] - 2026-07-12

### Changed

- แทนที่กราฟ AI adoption ด้านบนด้วย official decision framework สำหรับเลือก Chat, Cowork และ Claude Code ตามรูปแบบและที่อยู่ของงาน ทั้งภาษาไทยและอังกฤษ
- อัปเดต Claude Code ให้ตรงเอกสารปัจจุบัน: Node.js 22+ สำหรับ npm, ช่องทาง authentication, model/effort compatibility, CLAUDE.md loading, Auto mode, sandbox, plugins, bare mode และ scheduling
- อัปเดต Cowork เรื่อง Organization/Global/Project/Folder instructions, local/remote file bridge, built-in document skills, plugin installation ผ่าน UI, Scheduled tasks, Dispatch requirements และขอบเขต permissions/network
- ปรับหลัก prompting เป็น 3–5 examples, ใช้ XML เพื่อจัดโครงสร้าง และใช้ general reasoning guidance พร้อม verification แทนการสั่ง step-by-step แบบครอบจักรวาล
- ขยายแหล่งอ้างอิงทางการใน presentation และ README ให้ครอบคลุม decision guidance, models, setup, permissions, safety, automation, plugins, skills และ prompting

### Fixed

- แก้ตัวอย่าง Hook ให้รับ path จาก JSON บน stdin และแก้ Skill argument จาก placeholder ที่ไม่รองรับเป็น `$0`
- แก้การจับคู่ Haiku 4.5 กับ Effort, คำอธิบาย filesystem access และข้อความที่ระบุว่า Claude Code ต้องพึ่ง cron/CI ภายนอก
- ระบุ path anchoring และขอบเขต Read/Edit deny rules ให้ชัดว่าครอบ recognized Bash file commands แต่ไม่ครอบ arbitrary subprocesses และต้องใช้ sandbox สำหรับ OS-level enforcement
- แก้ Organization instructions ให้ครอบคลุม Team และ Enterprise พร้อมระบุ precedence เหนือ individual instructions เมื่อข้อความขัดกัน

### Removed

- ลบ third-party adoption/market-share charts และข้อความสถิติที่ไม่จำเป็นจาก hero, presentation และ footer

## [1.3.0] - 2026-07-12

### Changed

- อัปเดต model lineup จาก official Anthropic documentation เป็น Fable 5, Opus 4.8, Sonnet 5 และ Haiku 4.5 พร้อมแก้ Claude Code aliases, account defaults, effort levels, adaptive reasoning, context window และคำแนะนำเลือก model ทั้งภาษาไทย/อังกฤษ
- เปลี่ยนหัวข้อ `brain.md` เป็น native Claude Cowork Instructions ครอบคลุม Global, Project และ Folder instructions พร้อมแยก repeatable workflow ไปใช้ Skill ตามคำแนะนำทางการ
- อัปเดตข้อมูล Cowork ให้ตรงสถานะปัจจุบัน: รองรับ desktop/web/mobile, ใช้ permission modes แบบ Manual/Auto/Skip และ Scheduled tasks รันแบบ remote โดยไม่ต้องเปิดเครื่องค้างไว้ ยกเว้น workflow ที่ต้องใช้ local resources ผ่าน Claude Desktop
- เพิ่มลิงก์อ้างอิงตรงไปยัง Models overview, Claude Code model configuration, Cowork setup/customization และ safety guide พร้อมอัปเดตวันที่ตรวจสอบเป็นกรกฎาคม 2026

### Removed

- ลบคำแนะนำให้สร้าง `brain.md`, ข้อมูล Sonnet 4.6 ในฐานะรุ่นปัจจุบัน, การนำเสนอชื่อ permission modes เดิมเป็นตัวเลือกปัจจุบัน และข้อความที่ระบุว่า Cowork ทั้งผลิตภัณฑ์ยังเป็น research preview

## [1.2.1] - 2026-06-14

### Added

- เพิ่ม GitHub logo/link ใน footer ของ presentation ทั้งภาษาไทยและภาษาอังกฤษ เชื่อมกลับไปยัง `SuphakornP/claude-best-practices`

## [1.2.0] - 2026-06-14

### Added

- เพิ่ม English mode สำหรับ presentation หลักใน `index.html` ครอบคลุม sidebar, hero, controls, quiz, sections, footer, metadata และข้อความ interactive
- เพิ่ม language toggle `TH / EN` บน sticky topbar พร้อมจำภาษาที่ผู้ใช้เลือกไว้ใน `localStorage`

### Changed

- ปรับ topbar ให้รองรับทั้ง reading-mode filter และ language toggle โดยยังคง responsive layout บน desktop/mobile
- ปรับ JavaScript interaction เป็น event delegation เพื่อให้ filter, quiz, copy buttons, tabs, before/after toggles, checklist progress, scrollspy, mobile nav และ back-to-top ยังทำงานหลังสลับภาษา
- อัปเดต README ส่วนวิธีใช้งานและเทคโนโลยีที่ใช้ให้สะท้อน bilingual presentation

## [1.1.0] - 2026-06-10

### Fixed

- แก้บั๊ก CSS grid blowout บน mobile/tablet — เดิม `.app` ใช้ `grid-template-columns:1fr` (min-width:auto) ทำให้คอลัมน์เนื้อหากว้าง ~751px แล้วถูก `overflow-x:hidden` ตัดด้านขวาทิ้ง (เนื้อหาครึ่งขวาหายไป) เปลี่ยนเป็น `minmax(0,1fr)` ให้ตรงกับ desktop
- แก้แถบ "โหมดการอ่าน" (filter) กดแล้วเหมือนใช้ไม่ได้ — สาเหตุจริงคือ `overflow-x:hidden` บน `html`/`body`/`.app` ทำให้ `overflow-y` ถูกคำนวณเป็น auto และทำลาย `position:sticky` แถบจึงเลื่อนหายตอน scroll เปลี่ยนเป็น `overflow-x:clip` (กันล้นแนวนอนได้เหมือนเดิมแต่ไม่สร้าง scroll container) แถบ filter กลับมา sticky และกดได้ทุกตำแหน่ง

### Added

- กดปุ่มโหมดการอ่านแล้วเลื่อนไปยัง section แรกของโหมดนั้นอัตโนมัติ (Code → ติดตั้ง, Cowork → รู้จัก Cowork, ใช้ร่วมกัน → ตารางเปรียบเทียบ, ทั้งหมด → กลับขึ้นบนสุด) รองรับ `prefers-reduced-motion`

### Changed

- ปรับเมนูสารบัญบนมือถือ/แท็บเล็ตจาก "แถบเลื่อนแนวนอน 28 รายการแบบไม่มีกลุ่ม" เป็น dropdown แบบยุบ/ขยายได้ (ปุ่ม "📘 เมนูเนื้อหา") พร้อมแสดง group label (Dev / Cowork / ใช้ร่วมกัน) ครบ
- ขยาย tap target ให้ได้มาตรฐาน touch: nav links ≥44px, ปุ่ม filter/quiz/tabs ≥40px, ปุ่ม copy/before-after ≥32–36px บนอุปกรณ์สัมผัส
- บนมือถือคงแถบ filter ให้ sticky (เป็นตัวควบคุมหลัก) และให้ nav rail เป็น static เพื่อให้มี sticky element เดียว ไม่ทับกัน

## [1.0.2] - 2026-06-10

### Changed

- ปรับปรุง responsive design สำหรับ mobile (breakpoint 600px)
- ลด font size, padding, margin ให้อ่านง่ายบนหน้าจอเล็ก
- Terminal blocks และ tables ขยายเต็มจอบน mobile
- ซ่อน label "โหมดการอ่าน" บน mobile ให้ปุ่มกรองเต็มพื้นที่

## [1.0.1] - 2026-06-10

### Added

- เพิ่ม GitHub Actions workflow สำหรับ CI/CD deploy to GitHub Pages
- ใช้ `actions/deploy-pages@v4` แทน legacy build

### Changed

- เปลี่ยน Pages build_type จาก legacy เป็น workflow

## [1.0.0] - 2026-06-10

### Added

- สร้าง presentation คู่มือการใช้งาน Claude เบื้องต้น (Initial release)
- เนื้อหาครอบคลุมการใช้งาน Claude สำหรับผู้เริ่มต้น
- แนวทางปฏิบัติที่ดีในการทำงานร่วมกับ Claude Code
- เพิ่ม `AGENTS.md` — กฎกติกาการจัดการเอกสารสำหรับ AI Agent และผู้ร่วมพัฒนา
- เพิ่ม `README.md` พร้อม Mermaid charts สำหรับ visualization
- เพิ่ม `.gitignore`
- Publish to GitHub Pages ที่ `suphakornp.github.io/claude-best-practices`
