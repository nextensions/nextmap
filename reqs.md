# Req

- [ ] แสดงแผนที่บนหน้าเว็บได้
- [ ] ใช้ lat lon ปักหมุดได้
- [ ] ใช้ string ที่อยู่หา lat lon ได้
- [ ] เปลี่ยน lat lon ที่อยู่เปลี่ยนใหม่
- [ ] สามารถเปลี่ยนการปักหมุดผ่าน map js ได้
- [ ] นำทางจากจุดไปอีกจุดได้
- [ ] ระหว่างห่างระหว่างจุดกับอีกจุด

# Dev

## feature find address

- [ ] call api โยน lat lon แล้วได้ json data ก่อน
- [ ] display map บนหน้า view
- [ ] สามารถเอา lat lon แปะหมุดใน map ได้

## feature find lat lon with string

- [ ] api รับ string ได้
- [ ] api turn กลับมาเป็น lat lon ได้
- [ ] กลับไป feature find address

## feature between pin

- [ ] สามารถปัก2หมุดใน map เดียวกัน
- [ ] api ที่ ตอบเส้นทางระหว่าง 1 ไปหา 2
- [ ] เอาเส้นทางไปแสดงใน map ได้
- [ ] หมุด 1 ใช้ feature find address เพื่อเปลี่ยนที่อยู่ได้

## feature update lat lon with map

- [ ] หน้า view สามารถขยับ map ได้ (map ต้องไม่เป็นรูป)
- [ ] เมื่อขยับหมุด js ต้องจับ lat lon ที่เปลี่ยนไปได้
- [ ] กด save ให้ส่ง lat lon จาก map ที่เปลี่ยนแปลง

## feature distance pin

- [ ] แปะ 2 หมุดใน map เดียวกัน
- [ ] วาดเส้นระหว่าง 1 ไป 2
- [ ] คำนวนระยะทางระหว่าง 1 ไป 2 ตามเส้นที่วาดได้
