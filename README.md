# MTF Elliott Wave Indicator

## คำอธิบาย
Pine Script Indicator สำหรับ TradingView ที่ใช้ในการวิเคราะห์ Elliott Wave แบบ Multi-Timeframe (MTF) พัฒนาโดย Tum

## ฟีเจอร์หลัก

### 1. Multi-Timeframe Analysis
- **Lower Timeframe (LTF)**: วิเคราะห์คลื่น Elliott ใน timeframe ปัจจุบัน
- **Higher Timeframe (HTF)**: วิเคราะห์คลื่น Elliott ใน timeframe ที่สูงกว่า (เช่น 4H, 1D)
- **Parent-Child Alignment**: จัดเรียงคลื่นย่อย LTF ภายในคลื่นหลัก HTF

### 2. Elliott Wave Classification
- **Impulse Waves (1-2-3-4-5)**: คลื่นขับเคลื่อนหลัก
- **ABC Correction**: คลื่นปรับฐาน
- **Wave Rules**: ตรวจสอบกฎของ Elliott Wave
  - Wave 4 ไม่ทับซ้อน Wave 1
  - Wave 3 ไม่ใช่คลื่นที่สั้นที่สุด

### 3. Fibonacci Targets
- **Wave 3 Extension**: 1.618 × Wave 1 จาก Wave 2
- **Wave 5 Targets**: 0.618 และ 1.000 × Wave 1 จาก Wave 4
- **Wave C Targets**: 1.000 และ 1.618 × Wave A จาก Wave B

### 4. Probability Scoring
- คำนวณความน่าจะเป็นของสถานการณ์ต่อไป
- ปรับแต่งด้วย RSI และ HTF alignment
- แสดง 3 สถานการณ์ที่มีความน่าจะเป็นสูงสุด

### 5. Visual Elements
- เส้นเชื่อมจุด pivot
- Label แสดงคลื่น (i, ii, iii, iv, v / A, B, C)
- ตารางแสดงข้อมูลและความน่าจะเป็น
- เส้น Fibonacci targets

## การตั้งค่า

### ZigZag (LTF)
- **Deviation %**: เปอร์เซ็นต์การเปลี่ยนแปลงเพื่อพลิกทิศทาง
- **Minimum bars per leg**: จำนวนแท่งขั้นต่ำต่อคลื่น
- **Max pivots to keep**: จำนวนจุด pivot สูงสุดที่เก็บไว้

### Higher Timeframe (HTF)
- **Enable HTF parent wave**: เปิด/ปิดการวิเคราะห์ HTF
- **Higher Timeframe**: เลือก timeframe (เช่น 60, 240, D)
- **Lock to last HTF leg**: แสดงคลื่นย่อยเฉพาะในคลื่น HTF ล่าสุด

### Elliott Rules
- **Wave 4 not overlap Wave 1**: ตรวจสอบกฎการไม่ทับซ้อน
- **Wave 3 not shortest**: ตรวจสอบว่า Wave 3 ไม่สั้นที่สุด
- **RSI Length**: ความยาวของ RSI สำหรับ momentum

### Fibonacci Targets
- **Wave 3 extension**: อัตราส่วน Fibonacci สำหรับ Wave 3
- **Wave 5 ratios**: อัตราส่วน Fibonacci สำหรับ Wave 5
- **Wave C ratios**: อัตราส่วน Fibonacci สำหรับ Wave C

### Visual
- **Draw lines**: แสดงเส้นเชื่อมจุด pivot
- **Show labels**: แสดง label คลื่น
- **Plot Fib targets**: แสดงเป้าหมาย Fibonacci

## การใช้งาน

### เวอร์ชันมาตรฐาน
1. **ติดตั้งใน TradingView**:
   - เปิด Pine Editor
   - คัดลอกโค้ดจาก `mtf_elliott_wave_indicator.pine`
   - กด Add to Chart

### เวอร์ชันปรับปรุง (Enhanced)
1. **ติดตั้งใน TradingView**:
   - เปิด Pine Editor
   - คัดลอกโค้ดจาก `mtf_elliott_wave_enhanced.pine`
   - กด Add to Chart

### ความแตกต่างระหว่างเวอร์ชัน

| ฟีเจอร์ | เวอร์ชันมาตรฐาน | เวอร์ชัน Enhanced |
|---------|----------------|-------------------|
| ZigZag Pivot Detection | ✅ พื้นฐาน | ✅ + ATR Noise Filter |
| Elliott Wave Rules | ✅ พื้นฐาน | ✅ + Fibonacci Validation |
| Retracement Analysis | ❌ | ✅ Wave 2/4 Validation |
| Technical Indicators | ✅ RSI เท่านั้น | ✅ RSI + MACD + BB + Volume |
| Support/Resistance | ❌ | ✅ Pivot High/Low Analysis |
| Scoring System | ✅ แบบง่าย | ✅ Weighted Scoring |
| Panel Display | ✅ พื้นฐาน | ✅ + Quality Metrics |
| Alerts | ✅ พื้นฐาน | ✅ + Quality Alerts |

2. **ปรับแต่งการตั้งค่า**:
   - ตั้งค่า ZigZag parameters ตามความเหมาะสม
   - เลือก Higher Timeframe ที่ต้องการ
   - ปรับแต่ง Fibonacci ratios

3. **อ่านผลลัพธ์**:
   - ดูโครงสร้างคลื่นในตารางด้านขวาบน
   - ตรวจสอบความน่าจะเป็นของสถานการณ์ต่อไป
   - ใช้ Fibonacci targets เป็นเป้าหมายราคา

## Alerts

Indicator นี้มี alerts สำหรับ:
- **LTF: Impulse Up**: เมื่อโครงสร้างเป็น Impulse Up
- **LTF: Impulse Down**: เมื่อโครงสร้างเป็น Impulse Down  
- **LTF: ABC**: เมื่อโครงสร้างเป็น ABC correction

## หมายเหตุ

- Indicator นี้ใช้ ZigZag algorithm ในการหาจุด pivot
- ความแม่นยำขึ้นอยู่กับการตั้งค่า parameters
- ควรใช้ร่วมกับเครื่องมือวิเคราะห์อื่นๆ
- ไม่ใช่คำแนะนำการลงทุน ใช้เพื่อการศึกษาเท่านั้น

## ผู้พัฒนา
พัฒนาโดย Tum สำหรับการวิเคราะห์ Elliott Wave แบบ Multi-Timeframe 