<!--
  README.md ที่ root ของ repo ทีม T18 · ENGSE601 · เขียนตามแม่แบบ ฉบับ 1.0
  คงเลขหัวข้อ ## 1 ถึง ## 5 ไว้
-->

# VR Ranad Ek (การพัฒนาสื่อการสอนวิชาดนตรีไทยโดยใช้ระบบจำลองเสมือน: ระนาดเอก)

**Development of Thai Music Instructional Media Using a Virtual Reality System (Ranad Ek)**

แอป VR บน Meta Quest 2 ที่ช่วยให้ผู้เริ่มเรียนฝึกตีระนาดเอกเสมือน 21 ลูกและได้คะแนนตามเกณฑ์ที่ใช้ประเมินในการเรียนจริง

## 1. ภาพรวมโครงงาน

- รหัสทีม ENGSE601: T18
- ระบบทำอะไร: ผู้เรียนสวมแว่น Meta Quest 2 แล้วตีระนาดเอกเสมือน 21 ลูกด้วยตัวควบคุมหรือมือเปล่า มีบทเรียนฝึกพื้นฐาน 8 บท โหมดฝึกมีสีนำทางที่ลูกที่ต้องตี โหมดทดสอบไม่มีสีนำทาง ระบบให้คะแนนเต็ม 100 จากความถูกต้องของลูกและมือ (ร้อยละ 60) และความตรงจังหวะ (ร้อยละ 40) ผ่านเมื่อได้ตั้งแต่ 70 คะแนน
- ผู้ใช้หลัก: ผู้เริ่มเรียนระนาดเอก และผู้ดูแลระบบ
- หน่วยงานหรือผู้ใช้จริงที่ร่วมโครงงาน: วิทยาลัยนาฏศิลป์ (เกณฑ์การให้คะแนนและเนื้อหาแบบฝึก) ผู้เริ่มเรียนและผู้สอนดนตรีไทยจะเป็นผู้ทดลองใช้ในการทดสอบกับผู้ใช้ (UAT)
- สถานะตอนนี้: ยังไม่มี Sprint อย่างเป็นทางการ ทำเสร็จแล้วคือต้นแบบระนาดเอกเสมือน 21 ลูกที่ตีด้วยมือได้ และเมนูบทเรียน ระบบคะแนนและโหมดทดสอบอยู่ระหว่างพัฒนา เอกสาร SRS ฉบับ 1.0 และ V&V Strategy ฉบับ 1.0 ส่งแล้ว
- ระบบที่ deploy แล้ว: ยังไม่มี

## 2. ทีมและหน้าที่

| สมาชิก | GitHub | บทบาทในโครงงาน | ฟีเจอร์หรือโมดูลที่รับผิดชอบ | งาน V&V ที่รับผิดชอบ |
|---|---|---|---|---|
| วีราวัชร์ สุประดิษฐ์พงศ์ | @Veerawat2005 | หัวหน้าทีม โมเดล 3 มิติ สถาปัตยกรรม | F-01 บัญชีและสิทธิ์ · F-03 ตรวจจับการตี · F-04 สัญญาณภาพ · F-05 คะแนน · F-08 จัดการระบบ | unit test และ integration test ของการตรวจจับและการให้คะแนน system test เฟรมเรต |
| ชยานันท์ เพชรรักษ์ | @(เติมบัญชี GitHub) | เสียง บทเรียน โหมดทดสอบ | F-02 โหมดและบทเรียน · F-03 เสียงลูกระนาด · F-06 โหมดทดสอบ · F-07 ประวัติ | ตรวจเนื้อหาและเสียง system test รายบท UAT |

- อาจารย์ที่ปรึกษาโครงงาน: นายนุรักษ์ ไชยศรี

## 3. เทคโนโลยีและการรันระบบ

- ภาษา เฟรมเวิร์ก และฐานข้อมูล: C# บน Unity 6 (Universal Render Pipeline) ใช้ XR Interaction Toolkit, XR Hands และ OpenXR ส่วนบริการบนคลาวด์ (บัญชีผู้ใช้ และคะแนนที่ส่งขึ้นคลาวด์) ปิด TBD-09 ใน SRS 1.2 แล้ว ออกแบบไว้ใน SDD 1.0 เป็น ASP.NET Core 8 กับ PostgreSQL 16 (ข้อเสนอ รอทีมยืนยัน) ยังไม่ได้สร้าง
- บริการภายนอกที่ระบบใช้: ไม่มี (การแชร์ไป LINE ยังไม่ออกแบบ ระดับ C รอ TBD-04)
- สิ่งที่ต้องติดตั้งก่อน: Unity Hub และ Unity 6 ตามเวอร์ชันในไฟล์ `ProjectSettings/ProjectVersion.txt` พร้อมโมดูล Android Build Support, Git และ Git LFS (ถ้า repo มีไฟล์ขนาดใหญ่) และแว่น Meta Quest 2

ติดตั้งและรันบนเครื่องตัวเอง

```bash
git clone https://github.com/Veerawat2005/Development-of-Thai-Music-Instructional-Media-Using-a-Virtual-Reality-System-Ranad-Ek-.git
cd Development-of-Thai-Music-Instructional-Media-Using-a-Virtual-Reality-System-Ranad-Ek-
git lfs install   # ถ้ามีไฟล์ขนาดใหญ่
# เปิด Unity Hub > Add > เลือกโฟลเดอร์นี้ > เปิดฉากหลักใน Assets/Scenes/
# เปิดครั้งแรกจะช้า เพราะ Unity สร้างโฟลเดอร์ Library ใหม่
# ต่อ Quest 2 ด้วย USB หรือ Air Link เปิด Quest Link แล้วกด Play
# ติดตั้งลงแว่น: File > Build Settings > Android > Build And Run
```

รันชุดทดสอบ: ยังไม่มี (วางแผนใช้ Unity Test Framework ตาม `docs/vv/02-vv-strategy.md`)

<!-- ค่าลับ เช่น รหัสผ่าน token API key เก็บในไฟล์ที่ไม่ commit -->

## 4. เอกสารของโครงงาน

| เอกสาร | ไฟล์ใน repo | ฉบับหรือสถานะ |
|---|---|---|
| แบบเสนอโครงงาน | [docs/srs/proposal.pdf](docs/srs/proposal.pdf) | ลงนามแล้ว (ENGSE211) |
| SRS และ RTM | [docs/srs/SRS-T18.pdf](docs/srs/SRS-T18.pdf) · [.docx](docs/srs/SRS-T18.docx) | 1.2 (tag srs-v1.2) |
| เอกสารออกแบบ (SDD) และ API | [docs/design/SDD-T18.pdf](docs/design/SDD-T18.pdf) · [.docx](docs/design/SDD-T18.docx) · [openapi.yaml](docs/design/openapi.yaml) | 1.0 (tag sdd-v1.0) |
| V&V Profile | [docs/vv/00-vv-profile.md](docs/vv/00-vv-profile.md) | ส่งแล้ว (ครั้งที่ 1) |
| V&V Strategy | [docs/vv/02-vv-strategy.md](docs/vv/02-vv-strategy.md) | 1.0 (8 ธ.ค. 2569) |
| แผนทดสอบหลัก (MTP) และทะเบียนความเสี่ยง | [docs/vv/cp2/](docs/vv/cp2/) | 1.0 (CP2) |
| จุดตรวจ CP1–CP5 | [docs/vv/](docs/vv/) | CP2 ส่งแล้ว · CP3 กำหนด 17 ม.ค. 2570 |

## 5. การทำงานร่วมกันและการแจ้งข้อบกพร่อง

- branch หลัก: `main`
- วิธีรวมโค้ด: ทำใน branch แยก เปิด pull request ให้เพื่อนรีวิวก่อน merge (ส่วน F-03 และ F-05 ตรวจการตั้งค่า XR rig และค่าขอบเวลาเป็นพิเศษ)
- CI ที่รันทุก pull request: [`.github/workflows/lint.yml`](.github/workflows/lint.yml) ตรวจรูปแบบโค้ด C# ด้วย `dotnet format` และตรวจเอกสาร Markdown ด้วย `markdownlint-cli2`
- แจ้งข้อบกพร่อง: เปิด issue ติดป้าย `type:defect` กับป้ายความรุนแรงหนึ่งป้าย `severity:critical`, `severity:major` หรือ `severity:minor`
- รุ่นของเอกสาร: ใช้ git tag เช่น `srs-v1.0`, `srs-v1.2`, `sdd-v1.0`

### กติกาการรวมโค้ดของทีม (ใช้ทุก Sprint)

ทีมยังไม่เปิด branch protection จึงใช้กติกานี้แทน ทุกคนในทีมต้องทำตามเหมือนกัน

1. ห้าม push ตรงเข้า `main` ทำงานใน branch แยก ตั้งชื่อ `feat/ชื่อสั้น`, `fix/ชื่อสั้น`, `docs/ชื่อสั้น` หรือ `chore/ชื่อสั้น`
2. เปิด pull request เข้า `main` โดยกรอกตามแม่แบบ [`.github/pull_request_template.md`](.github/pull_request_template.md) ระบุเลขข้อกำหนด (เช่น FR-05.04) หรือ issue ที่เกี่ยวข้อง
3. ต้องมีเพื่อนในทีมรีวิวอย่างน้อย 1 คน และผู้รีวิวกด Approve ก่อน merge ผู้เขียนไม่ approve หรือ merge pull request ของตัวเองก่อนมี Approve
4. workflow `Lint` ต้องผ่าน (เครื่องหมายถูกสีเขียว) ก่อน merge ถ้าไม่ผ่านให้แก้ใน branch เดิมแล้ว push ซ้ำ
5. ผู้รีวิวดูอย่างน้อย: ตรงกับข้อกำหนดใน SRS หรือไม่ มีไฟล์ที่ไม่ควรอยู่ใน repo หรือไม่ (เช่น `Library/`, `Temp/`, ไฟล์สำเนา `(1)`) ชื่อและโครงสร้างอ่านง่ายหรือไม่ และค่าที่ฝังในโค้ดมีเหตุผลหรือไม่
6. ใช้ "Squash and merge" เพื่อให้ประวัติใน `main` อ่านง่าย แล้วลบ branch ที่ merge แล้ว
7. ถ้าใช้ AI ช่วยเขียนโค้ดหรือเอกสาร ระบุไว้ในรายละเอียด pull request และผู้เขียนต้องอ่านและเข้าใจสิ่งที่ส่งเอง

ตรวจรูปแบบโค้ดในเครื่องก่อนเปิด pull request (ต้องติดตั้ง .NET SDK 8 และ Node.js):

```bash
dotnet format whitespace Assets/Scripts --folder --verify-no-changes
dotnet format whitespace Assets/Editor --folder --verify-no-changes
npx --yes markdownlint-cli2@0.18.1
```

ถ้า `dotnet format` ฟ้อง ให้รันคำสั่งเดิมโดยไม่ใส่ `--verify-no-changes` เพื่อให้มันแก้รูปแบบให้เอง

---

*โครงงานวิชา ENGSE211 → ENGSE212 / ENGSE601 หลักสูตรวิศวกรรมซอฟต์แวร์ คณะวิศวกรรมศาสตร์ มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา*
