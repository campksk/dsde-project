# Bangkok CCTV Traffic & Transit Explorer

โปรเจกต์วิเคราะห์ข้อมูลการจราจรในกรุงเทพฯ จากภาพกล้อง CCTV โดยใช้โมเดล **YOLO26s (V4)** นับยานพาหนะ แล้วนำผลไปเชื่อมกับข้อมูลภายนอก ได้แก่ **ฝน**, **สถานี BTS** และ **เส้นทางรถเมล์** เพื่อสำรวจว่าเวลา สภาพอากาศ และการเข้าถึงขนส่งสาธารณะสัมพันธ์กับปริมาณรถอย่างไร พร้อม Dashboard แบบโต้ตอบด้วย Streamlit

> ข้อมูลครอบคลุมช่วง **25–31 สิงหาคม 2026** (ประมาณ 1 สัปดาห์) ผลที่ได้จึงเป็นการวิเคราะห์เชิงสำรวจ ไม่ใช่ความสัมพันธ์เชิงสาเหตุหรือแนวโน้มระยะยาว

## ภาพรวมข้อมูล

| รายการ | ค่า |
|---|---|
| จำนวนกล้อง | 100 ตัว |
| จำนวนภาพที่ clean แล้ว | 60,740 ภาพ |
| ช่วงเวลา | 2026-08-25 06:00 – 2026-08-31 21:01 |
| คลาสยานพาหนะ | `car`, `pickup`, `motorcycle`, `bus`, `truck` |
| แหล่งข้อมูลเสริม | Open-Meteo (ฝน), data.go.th (BTS), Mobility Database `mdb-1831` (GTFS รถเมล์) |

## Pipeline

```
ดาวน์โหลดภาพ → Clean/ตรวจคุณภาพภาพ → YOLO นับรถ → Scrape ข้อมูลเสริม → วิเคราะห์ → Visualize / Dashboard
```

| ขั้นตอน | ไฟล์ / โฟลเดอร์ |
|---|---|
| 1. ดาวน์โหลดภาพ | `cctv_dataset_download.py` |
| 2. Clean และตรวจคุณภาพภาพ | `clean/` |
| 3. นับยานพาหนะด้วย YOLO | `predict.py`, `predict_v4_local.ipynb`, `fixcount.py` |
| 4. ประเมินโมเดล | `evaluate_v4_test54_local.ipynb` |
| 5. เก็บข้อมูลเสริม | `bangkok_traffic_web_scraping.ipynb` → `scraped_data/` |
| 6. วิเคราะห์เชิงสถิติ | `insight/` |
| 7. Visualization และ Dashboard | `viz/` |

## โครงสร้างโปรเจกต์

```
dsde-project/
├── cctv_dataset_download.py        # โหลดภาพจาก Google Drive แล้วแตก ZIP ลง data/images/
├── clean/                          # สคริปต์ตรวจคุณภาพและ clean ภาพ
│   ├── cctv_quality_pipeline.py        # ตรวจภาพเสีย/ว่าง/test pattern/เบลอ ฯลฯ
│   ├── rebuild_cleaned_metadata.py     # สร้าง cleaned metadata ใหม่จาก quality report
│   ├── create_glare_review_candidates.py  # หาภาพกลางคืนที่แสงจ้า (ไว้ตรวจด้วยตา ไม่ตัดออกอัตโนมัติ)
│   ├── create_cleaned_contact_sheet.py # สร้าง contact sheet ตัวอย่างภาพที่ clean แล้ว
│   ├── create_image_output_folders.py  # จัดหมวดภาพด้วย symbolic link
│   └── dataset_paths.py
├── cctv_quality_output/            # ผลการตรวจคุณภาพ (CSV + contact sheet)
│   └── cleaned_image_metadata.csv      # รายการภาพที่ผ่านการ clean (รหัสกล้อง เวลา ชื่อไฟล์)
├── v4_best.pt                      # weights ของ YOLO26s V4
├── predict.py                      # นับรถผ่าน Terminal
├── predict_v4_local.ipynb          # นับรถผ่าน Notebook
├── evaluate_v4_test54_local.ipynb  # ประเมินโมเดลบนภาพทดสอบ 54 ภาพ
├── fixcount.py                     # เติม camera_id/timestamp ลงใน counts.csv
├── predict_output/                 # ผลการนับรถ (counts.csv ของแต่ละรอบ)
├── bangkok_traffic_web_scraping.ipynb  # เก็บข้อมูลฝน / BTS / รถเมล์
├── scraped_data/                   # ข้อมูลเสริมและชุดข้อมูลรวม
│   └── final_integrated_traffic_dataset.csv
├── insight/                        # วิเคราะห์ความสัมพันธ์ + โมเดล Random Forest
│   ├── analyze_traffic.py
│   ├── traffic_insights.ipynb
│   ├── traffic_insights.md             # สรุปผลการวิเคราะห์
│   └── results/                        # ตารางผลลัพธ์ (CSV)
└── viz/                            # Visualization และ Dashboard
    ├── phase1_statistical.py           # กราฟสถิติ
    ├── phase2_spatial.py               # แผนที่ DBSCAN / KDE / heatmap
    ├── phase3_network.py               # วิเคราะห์เครือข่ายกล้อง
    ├── app.py                          # Streamlit dashboard
    └── outputs/                        # กราฟและแผนที่ HTML ที่สร้างแล้ว
```

## เริ่มต้นใช้งาน

### 1. ติดตั้ง

ต้องใช้ Python 3.12

macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows PowerShell

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

`requirements.txt` ครอบคลุมเฉพาะส่วนการนับรถและดาวน์โหลดข้อมูล (`ultralytics`, `gdown`, `pandas`, `scikit-learn`, `ipykernel`) หากจะรันส่วนอื่นให้ติดตั้งเพิ่ม

```bash
pip install numpy scipy matplotlib plotly pydeck networkx pyvis streamlit \
            requests beautifulsoup4 opencv-python pillow tqdm
```

### 2. ดาวน์โหลดภาพ

```bash
python cctv_dataset_download.py
```

สคริปต์จะโหลดไฟล์จาก Google Drive ลง `data/` และแตก ZIP ไปที่ `data/images/<รหัสกล้อง>/` (โฟลเดอร์ `data/` อยู่ใน `.gitignore`)

### 3. Clean ภาพ

```bash
python clean/cctv_quality_pipeline.py
```

ผลลัพธ์อยู่ใน `cctv_quality_output/` โดย `cleaned_image_metadata.csv` คือรายการภาพที่ใช้ต่อในขั้นตอนถัดไป

### 4. นับยานพาหนะด้วย YOLO

โมเดลใช้ confidence 0.25, ขนาดภาพ 640 และ IoU 0.70 รันบน CPU ได้

ผ่าน Notebook: เปิด `predict_v4_local.ipynb` เลือก Kernel เป็น `.venv` แล้ว Run All (ค่าเริ่มต้นใช้ภาพจากกล้อง 11 แก้ `IMAGE_FOLDER` ในเซลล์แรกเพื่อเปลี่ยนกล้อง)

ผ่าน Terminal:

```bash
python predict.py "data/images/11" --cleaned-metadata "cctv_quality_output/cleaned_image_metadata.csv"
```

ผลของแต่ละรอบอยู่ใน `predict_output/run_<timestamp>/`

- `annotated/` ภาพพร้อมกรอบ ชื่อคลาส และ confidence
- `counts.csv` หนึ่งแถวต่อภาพ มีจำนวน car, pickup, motorcycle, bus, truck และ total

จากนั้นรัน `python fixcount.py` เพื่อเติม `camera_id` และ `timestamp` ลงใน `counts.csv` รอบล่าสุด

> ถ้ามีภาพก่อน clean ปนอยู่ ให้ใส่ `--cleaned-metadata` เสมอ เพื่อให้ประมวลผลเฉพาะภาพที่อยู่ในรายการที่ clean แล้ว

### 5. ข้อมูลเสริม

เปิด `bangkok_traffic_web_scraping.ipynb` เพื่อดึงข้อมูลฝนรายชั่วโมงจาก Open-Meteo, ตำแหน่งสถานี BTS จาก data.go.th และเส้นทางรถเมล์จาก GTFS แล้วรวมเป็นคุณลักษณะเชิงพื้นที่ของกล้องและชุดข้อมูลรวม `scraped_data/final_integrated_traffic_dataset.csv` (ไฟล์ผลลัพธ์อยู่ใน repo แล้ว ข้ามขั้นตอนนี้ได้)

| ไฟล์ใน `scraped_data/` | เนื้อหา |
|---|---|
| `scraped_bts_raw.csv` | ตำแหน่งสถานี BTS |
| `scraped_cctv_bts_distance.csv` | สถานี BTS ที่ใกล้กล้องที่สุดและระยะทาง |
| `scraped_cctv_bus_density.csv` | จำนวนป้ายและสายรถเมล์ในรัศมี 300 เมตร |
| `scraped_weather_hourly.csv` | ฝนรายชั่วโมงตามพิกัดกล้อง |
| `scraped_weather_by_timestamp.csv` | ฝนที่จับคู่กับเวลาถ่ายแต่ละภาพ |
| `cctv_spatial_features.csv` | คุณลักษณะเชิงพื้นที่ของกล้องทั้ง 100 ตัว |
| `final_integrated_traffic_dataset.csv` | ชุดข้อมูลรวมทุกแหล่ง (60,740 แถว) |

### 6. วิเคราะห์

เปิด `insight/traffic_insights.ipynb` หรือรันสคริปต์โดยตรง

```bash
python insight/analyze_traffic.py
```

ผลลัพธ์จะถูกบันทึกใน `insight/results/` ดูสรุปได้ที่ [insight/traffic_insights.md](insight/traffic_insights.md)

### 7. Visualization และ Dashboard

```bash
python viz/phase1_statistical.py
python viz/phase2_spatial.py
python viz/phase3_network.py
```

ผลลัพธ์ (PNG, HTML, CSV) ถูกบันทึกใน `viz/outputs/` แล้วเปิด Dashboard ด้วย

```bash
streamlit run viz/app.py
```

Dashboard มี 4 แท็บ

1. **Spatial & Hotspot Analysis** : DBSCAN clustering, heatmap และ KDE
2. **Rain × Transit Overlap** : เปรียบเทียบจำนวนรถตอนฝนตก/ไม่ตก ร่วมกับการเข้าถึงขนส่งสาธารณะ
3. **Hourly Traffic Timeline** : จำนวนรถรายชั่วโมง
4. **CCTV Corridor Network** : เครือข่ายกล้องและค่า centrality

## ผลการวิเคราะห์โดยสรุป

รายละเอียดทั้งหมดอยู่ใน [insight/traffic_insights.md](insight/traffic_insights.md)

- **ฝน** : ค่าเฉลี่ย 6.92 คัน/ภาพ ช่วงฝนตก เทียบกับ 6.46 คัน/ภาพ ช่วงไม่ตก (ต่างกัน 0.46 คัน)
- **ขนส่งสาธารณะ** (Spearman ρ กับจำนวนรถรวม จากกล้อง 100 ตัว) : จำนวนสายรถเมล์ในรัศมี 1,000 ม. ρ = 0.230 และระยะถึงสถานี BTS ที่ใกล้ที่สุด ρ = −0.240
- **ความหนาแน่นรถเมล์** : กลุ่มกล้องที่มีสายรถเมล์ใกล้เคียงมากกว่าโดยรวมมีรถเฉลี่ยต่อภาพสูงกว่า (5.68 คัน ในกลุ่มที่มีน้อยที่สุด เทียบกับ 7.26–7.71 คัน ในกลุ่มที่มีมากกว่า)
- **โมเดล Random Forest** พยากรณ์ `total` โดยไม่ใช้ Camera ID และพิกัด แยกชุดตามกล้อง (train 80 กล้อง / test 20 กล้อง) ได้ MAE 3.989 (baseline 4.314) และ R² = −0.015 แสดงว่าตัวแปรเวลา อากาศ และขนส่งสาธารณะอธิบายจำนวนรถได้จำกัดมากเมื่อใช้กับกล้องที่โมเดลไม่เคยเห็น ปัจจัยที่สำคัญที่สุดคือ `hour_cos` และ `unique_bus_routes_300m`

## ข้อจำกัด

- ข้อมูลครอบคลุมเพียงประมาณ 1 สัปดาห์ จึงใช้เพื่อการสำรวจเท่านั้น
- ผลที่ได้เป็นความสัมพันธ์ ไม่ใช่ความเป็นเหตุเป็นผล
- จำนวนกล้องต่อสถานี BTS ไม่เท่ากัน (บางสถานีมีกล้องเพียง 1 ตัว) การจัดอันดับรายสถานีจึงใช้เป็นข้อมูลเชิงอธิบายเท่านั้น
- ค่าที่ต่างกันระหว่างกล้องอาจมาจากมุมกล้อง รูปแบบถนน และวิธีสุ่มเก็บภาพ ไม่ได้สะท้อนปริมาณจราจรจริงเพียงอย่างเดียว
- ภาพที่แสงจ้ากลางคืนถูกระบุไว้เพื่อตรวจด้วยตา แต่ไม่ได้ถูกตัดออกจากชุดข้อมูลที่ clean
