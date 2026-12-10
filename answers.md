# Lab L3 · answers.md

ชื่อ-สกุล: ณัฐสิทธิ ทินวงค์
รหัสนักศึกษา: 67121913
ลิงก์ repo: https://github.com/Blacklstx/Lab3_333.git

## Q1 · Requirement → โค้ด
เลือก AC หนึ่งข้อจาก AC3–AC5 ชี้บรรทัดใน `validators.dart` ที่ทำให้ผ่าน และบอกว่า test ใด (ชื่อ test หรือแถวในตาราง) ตรวจ AC นั้น ถ้า requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี” ต้องแก้ตรงไหน?

เลือก **AC3** ในฟังก์ชัน `validateStudentId` (`lib/validators.dart` บรรทัด 21–22) โดยบรรทัด 21 ตรวจ `!_digits.hasMatch(text)` เพื่อคืน `'Digits only'` และบรรทัด 22 ตรวจ `text.length < 7 || text.length > 10` เพื่อคืน `'Must be 7–10 digits'` ตรวจด้วย test ชื่อ `'AC3: student ID with a letter is Digits only'`, `'AC3: 6 and 11 digits are rejected, 7 and 10 are OK'` ใน `validators_test.dart` และ `'AC3: student ID errors'` ใน `register_page_test.dart` ถ้าเปลี่ยนเป็น “รหัส 8 หลักพอดี” ให้แก้บรรทัด 22 เป็น `if (text.length != 8) return 'Must be 8 digits';` พร้อมแก้ค่าที่ตรวจในไฟล์ test

## Q2 · Event flow
ไล่ตั้งแต่กด Register จนเห็น SnackBar มีอะไรทำงานตามลำดับ? ทำไม `_count++` ต้องอยู่ใน `setState` แต่การแสดง SnackBar ไม่ต้อง?

เมื่อกดปุ่ม `Register` (`lib/main.dart` บรรทัด 89) จะเรียก `_register()` (บรรทัด 45) ตามลำดับคือ `_formKey.currentState!.validate()` ตรวจผ่านทุกช่อง → `.trim()` ตัดช่องว่างชื่อและรหัส → `setState(() => _count++)` สั่ง `build()` ใหม่ให้อัปเดตตัวนับบนจอ → `ScaffoldMessenger.of(context).showSnackBar(...)` แสดงแถบข้อความ แล้ววนลูป `c.clear()` ล้างทั้ง 4 ช่อง สาเหตุที่ `_count++` ต้องอยู่ใน `setState` เพราะ `_count` เป็น State ที่ใช้สร้าง `Text` ใน `build()` ถ้าไม่เรียก `setState` หน้าจอจะไม่วาดตัวเลขใหม่ ส่วน `SnackBar` สั่งแสดงผ่าน `ScaffoldMessenger` ซึ่งจัดการวาดตัวเองแยกต่างหาก จึงไม่ต้องอยู่ใน `setState`

## Q3 · ลำดับการตรวจและค่าขอบ
ทำไม `validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว ตามลำดับนี้? เลือกค่าขอบ 2 ค่าของ Year และ 2 ค่าของ Student ID ที่คุณทดสอบ แล้วบอกว่าทำไมเลือกค่านั้น

ต้องตรวจ `ว่าง → ตัวเลข → ความยาว` (`lib/validators.dart` บรรทัด 20–22) เพื่อให้แต่ละขั้นมั่นใจว่าผ่านเงื่อนไขก่อนหน้าแล้ว และแจ้ง error ได้ตรงจุดที่สุด เช่น ช่องว่างต้องขึ้น `'Required'` ไม่ใช่ `'Digits only'` และถ้ามีตัวอักษรปนต้องแจ้ง `'Digits only'` ก่อนนับหลัก สำหรับค่าขอบของ **Year** เลือก `0` (ไม่ผ่าน) และ `1` (ผ่าน) เพื่อตรวจขอบล่าง `year < 1` (บรรทัด 40) ส่วน **Student ID** เลือก `"671234"` (6 หลัก ไม่ผ่าน) และ `"6712345"` (7 หลัก ผ่าน) เพื่อตรวจขอบล่าง `text.length < 7` (บรรทัด 22)

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | ขึ้น “Required” ครบ 4 ช่อง ไม่มี SnackBar ตัวนับเป็น 0 |
| AC2 | Name “  Nattasit  ” ช่องอื่นถูก | SnackBar “Registered: Nattasit (67121913)” | แสดง SnackBar “Registered: Nattasit (67121913)” (ตัดช่องว่างออกแล้ว) |
| AC3 | Student ID “67a2345” | “Digits only” | แสดง “Digits only” ใต้ช่อง Student ID |
| AC3 | Student ID “671234” (6 หลัก) | “Must be 7–10 digits” | แสดง “Must be 7–10 digits” ใต้ช่อง Student ID |
| AC4 | Email “Nattasit@mail” | “Invalid email” | แสดง “Invalid email” ใต้ช่อง Email |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | แสดง “Must be 1–8” ทั้งตอนกรอก 0 และ 9 |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ลงทะเบียนผ่านทั้งค่า 1 และ 8 ไม่มี error |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | แสดง SnackBar ล้างทั้ง 4 ช่องว่าง และอัปเดตเป็น “Registered: 1” |

## การใช้ AI
ใช้ AI (Gemini) ช่วยแนะนำแนวทางเขียนโค้ดและตรวจทานความถูกต้องของคำตอบ
