<p align="center">
  <img src="https://raw.githubusercontent.com/Yanmai-Education/.github/main/profile/banner.svg" alt="Yanmai Education · 言麦教育" width="100%">
</p>

## About Yanmai Education · 关于言麦教育

Founded in **2021** (`Shanghai Yanmai Education Technology Co., Ltd. · 上海言麦教育科技有限公司`), **Yanmai Education** provides one-to-one online **IB (DP & MYP)** academic tutoring across all six IB subject groups, **IA / IO / EE / TOK** coursework methodology, and structured exam preparation for students across **Hong Kong, Mainland China, Singapore, the UK, North America, and Australia** (alongside A-Level, AP, IGCSE, and SAT).

We maintain this GitHub organization to publish **standalone, verifiable IBDP utilities and bilingual assessment references** — open-source, transparent, offline-ready, and free of paywalls, logins, or advertising trackers.

**言麦教育**成立于 **2021 年**，专注 **IB（DP / MYP）** 六大学科组线上一对一教学、**IA / IO / EE / TOK** 课程论文方法论指导及大考复习规划，服务香港、内地、新加坡、英国、北美及澳洲的国际课程家庭（同时覆盖 A-Level、AP、IGCSE 与 SAT）。本组织用于开源可离线核验的实用工具与双语公开教研参考，无登录墙、无广告追踪。

---

## Open-Source Tools · 开源工具矩阵

### 1. [`ib-exam-schedule`](https://github.com/Yanmai-Education/ib-exam-schedule)

- **Live App:** [yanmai.us/en/ib-exam-schedule](https://www.yanmai.us/en/ib-exam-schedule) · [繁體](https://www.yanmai.us/zh-hk/ib-exam-schedule) · [简体](https://www.yanmai.us/ib-exam-schedule)
- **Coverage:** **May 2027 (146 papers)** and **November 2026 (126 papers)** across IB Groups 1–6
- **Features:** Zone A / B / C local start times (all 9 UTC tiers + all-day mode), subject-group / HL-SL / bilingual search filters, By Subject & By Date views, personal timetable builder with automatic clash detection, **EN / 中文** UI toggle, and 1-click **RFC 5545 `.ics` export** (CRLF, 75-byte UTF-8 folding, 24h & 1h `VALARM` reminders)
- **Standalone CLI (`ib_schedule_ics.py`, Python 3 stdlib only):**

```bash
# List subject IDs and IB exam zones
python3 ib_schedule_ics.py --list-subjects
python3 ib_schedule_ics.py --list-zones

# Export May 2027 HL papers for Zone A (UTC+8) to an RFC 5545 .ics calendar
python3 ib_schedule_ics.py --session may-2027 --subjects english-a,math-aa,physics,economics --zone A8 -o my-ib-exams.ics
```

### 2. [`ib-score-calculator`](https://github.com/Yanmai-Education/ib-score-calculator)

- **Live App:** [yanmai.us/en/ib-score-calculator](https://www.yanmai.us/en/ib-score-calculator) · [繁體](https://www.yanmai.us/zh-hk/ib-score-calculator) · [简体](https://www.yanmai.us/ib-score-calculator)
- **Coverage:** 45-point total calculator supporting **3 HL + 3 SL** and **4 HL + 2 SL** tracks
- **Features:** Optional subject names & bilingual diploma pathway toggle, interactive **5×5 EE × TOK matrix** (0–3 core bonus points + `E` failing condition), CAS & academic misconduct toggles, live green/red checks for **all 9 official IB Diploma awarding conditions** (4 HL best-3 ≥ 12, 2 SL ≥ 5, 3 SL ≥ 9), approximate **HKU / CUHK / HKUST**, **UK (Oxbridge / Russell Group)**, and **US** reference bands, **EN / 繁體中文** UI toggle
- **Standalone CLI (`ib_calculator.py`, Python 3 stdlib only):**

```bash
# Evaluate a 3 HL + 3 SL profile
python3 ib_calculator.py --hl 6,6,5 --sl 6,5,5 --ee A --tok B

# Evaluate a 4 HL + 2 SL profile as JSON
python3 ib_calculator.py --hl 6,5,4,4 --sl 3,2 --ee C --tok C --json
```

### 3. [`university-grade-calculator`](https://github.com/Yanmai-Education/university-grade-calculator)

- **Live App:** [yanmai-education.github.io/university-grade-calculator](https://yanmai-education.github.io/university-grade-calculator/)
- **Coverage:** **3,481 official course assessment profiles** across **5 universities**: **UniMelb** (844), **USYD** (305), **UNSW** (745), **RMIT** (837), and **UCL** (750)
- **Features:** Instant school & course-code fuzzy search with 1-click official weight & hurdle auto-import, `%` and fraction (`18/20`) score inputs, live weighted total converted to each university's official **Letter Grade** (`H1–N`, `HD–FA`, `HD–FL`, `HD–NN`, `1st–Fail` / `Distinction–Fail`) with Hurdle fail override, Final Exam target score reverse calculator, custom syllabus editor, URL deep links (`?school=unsw&course=COMM1140`), and **EN / 中文** toggle
- **Standalone CLI (`grade_engine.py`, Python 3 stdlib only):**

```bash
# Calculate a course total & letter grade or required final exam targets
python3 grade_engine.py --school unimelb --course ECON10004 --scores 82,85,88,
```

---

## Public IB Study & Rubric Guides on `yanmai.us` · 官网公开教研资料

| Resource / 公开资料 | English | 繁體中文 (HK) | 简体中文 |
| --- | --- | --- | --- |
| **IB Exam Schedule Hub (May 2027 & Nov 2026)** | [EN](https://www.yanmai.us/en/ib-exam-schedule) | [繁](https://www.yanmai.us/zh-hk/ib-exam-schedule) | [简](https://www.yanmai.us/ib-exam-schedule) |
| **IB 45-Point Score Calculator & Diploma Rules** | [EN](https://www.yanmai.us/en/ib-score-calculator) | [繁](https://www.yanmai.us/zh-hk/ib-score-calculator) | [简](https://www.yanmai.us/ib-score-calculator) |
| **IB IA & IO Rubric Guides (21 Subjects, Criteria & Worked Examples)** | [EN](https://www.yanmai.us/en/ib-ia) | [繁](https://www.yanmai.us/zh-hk/ib-ia) | [简](https://www.yanmai.us/ib-ia) |
| **Theory of Knowledge (May 2027 TOK Titles & 35 Exhibition Prompts)** | [TOK](https://www.yanmai.us/en/ib-tok) · [35 Prompts](https://www.yanmai.us/en/ib-tok-exhibition-prompts) | [繁](https://www.yanmai.us/zh-hk/ib-tok) | [简](https://www.yanmai.us/ib-tok) |
| **Extended Essay (EE) Structure & Subject Guide** | [EN](https://www.yanmai.us/en/ib-ee) | [繁](https://www.yanmai.us/zh-hk/ib-ee) | [简](https://www.yanmai.us/ib-ee) |
| **IB Terminology Glossary & Editorial Policy** | [Glossary](https://www.yanmai.us/en/glossary) · [Policy](https://www.yanmai.us/en/editorial-policy) | [繁](https://www.yanmai.us/zh-hk/editorial-policy) | [简](https://www.yanmai.us/editorial-policy) |

---

## Engineering & Editorial Standards · 开源与教研准则

- **Zero runtime dependencies:** Vanilla HTML, CSS, JavaScript, and Python 3 standard library only — no build step, no external CDNs.
- **Offline & `file://` compatible:** Download or clone any tool and open `index.html` directly in a browser.
- **Privacy by design:** Zero cookies, zero analytics beacons, zero login walls; personal timetables and grades stay local in your browser.
- **MIT Licensed & verifiable:** All scoring logic and timetable parsers include standard-library `unittest` suites.
- **Editorial review:** Curriculum guides are cross-checked against publicly published IB documentation and reviewed by subject tutors.

> **Disclaimer · 独立声明:** Yanmai Education is an independent educational organization and is **not affiliated with, endorsed by, or sponsored by the International Baccalaureate Organization (IBO)**. *IB*, *IBDP*, *MYP*, and related marks are trademarks of the IBO. Exam timetables and diploma rules are provided for planning reference only — always verify final dates, rooms, start times, and assessment requirements with your school's IB coordinator.

---

## Official Channels · 官方渠道

- **International High School (IB / A-Level / AP) / 国际课程官网:** [https://www.yanmai.us](https://www.yanmai.us) ([EN](https://www.yanmai.us/en/) · [繁體中文](https://www.yanmai.us/zh-hk/) · [简体中文](https://www.yanmai.us/))
- **Yanmai Academy (University Tutoring) / 言麦学院大学课程官网:** [https://yanmaiacademy.com](https://yanmaiacademy.com/) ([澳洲站 `.org`](https://yanmaiacademy.org/) · [英国站 `.uk`](https://yanmaiacademy.uk/) · [北美站 `.us`](https://yanmaiacademy.us/))
- **LinkedIn:** [linkedin.com/company/yanmai-education](https://www.linkedin.com/company/yanmai-education/)
- **Wikidata:** [Q142645726](https://www.wikidata.org/wiki/Q142645726)
- **Email / 联系邮箱:** `lilaoshi@yanmaiedu.cn`
