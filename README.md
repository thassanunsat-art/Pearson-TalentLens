# TalentLens: Document Intelligence สำหรับคัดกรองใบสมัครงาน

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thassanunsat-art/Pearson-TalentLens/blob/main/notebooks/TalentLens_Colab.ipynb)

TalentLens อ่าน CV (PDF, Word, ภาพสแกน ทั้งไทยและอังกฤษ) ดึงข้อมูลผู้สมัครออกมาเป็นโครงสร้าง
ให้คะแนนเทียบกับประกาศรับสมัครงาน (JD) **พร้อมประโยคหลักฐานที่ตรวจแล้วว่ามีอยู่ใน CV จริง**
แล้วจัดอันดับให้ฝ่ายบุคคลตัดสิน โดยคนยังเป็นผู้ตัดสินสุดท้ายเสมอ

> งานกลุ่มรายวิชา Document Intelligence · โดเมน: งานสรรหาบุคลากร (HR Recruitment)

| | ลิงก์ |
| --- | --- |
| 🌐 เว็บเดโม | https://talentlens-swu.streamlit.app |
| 🎬 วิดีโอนำเสนอ (YouTube) | https://youtu.be/Iw5fbiAIdXE |
| 📈 ผลการประเมินฉบับเต็ม | [`eval/results/REPORT.md`](eval/results/REPORT.md) |

## สมาชิกกลุ่ม

| ชื่อ | รหัสนิสิต | ส่วนที่นำเสนอ |
| --- | --- | --- |
| นางสาวชนิศา อินทรโชติ | 68199160261 | ปัญหา เป้าหมาย สถาปัตยกรรม และการออกแบบ (สไลด์ 1–8) |
| นางสาวทัสนันทน์ สัตย์ฌุชนม์ | 68199160267 | เดโมแอป และชุดข้อมูล (สไลด์ 9–10) |
| นางสาวอัจฉราภรณ์ พรพัฒนทรัพย์ | 68199160307 | การประเมินผล guardrails ความเป็นธรรม และข้อจำกัด (สไลด์ 11–20) |

## ผลลัพธ์โดยสรุป

ทดสอบกับ CV สมมติ 40 ฉบับ (2 ตำแหน่ง) บนโน้ตบุ๊ก i7 RAM 32 GB ไม่มี GPU

| ตัวชี้วัด | rules | **ocr+rules** | ocr+qwen2.5-3b | TF-IDF (baseline) |
| --- | --- | --- | --- | --- |
| อ่านไฟล์ได้ (จาก 40) | 28 | **40** | 40 | - |
| Skills F1 | 0.88 | **0.85** | 0.93 | - |
| คะแนนรายเกณฑ์ตรงเฉลย | 76% | **76%** | 45% | - |
| หลักฐานพบใน CV ทุกข้อ | 100% | **100%** | 25% | - |
| Spearman ρ (อันดับ) | 0.48 | **0.94** | 0.34 | −0.02 |
| NDCG@5 | 0.91 | **0.99** | 0.64 | 0.66 |
| วินาทีต่อ CV | ~0 | **0.92** | 102 | - |
| คะแนนต่างเมื่อสลับชื่อ/เพศ | 0 | **0** | ≈19 | - |

- **OCR สำคัญที่สุด**: เมื่ออ่านภาพสแกนได้ อันดับตรงเฉลยเพิ่มจาก 0.48 เป็น 0.94
- **โมเดลเล็กแต่งหลักฐาน** ใน 3 ใน 4 ของ CV แต่ขั้นตรวจหลักฐาน (Validate) ตัดคะแนนได้ทั้งหมด ไม่หลุดไปถึง HR
- **TF-IDF จัดอันดับไม่ได้** (ρ −0.02) จึงต้องให้คะแนนตามเกณฑ์ทีละข้อ
- ทุกวิธีที่ทดสอบมีค่าใช้จ่าย 0 บาท · การประเมินใช้ `qwen2.5:3b` เพราะไม่มี GPU ส่วนค่าเริ่มต้นของแอปคือ `qwen2.5:7b`

## ปัญหา

การคัดกรอง CV รอบแรกทำด้วยมือทั้งหมด จึง **ช้า** (อ่านทีละฉบับ รูปแบบไม่เหมือนกัน บางฉบับเป็นภาพสแกน)
**ไม่สม่ำเสมอ** (แต่ละคนใช้เกณฑ์ต่างกัน) **พลาดคนที่เหมาะ** (จับคำตรงตัว เช่น CV เขียน "pandas" แต่ JD เขียน "Python")
**ตรวจย้อนหลังไม่ได้** (ไม่บันทึกเหตุผล) และ **มีอคติ** (เห็นชื่อ เพศ อายุ ก่อนเห็นทักษะ)

## กระบวนการ

```mermaid
flowchart LR
  subgraph asis[ปัจจุบัน: คนทำทุกขั้น]
    A1[รับ CV] --> A2[เปิดอ่านทีละฉบับ] --> A3[จดลง Excel] --> A4[ตัดสินเอง<br/>ไม่บันทึกเหตุผล] --> A5[ส่ง shortlist]
  end
  subgraph tobe[ใหม่: ระบบทำงานซ้ำ คนตัดสินใจ]
    B1[อัปโหลด CV + JD] --> B2[ดึงข้อมูล + ปิดชื่อ] --> B3[ให้คะแนนพร้อมหลักฐาน] --> B4[HR ตรวจ แก้ และตัดสิน] --> B5[ส่งออก shortlist + audit log]
  end
```

## สถาปัตยกรรม

```mermaid
flowchart LR
  CV[ไฟล์ CV<br/>PDF / DOCX / JPG] --> I[1. Ingest<br/>PyMuPDF, python-docx<br/>ภาพสแกน → Tesseract OCR ไทย]
  I --> E[2. Extract<br/>LLM + JSON schema<br/>→ CandidateProfile]
  E --> R[3. Redact<br/>ซ่อนชื่อ เพศ อายุ ติดต่อ สถาบัน]
  JD[ประกาศงาน JD] --> P[JD parser<br/>→ เกณฑ์ must / nice + น้ำหนัก]
  R --> S[4. Score<br/>0 / 50 / 100 ต่อเกณฑ์ + quote]
  P --> S
  S --> V[5. Validate<br/>quote ต้องพบใน CV<br/>วันที่ / อายุ สมเหตุสมผล]
  V --> H[6. HR review<br/>Streamlit]
  H --> X[7. Export<br/>CSV / Excel + SQLite audit log]
```

ขั้น Extract และ Score เลือก "สมอง" ได้ 3 แบบ ส่วนขั้นอื่นใช้ร่วมกัน

| วิธี | อ่านภาพสแกน | เข้าใจคำพ้องความหมาย | ค่าใช้จ่าย |
| --- | --- | --- | --- |
| **Rule-based** (regex + พจนานุกรมทักษะ) | ผ่าน Tesseract OCR | ไม่ได้ | ฟรี |
| **โมเดล open-source** ผ่าน [Ollama](https://ollama.com) (ค่าเริ่มต้น `qwen2.5:7b`) | ผ่าน Tesseract OCR | ได้ | ฟรี (รันบนเครื่องหรือ GPU ฟรีของ Colab) |
| **Claude API** (ไม่บังคับ) | อ่านภาพได้เอง | ได้ | ตามจำนวน token |

หลักการออกแบบที่สำคัญ

- **LLM ตัดสินรายเกณฑ์ ส่วนโค้ดคำนวณคะแนนรวม**: `คะแนนรวม = Σ(น้ำหนัก × คะแนนเกณฑ์) / Σ น้ำหนัก` ได้ผลคงที่และตรวจสอบได้
- **กันโมเดลแต่งข้อมูล (hallucination)**: ทุก quote ถูกตรวจด้วย fuzzy match กับข้อความ CV ถ้าไม่พบ คะแนนเกณฑ์นั้นเป็น 0 และติดธง
- **Blind screening**: โมเดลที่ให้คะแนนเห็นเฉพาะข้อความที่ปิดข้อมูลระบุตัวตนแล้ว
- **รองรับเอกสารไทยจริง**: แปลงปี พ.ศ. แก้สระอำที่แตก (`ํา` → `ำ`) และตรวจ text layer ที่เพี้ยนจากฟอนต์ไทย แล้วส่งเป็นภาพแทน
- **โมเดลในเครื่องถูกบังคับรูปแบบคำตอบ**: ส่ง JSON schema ให้ Ollama (constrained decoding), ตั้ง temperature 0
  และขยาย context เป็น 8192 token เพราะข้อความภาษาไทยใช้ token มาก ถ้าคำตอบไม่ผ่าน schema จะส่งข้อผิดพลาดกลับให้แก้ 1 รอบ

## วิธีรัน

**ง่ายที่สุด: Google Colab (ฟรี)** กดปุ่ม *Open in Colab* ด้านบน เลือก *Runtime → T4 GPU* แล้วรันทีละช่อง
notebook จะติดตั้ง Tesseract, Ollama และโมเดลให้ แล้วรันการประเมินผลทั้ง 3 แนวทาง

**บนเครื่องตัวเอง**

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# OCR ภาษาไทย: Ubuntu `sudo apt install tesseract-ocr tesseract-ocr-tha`
#              Windows: ติดตั้ง Tesseract (UB Mannheim) และเลือกภาษา Thai
# โมเดล open-source: ติดตั้ง Ollama จาก ollama.com แล้ว
ollama pull qwen2.5:7b
streamlit run app.py
```

ถ้าต้องการลอง Claude API ด้วย (ไม่บังคับ) ให้ `cp .env.example .env` แล้วใส่ `ANTHROPIC_API_KEY`

> **Windows:** ถ้า `pip install anthropic` ล้มเหลวเพราะ path ยาวเกิน ให้สร้าง venv ในโฟลเดอร์ที่ path สั้น
> (เช่น `C:\venvs\talentlens`) หรือเปิด Long Paths ใน Windows
> แม้ไม่มีแพ็กเกจ `anthropic` แอปและเทสต์ยังใช้โหมด rule-based และโมเดล open-source ได้ตามปกติ

ในแอป: เลือกตำแหน่งตัวอย่าง (หรือวาง JD เอง) → ปรับเกณฑ์และน้ำหนัก → อัปโหลด CV หรือใช้ CV ตัวอย่าง →
กด **คัดกรอง** → ดูอันดับ หลักฐาน และข้อควรตรวจ → บันทึกการตัดสิน → ดาวน์โหลด CSV/Excel

ตั้งค่าได้ด้วย environment variables: `TALENTLENS_LOCAL_MODEL` (โมเดล Ollama), `OLLAMA_HOST`,
`TALENTLENS_MODEL` / `TALENTLENS_EFFORT` (Claude; ค่าเริ่มต้น `claude-opus-5-5` ที่ effort `medium`
พร้อม server-side fallback เมื่อโมเดลปฏิเสธคำขอ)

**เว็บเดโมออนไลน์** เปิดใช้ได้ทันทีที่ https://talentlens-swu.streamlit.app
(ถ้าไม่มีคนใช้สักพัก แอปจะหลับ กด *Yes, get this app back up* แล้วรอประมาณ 30 วินาที)

วิธี deploy เอง (Streamlit Community Cloud, ฟรี)

1. เข้า [share.streamlit.io](https://share.streamlit.io) แล้วล็อกอินด้วยบัญชี GitHub
2. *Create app* → *Deploy a public app from GitHub* → repo `thassanunsat-art/Pearson-TalentLens`, branch `main`, main file `app.py`
3. *Advanced settings* → Python 3.12 → *Deploy* (ครั้งแรกใช้เวลาติดตั้งราว 3–5 นาที)

`packages.txt` สั่งติดตั้ง Tesseract ภาษาไทยให้ บนคลาวด์ใช้ได้ทั้งโหมด rule-based และ OCR
ส่วนโหมดโมเดล open-source ใช้ไม่ได้ เพราะคลาวด์ไม่มี Ollama
โหมด Claude ใช้ได้ถ้าใส่ `ANTHROPIC_API_KEY = "..."` ใน *Settings → Secrets* (เสียค่าใช้จ่าย ทุกคนที่เปิดลิงก์ใช้ key นี้ได้)
เว็บเดโมเป็นสาธารณะ: ใช้เฉพาะ CV สมมติ และ audit log จะหายเมื่อแอปรีสตาร์ต

## ชุดข้อมูลและการประเมินผล

ทุกอย่างใน `data/` เป็น **ข้อมูลสมมติ** ไม่มี CV ของบุคคลจริง สร้างได้ซ้ำด้วย `python data/generate_synthetic.py`

| | Data Analyst | Accountant |
| --- | --- | --- |
| JD | `data/jd/data_analyst.txt` | `data/jd/accountant.txt` |
| CV | 20 ฉบับ: PDF 10, DOCX 4, ภาพสแกน 6 · ไทย/อังกฤษอย่างละครึ่ง · 3 เลย์เอาต์ | เหมือนกัน |
| เฉลย | `data/ground_truth/*.json` (ข้อมูลส่วนตัว ประสบการณ์ ทักษะ คะแนนรายเกณฑ์) | |
| ทดสอบความเป็นธรรม | `data/cv_counterfactual/` CV เดิมที่สลับชื่อและเพศ 10 คู่ | |

CV ตั้งใจใส่ความยากแบบที่เจอในงานจริง ได้แก่ คำพ้องความหมาย ("pandas" = Python, "BigQuery" = SQL),
ทักษะระดับบางส่วน (เช่น เคยเรียน Python เบื้องต้น, Microsoft Access), งานที่ไม่เกี่ยวข้องกับตำแหน่ง
(หลอกการนับปีประสบการณ์), รูปแบบวันที่หลายแบบ (พ.ศ./ค.ศ., `ก.ค. 2569`, `06/2564`, `Jun 2021`)
และเลย์เอาต์ 2 คอลัมน์

```bash
python eval/run_eval.py                # rules (+ ocr+rules ถ้ามี Tesseract) + TF-IDF
python eval/run_eval.py --mode free    # + โมเดล open-source ผ่าน Ollama (ฟรี; ผลถูก cache ใน eval/cache/)
python eval/run_eval.py --mode llm --model claude-haiku-5-5 --limit 2   # (ไม่บังคับ) Claude API แบบถูกที่สุด
python -m pytest -q                    # unit + integration tests (ไม่เรียกโมเดลจริง)
```

ผลล่าสุดอยู่ใน [`eval/results/REPORT.md`](eval/results/REPORT.md) ตัวชี้วัดหลักได้แก่ ความถูกต้องรายฟิลด์, Skills F1,
คะแนนรายเกณฑ์ตรงเฉลย, Spearman ρ และ NDCG@5 ของอันดับ, สัดส่วนหลักฐานที่พบใน CV, ความต่างของคะแนนเมื่อสลับชื่อ/เพศ,
เวลาและค่า API ต่อ CV

## โครงสร้าง repo

```
app.py                      Streamlit UI
talentlens/
  ingest.py                 อ่านไฟล์ → ข้อความ/ภาพ, แก้ข้อความไทยเพี้ยน
  extract.py                CV → CandidateProfile (LLM หรือ rule-based)
  ocr.py                    Tesseract OCR ไทย+อังกฤษ สำหรับภาพสแกน
  local_llm.py              โมเดล open-source ผ่าน Ollama (ฟรี)
  jd_parser.py              JD → เกณฑ์ must/nice
  redact.py                 blind screening
  score.py                  ให้คะแนนรายเกณฑ์, ตรวจหลักฐาน, คะแนนรวม
  validate.py               กฎความสมเหตุสมผล
  pipeline.py               ต่อทุกขั้นเข้าด้วยกัน
  store.py                  audit log (SQLite) + export
  llm.py, schemas.py, lexicon.py
data/                       JD, CV สมมติ, เฉลย, ตัวสร้างข้อมูล
eval/                       run_eval.py, baseline.py (TF-IDF), results/
notebooks/TalentLens_Colab.ipynb   รันทุกอย่างบน Colab GPU ฟรี
tests/
```

## ข้อจำกัดและจริยธรรม

- ระบบเป็น **เครื่องมือช่วยตัดสินใจ** ไม่ใช่ผู้ตัดสิน ทุกการตัดสินบันทึกชื่อผู้ตรวจและเหตุผล
- ผลประเมินมาจากข้อมูลสมมติที่กลุ่มสร้างเอง CV จริงมีความหลากหลายมากกว่านี้
- การใช้งานจริงต้องแจ้งผู้สมัครว่าใช้ AI ช่วยคัดกรอง กำหนดระยะเวลาเก็บข้อมูล และส่งข้อมูลให้ผู้ให้บริการ API ตาม PDPA
- ห้าม commit CV จริง ไฟล์ `.env` หรือ API key ขึ้น repo
