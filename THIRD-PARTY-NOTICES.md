# ประกาศและเครดิตโปรแกรมของผู้อื่น (Third-party notices)

Devbox ([LICENSE.md](LICENSE.md)) ทำงานร่วมกับโปรแกรมและโมเดลของผู้อื่นตามรายการด้านล่าง แต่ละรายการเป็นของเจ้าของ และอยู่ภายใต้สัญญาอนุญาตของรายการนั้น ไม่ใช่สัญญาของ Devbox ข้อความสัญญาฉบับเต็มอยู่ในโฟลเดอร์ของแต่ละโปรแกรม (เช่น `LICENSE`, `COPYING`, `license.txt`) หรือที่ลิงก์ในตาราง

การกล่าวถึงชื่อหรือโลโก้ไม่ได้หมายความว่าเจ้าของรับรองหรือมีส่วนเกี่ยวข้องกับ Devbox โลโก้ดูที่ [THIRD-PARTY-LOGOS.md](THIRD-PARTY-LOGOS.md)

## AI ภาษาไทย (ติดตั้งเมื่อกด ติดตั้ง ในหน้า AI ภาษาไทย)

Devbox ไม่ได้รวมโมเดลเหล่านี้ไว้ในชุดติดตั้ง เมื่อผู้ใช้กดติดตั้ง Devbox จะดาวน์โหลดจากแหล่งของเจ้าของโดยตรงไปไว้ที่ `tools\thai-ai` ไม่ได้ดัดแปลงโมเดล น้ำหนัก หรือพจนานุกรม

### OpenThai2.0 LATTE WordSeg Lite (ตัดคำภาษาไทย)

- **ผลงาน:** OpenThai2.0-LATTE-WordSeg-Lite โดย OpenThai, iApp Technology Co., Ltd. และคณะผู้วิจัย LATTE
- **แหล่งที่มา:** https://huggingface.co/iapp/OpenThai2.0-LATTE-WordSeg-Lite (ติดตั้งผ่านแพ็กเกจ `iapp-ai` 2.0.0 จาก https://pypi.org/project/iapp-ai/)
- **สัญญาอนุญาต:** น้ำหนักโมเดล พจนานุกรม และตารางตัวอักษร ใช้ [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) • โค้ดใช้ Apache License 2.0 • แพ็กเกจ `iapp-ai` ใช้ MIT
- **งานวิจัยต้นทาง:** LATTE: Lattice ATTentive Encoding for Character-based Word Segmentation, Journal of Natural Language Processing (2023)
- **ไม่ได้ดัดแปลง:** Devbox เรียกใช้โมเดลตามที่เจ้าของเผยแพร่ ถ้าคุณดัดแปลงน้ำหนักโมเดลหรือพจนานุกรมแล้วแจกต่อ ต้องใช้ CC BY-SA 4.0 และคงประกาศนี้ไว้
- **ข้อมูลที่ใช้เทรนและที่มาของพจนานุกรม:** ดูไฟล์ `NOTICE` ในแพ็กเกจ (`tools\thai-ai\site\iapp_ai-2.0.0.dist-info\licenses\NOTICE`)

ถ้าคุณนำผลตัดคำไปใช้ในงานที่เผยแพร่ ควรให้เครดิตแบบนี้:

> ตัดคำด้วย OpenThai2.0 LATTE WordSeg Lite โดย OpenThai / iApp Technology (CC BY-SA 4.0)

### OpenThai2.2 OCR Text (อ่าน PDF / รูปเป็นข้อความ)

- **ผลงาน:** OpenThai2.2-OCR-Text-20261127 (v2.2.1) โดย OpenThai, iApp Technology Co., Ltd. เดิมชื่อ OpenThai2.0-OCR-Text และ OpenThai2.1-OCR-Text-20261118
- **แหล่งที่มา:** https://huggingface.co/iapp/OpenThai2.2-OCR-Text-20261127 (tag `v2.2.1`, revision `7205dd766e09836e55db4e8de0e975d5e3d7f80b` ตรวจ SHA-256 ทุกไฟล์)
- **สัญญาอนุญาต:** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **NOTICE:** มีส่วนที่มาจาก PP-OCRv6_tiny_det, PP-OCRv6_tiny_rec และ th_PP-OCRv5_mobile_rec (character list) Copyright (c) PaddlePaddle Authors, Apache License 2.0 ส่วน `judge9.onnx` (แยก ๙ กับ ๕) iApp ฝึกเองและใช้ Apache-2.0 ไฟล์ `NOTICE` ฉบับเต็มอยู่ที่ `tools\thai-ai\ocr-text\NOTICE` (DevBox ไม่ได้โหลดโมเดลแก้ภาพงอที่ NOTICE กล่าวถึง เพราะตัวเลือกนั้นปิดอยู่)

### แพ็กเกจ Python ที่ใช้ร่วม

| แพ็กเกจ | สัญญาอนุญาต |
| --- | --- |
| onnxruntime | MIT |
| numpy | BSD-3-Clause (และส่วนย่อย 0BSD, MIT, Zlib, CC0-1.0) |
| opencv-python-headless | Apache-2.0 |
| pypdfium2 (รวม PDFium) | BSD-3-Clause, Apache-2.0 |
| pyclipper | MIT |
| iapp-core | MIT |
| requests, tzdata, flatbuffers | Apache-2.0 |
| urllib3, charset-normalizer | MIT |
| idna, protobuf | BSD-3-Clause |
| packaging | Apache-2.0 หรือ BSD-2-Clause |
| certifi | MPL-2.0 |

ข้อความสัญญาของแต่ละแพ็กเกจอยู่ใน `tools\thai-ai\site\<แพ็กเกจ>.dist-info\`

## ภาษา บริการ และเครื่องมือ

| โปรแกรม | สัญญาอนุญาต | ที่อยู่ในชุด |
| --- | --- | --- |
| .NET Runtime | MIT | `runtimes\dotnet` (`LICENSE.txt`, `ThirdPartyNotices.txt`) |
| Nginx | BSD-2-Clause | `runtimes\nginx` |
| PHP | PHP License | `runtimes\php\license.txt` |
| MariaDB | GPL-2.0 | `runtimes\mariadb\COPYING` |
| PostgreSQL, pgAdmin (ดาวน์โหลดภายหลัง) | PostgreSQL License | `runtimes\postgresql` |
| Mailpit (ดาวน์โหลดภายหลัง) | MIT | `tools\mailpit\LICENSE` |
| Node.js | MIT | `runtimes\node` |
| Python | Python Software Foundation License | `runtimes\python\LICENSE.txt` |
| Git for Windows | GPL-2.0 | `tools\git` |
| Visual Studio Code | Microsoft Software License Terms | `tools\vscode` |
| phpMyAdmin | GPL-2.0 | `tools\phpmyadmin` |
| Composer | MIT | ฝังใน DevBox.exe เขียนไว้ที่ `tools\composer` |
| Xdebug | Xdebug License | ฝังใน DevBox.exe |
| PHP Debug (VS Code extension) | MIT | ฝังใน DevBox.exe |
| IBM Plex Sans Thai (ฟอนต์หน้าโปรแกรม) | SIL Open Font License 1.1 | ฝังใน DevBox.exe |

สิทธิ์ตามสัญญาเหล่านี้ เช่น สิทธิ์ตาม GPL ที่จะแก้ไขและแจกต่อ MariaDB, Git หรือ phpMyAdmin ยังเป็นของคุณครบ สัญญาของ Devbox ไม่ได้จำกัดสิทธิ์เหล่านั้น
