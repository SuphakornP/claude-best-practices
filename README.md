# 📘 คู่มือ Best Practices — Claude Code & Claude Cowork (2026)

เอกสารประกอบการเทรนนิ่งสำหรับ **developer** ที่ใช้ Claude Code และ **knowledge worker** ที่ใช้ Claude Cowork

## 🎯 จุดประสงค์

- เป็นแหล่งรวมแนวทางปฏิบัติที่ดี (Best Practices) ในการใช้งาน Claude
- ใช้เป็นสื่อประกอบการสอนและทบทวนภายในทีม
- ครอบคลุมทั้ง Claude Code (สำหรับ dev) และ Claude Cowork (สำหรับงาน knowledge work)

## 🗺️ ภาพรวมเครื่องมือ

```mermaid
graph LR
    A[🧠 Claude models<br/>+ agentic architecture] --> B[💬 Claude Chat]
    A --> C[🧑‍💻 Claude Code]
    A --> D[🧑‍💼 Claude Cowork]

    B --> B1[ร่วมคิดและปรับคำตอบทีละ turn]
    C --> C1[ลงมือใน codebase · Git · terminal]
    D --> D1[มอบหมายงานข้าม files · tools · apps]

    style A fill:#44508F,color:#fff
    style B fill:#5A655D,color:#fff
    style C fill:#0E6B43,color:#fff
    style D fill:#B4690E,color:#fff
```

## 🔄 ตัวอย่าง Workflow ส่งต่องาน

```mermaid
graph TD
    subgraph Ideation
        S1[💬 Brainstorm ใน Chat]
    end

    subgraph Planning
        S2[🧑‍💼 สรุป Requirements ใน Cowork]
    end

    subgraph Implementation
        S3[🧑‍💻 Implement ใน Claude Code]
    end

    subgraph Delivery
        S4[✅ Review & Deploy]
    end

    S1 -->|ส่งต่อ ideas| S2
    S2 -->|ส่งต่อ spec/docs| S3
    S3 -->|PR ready| S4
    S4 -->|feedback| S1
```

แต่ละงานไม่จำเป็นต้องผ่านครบทุกขั้น ให้เริ่มจาก surface ที่ตรงกับที่งานอยู่และวิธีทำงานที่ต้องการ

## 📊 Decision Flow — เลือกเครื่องมือไหนดี?

```mermaid
flowchart TD
    Q1{งานอยู่ใน<br/>codebase/Git/terminal?}
    Q1 -->|ใช่| R1[🧑‍💻 Claude Code]
    Q1 -->|ไม่| Q2{มี clear deliverable/action<br/>และเป็น multi-step, multi-source<br/>หรือข้าม files/tools?}
    Q2 -->|ใช่| R2[🧑‍💼 Claude Cowork]
    Q2 -->|ไม่| R3[💬 Claude Chat]

    style R1 fill:#0E6B43,color:#fff
    style R2 fill:#B4690E,color:#fff
    style R3 fill:#5A655D,color:#fff
```

## 📂 โครงสร้างโปรเจกต์

```
Everything about Claude/
├── README.md                                ← ไฟล์นี้
├── AGENTS.md                                # กฎกติกาสำหรับ AI Agent / ผู้ร่วมพัฒนา
├── index.html                               # Presentation หลัก (GitHub Pages)
├── .gitignore                               # ไฟล์และโฟลเดอร์ที่ไม่ track
├── .github/
│   └── workflows/
│       └── deploy-pages.yml                 # CI/CD deploy to GitHub Pages
└── docs/
    └── changelog.md                         # บันทึกการเปลี่ยนแปลง
```

## 🚀 วิธีใช้งาน

1. เปิดไฟล์ `index.html` ในเบราว์เซอร์ หรือเข้าผ่าน GitHub Pages
2. ใช้ปุ่ม `TH / EN` ด้านบนเพื่อสลับภาษาไทย/อังกฤษ (ระบบจำภาษาที่เลือกไว้ในเบราว์เซอร์)
3. ใช้ปุ่มกรองด้านบนเพื่อเลือกดูเนื้อหาเฉพาะกลุ่ม:
   - 🧑‍💻 **Claude Code** — สำหรับ developer
   - 🧑‍💼 **Claude Cowork** — สำหรับ knowledge worker
   - 🤝 **ใช้ร่วมกัน** — หลักการที่ใช้ได้ทั้งสองฝั่ง

## 📋 เนื้อหาหลัก

```mermaid
mindmap
  root((คู่มือ Claude<br/>Best Practices))
    ภาพรวม
      เปรียบเทียบ 3 เครื่องมือ
      Decision Helper
      Official Decision Framework
    Claude Code
      ติดตั้ง & เริ่มต้น
      Model & Effort<br/>Fable 5 · Opus 4.8 · Sonnet 5 · Haiku 4.5
      CLAUDE.md
      Workflow
      Context Management
      Permissions & Safety
      MCP Servers
      Skills · Hooks · Subagents · Plugins
      Multi-agent
    Claude Cowork
      รู้จัก Cowork
      งานที่เหมาะ
      สั่งงานให้เวิร์ก
      Organization · Global · Project · Folder Instructions
      Model & Effort
      Skills & เอกสาร
      Connectors
      Use Cases
      Scheduled Tasks · Projects · Dispatch
      Safety
    ใช้ร่วมกัน
      ตารางเปรียบเทียบ
      หลัก Prompting
      Quick Start Checklist
```

## 🛠️ เทคโนโลยีที่ใช้

- HTML/CSS/JS แบบ single-file โดยไม่ต้องมี build step หรือ package dependency
- Bilingual UI/content toggle (ไทย/อังกฤษ) ภายในไฟล์เดียว
- โหลด Google Fonts ภายนอก: Bai Jamjuree, IBM Plex Sans Thai, IBM Plex Mono
- Responsive design รองรับทั้ง desktop และ mobile

## 📚 แหล่งอ้างอิงหลัก

- [Choosing between Claude Cowork or Chat](https://claude.com/resources/tutorials/choosing-between-claude-cowork-or-chat)
- [Claude Code documentation](https://code.claude.com/docs/en/overview)
- [Claude Code model configuration](https://code.claude.com/docs/en/model-config)
- [Claude app model, effort, and thinking settings](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings)
- [Claude Code permissions](https://code.claude.com/docs/en/permissions) และ [sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)
- [Set organization instructions](https://support.claude.com/en/articles/14546867-set-organization-instructions)
- [Best practices for getting started with Claude Cowork](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork)
- [Use Claude Cowork safely](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely)
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

## 📅 อัปเดตล่าสุด

กรกฎาคม 2026 — ดูรายละเอียดเพิ่มเติมที่ [changelog](./docs/changelog.md)

## 👤 ผู้จัดทำ

**Suphakorn Palathai (Korn)** — สำหรับใช้ประกอบการเทรนนิ่ง 2026
