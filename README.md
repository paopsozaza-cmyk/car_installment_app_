# Car Installments (คำนวณงวดรถ)

ต้องใช้ Flutter 3.47 ขึ้นไป (ใช้แพ็กเกจ material_ui)

## วิธีรัน
```
cd car _installment_app
flutter pub get
flutter run
```

## โครงสร้าง
- `lib/views/splash_screen_ui.dart` แสดง 3 วินาที แล้วไป CarInputUi (ย้อนกลับไม่ได้)
- `lib/views/car_input_ui.dart` ฟอร์มกรอกข้อมูล
- `lib/services/car_installment_calculator.dart` สูตรคำนวณ

## สูตรคำนวณ
-เงินดาวน์ = ราคารถ * เงินดาวน์ (%) / 100
<br>
-ยอดจัด = ราคารถ - เงินดาวน์
<br>
-ดอกเบี้ยทั้งหมด = ยอดจัด * (ดอกเบี้ย (ร้อยละต่อปี) / 100 ) * (ระยะเวลาผ่อน (เดือน) / 12)
<br>
-ค่างวดรถ = ( ยอดจัด + ดอกเบี้ยทั้งหมด) / ระยะเวลาผ่อน (เดือน)

## Screenshots

<kbd>
   <img width="300" alt="Screenshot 2026-12-12 234917" src="https://github.com/user-attachments/assets/eafdf517-85ef-450b-8466-3b56a553d677" />

</kbd>
<kbd>
   <img width="300"  alt="Screenshot 2026-12-12 234942" src="https://github.com/user-attachments/assets/7bcecf98-0be0-4f24-a8cf-c563aa1b4771" />
</kbd>
<br><br>
<kbd>
   <img width="300" alt="Screenshot 2026-12-12 235002" src="https://github.com/user-attachments/assets/3caa0832-0756-4696-9562-aa8f74443cbe" />
</kbd>
<kbd>
  <img width="300" alt="Screenshot 2026-12-12 235040" src="https://github.com/user-attachments/assets/2dcd5d48-702c-493b-b925-472fcf7723b3" />

</kbd>

