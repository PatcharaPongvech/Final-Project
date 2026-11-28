# README — ระบบค้นหาและเปรียบเทียบรถยนต์มือสองจากหลายแหล่งข้อมูล

> เอกสารตั้งต้นสำหรับให้ AI Assistant / AI Coding Agent อ่านเพื่อทำความเข้าใจบริบท เป้าหมาย แนวคิดการออกแบบ และแผนการศึกษาของโปรเจกต์  
> **สถานะ:** Draft — ยังต้องยืนยันขอบเขตกับอาจารย์และตรวจสอบสิทธิ์การเข้าถึงข้อมูลจากแต่ละแหล่ง

---

## 1. ภาพรวมโปรเจกต์

โปรเจกต์นี้มีแนวคิดในการพัฒนาระบบค้นหาและเปรียบเทียบประกาศขายรถยนต์มือสองจากหลายแหล่งข้อมูล โดยผู้ใช้สามารถพิมพ์คำถามด้วยภาษาธรรมชาติ เช่น

> “หา Honda Civic ปี 2022 ขึ้นไป ราคาไม่เกิน 600,000 บาท เลขไมล์ไม่เกิน 80,000 กิโลเมตร”

ระบบจะค้นหาประกาศที่ตรงกับเงื่อนไขจากแหล่งข้อมูลที่รองรับ นำข้อมูลมาจัดรูปแบบให้เป็นมาตรฐาน รวมผลลัพธ์ จัดอันดับ และอาจใช้ Large Language Model (LLM) ช่วยสรุปหรืออธิบายผลลัพธ์

### แหล่งข้อมูลเป้าหมาย

1. One2car — https://www.one2car.com/
2. Taladrod — https://www.taladrod.com/
3. Facebook Group — กลุ่มซื้อขายรถยนต์ (ยังต้องระบุชื่อกลุ่มและตรวจสอบสิทธิ์การเข้าถึง)

การเข้าถึงข้อมูลจริงจากแต่ละแหล่งยังเป็นประเด็นที่ต้องศึกษาและยืนยันก่อนพัฒนา ไม่ควรสมมติว่าเว็บไซต์หรือแพลตฟอร์มอนุญาตให้เก็บข้อมูลอัตโนมัติได้เพียงเพราะข้อมูลเปิดให้ผู้ใช้ทั่วไปดูได้

---

## 2. เป้าหมายและโจทย์หลัก

เป้าหมายเบื้องต้นคือศึกษาว่าแนวทางการเก็บข้อมูลและค้นหาข้อมูลแบบใดเหมาะกับระบบค้นหารถยนต์มือสอง เมื่อพิจารณาหลายมิติ ได้แก่

- **Retrieval Quality:** ผลลัพธ์ตรงกับความต้องการของผู้ใช้มากน้อยเพียงใด
- **Data Freshness:** ข้อมูลใหม่และสถานะประกาศยังถูกต้องเพียงใด
- **Performance:** ระบบตอบสนองเร็วเพียงใด
- **Cost & Resource Consumption:** ใช้ทรัพยากรและมีต้นทุนเท่าใด
- **Answer Quality:** คำตอบจากระบบถูกต้อง ครบถ้วน และมีหลักฐานอ้างอิงหรือไม่

โจทย์วิจัย/คำถามหลักที่เสนอ:

> ภายใต้ชุดคำค้นเดียวกัน การใช้ข้อมูลที่เตรียมไว้ล่วงหน้า การค้นหาแบบ On-demand และการใช้ LLM ร่วมกับ Custom Search Tool ส่งผลต่อคุณภาพ ความสดใหม่ ความเร็ว และต้นทุนของการค้นหารถยนต์มือสองอย่างไร?

โปรเจกต์อาจมีเป้าหมายสองด้าน ซึ่งต้องยืนยันกับอาจารย์:
1. **Research / Evaluation:** เปรียบเทียบประสิทธิภาพของ Pipeline และสถาปัตยกรรมแต่ละแบบ
2. **System Development:** สร้างระบบค้นหารถยนต์มือสองที่ผู้ใช้ทดลองใช้งานได้

---

## 3. แนวทางระบบ (Candidate Approaches)

แนวทางต่อไปนี้เป็นตัวเลือกสำหรับศึกษาและเปรียบเทียบ ไม่ได้หมายความว่าทุกแนวทางต้องพัฒนาเต็มรูปแบบ ควรเลือกตามขอบเขต เวลา และสิทธิ์การเข้าถึงข้อมูล

### Approach A — Scheduled Collection + Central Database

**แนวคิด:** ดึงข้อมูลตามรอบที่กำหนด จัดรูปแบบ และเก็บไว้ในฐานข้อมูลกลาง เมื่อผู้ใช้ค้นหาให้ค้นจากฐานข้อมูลแทนการดึงจากต้นทางทุกครั้ง

```text
Authorized Sources
       |
       v
Scheduled Extraction
(Initial Collection + Incremental Updates)
       |
       v
Normalize / Validate / Deduplicate
       |
       v
Central Database
       |
       v
User Query -> Retrieval -> Results / LLM Answer
```

**ข้อดี**
- การค้นหาของผู้ใช้ไม่ต้องรอการดึงข้อมูลจากทุกเว็บไซต์
- ควบคุมรูปแบบข้อมูลและกระบวนการทำความสะอาดได้
- รองรับการค้นหาซ้ำและการวิเคราะห์ข้อมูลย้อนหลัง
- สามารถติดตามการเปลี่ยนแปลงของราคาและสถานะประกาศได้ หากออกแบบการเก็บประวัติไว้

**ข้อจำกัด**
- การเก็บข้อมูลครั้งแรกอาจใช้เวลานาน
- มีค่าใช้จ่ายด้านพื้นที่จัดเก็บ เครือข่าย และการประมวลผล
- ต้องจัดการประกาศซ้ำ ประกาศที่หายไป และสถานะที่เปลี่ยนแปลง
- ข้อมูลในฐานข้อมูลอาจล้าสมัยระหว่างรอบการอัปเดต

**ข้อควรระวังเรื่องความถี่:** ไม่ควรกำหนดให้ Scrape ทุก 5 วินาทีโดยไม่มีเหตุผลหรือการอนุญาตที่ชัดเจน หากเรียกหนึ่งรอบทุก 5 วินาที จะเท่ากับ 17,280 รอบต่อวันต่อแหล่ง (24 ชั่วโมง) ซึ่งอาจสร้างภาระโดยไม่จำเป็นและอาจขัดกับเงื่อนไขของแหล่งข้อมูล

ต้องแยกความถี่ 3 อย่างออกจากกัน:
- **Extraction frequency:** ดึงข้อมูลจากต้นทางบ่อยแค่ไหน
- **Database update frequency:** เขียน/อัปเดตข้อมูลในฐานข้อมูลบ่อยแค่ไหน
- **User query frequency:** ผู้ใช้เรียกค้นข้อมูลบ่อยแค่ไหน

ทั้งสามค่าไม่จำเป็นต้องเท่ากัน

### Approach B — On-demand Extraction

**แนวคิด:** เมื่อผู้ใช้ส่งคำค้น ระบบจึงไปค้นหาหรือดึงข้อมูลจากแหล่งที่ได้รับอนุญาต แล้วประมวลผลและส่งผลลัพธ์กลับ

```text
User Query
    |
    v
Query Understanding
    |
    v
Search / Extraction from Authorized Sources
    |
    v
Normalize / Deduplicate / Rank
    |
    v
Return Results
```

**ข้อดี**
- ไม่จำเป็นต้องเก็บข้อมูลทั้งหมดไว้ล่วงหน้า
- มีโอกาสได้ข้อมูลใหม่กว่าฐานข้อมูลที่อัปเดตเป็นรอบ
- อาจค้นเฉพาะข้อมูลที่เกี่ยวข้องกับคำถามได้

**ข้อจำกัด**
- ผู้ใช้ต้องรอการค้นหาจากต้นทาง
- หากแหล่งใดไม่พร้อมใช้งาน อาจทำให้ผลลัพธ์ไม่ครบหรือช้า
- คำค้นซ้ำอาจทำให้เกิดการเรียกต้นทางซ้ำ
- ต้องควบคุมปริมาณคำขอและปฏิบัติตามข้อกำหนดของแหล่งข้อมูล

หมายเหตุ: On-demand ไม่ได้แปลว่า Real-time โดยอัตโนมัติ ความสดใหม่ขึ้นอยู่กับข้อมูลต้นทาง วิธีเข้าถึง และเวลาที่ต้นทางอัปเดตข้อมูลด้วย

### Approach C — Direct Web Search with Consumer AI

**แนวคิด:** ใช้ ChatGPT, Gemini และ Claude ผ่านหน้าเว็บโดยตรง ให้แต่ละบริการค้นหาข้อมูลด้วยความสามารถ Web Search ของตนเอง

ตัวอย่างคำถาม:
> ช่วยหารถ Honda Civic ปี 2022 ขึ้นไป ราคาไม่เกิน 600,000 บาท จาก One2car, Taladrod และ Facebook Group พร้อมเปรียบเทียบราคาและแนบแหล่งที่มา

**บทบาท:** ใช้เป็น baseline เพื่อเปรียบเทียบกับระบบที่พัฒนาขึ้น

**ข้อดี**
- สะท้อนประสบการณ์การใช้งาน AI Search ที่ผู้ใช้ทั่วไปเข้าถึงได้
- ไม่ต้องพัฒนา Search Engine เองสำหรับ baseline
- ช่วยตอบคำถามว่าระบบเฉพาะทางมีประโยชน์เพิ่มจาก AI ทั่วไปหรือไม่

**ข้อจำกัด**
- ควบคุมกระบวนการค้นหาและแหล่งข้อมูลไม่ได้ทั้งหมด
- ไม่รับประกันว่าจะค้นครบทุกแหล่ง
- ผลลัพธ์อาจเปลี่ยนตามเวลา รุ่นโมเดล และสถานะบริการ
- การเก็บรายละเอียดขั้นตอนภายในอาจทำได้จำกัด

การทดลองนี้เปรียบเทียบทั้งโมเดล ประสบการณ์ผลิตภัณฑ์ และความสามารถ Web Search ของแต่ละแพลตฟอร์ม ไม่ใช่การเปรียบเทียบ LLM ล้วน ๆ

### Approach D — LLM API + Custom Search Tool

**แนวคิด:** เรียก GPT, Gemini หรือ Claude ผ่าน API และให้โมเดลใช้ Search Tool ที่ทีมพัฒนาขึ้นเอง แทนการให้โมเดลค้นหาโดยอิสระ

```text
User Query
    |
    v
LLM API
(Query Understanding / Tool Selection)
    |
    v
Our Custom Search Tool
    |
    +---- Authorized One2car Search
    |
    +---- Authorized Taladrod Search
    |
    +---- Authorized Facebook Data Access
    |
    v
Structured Results
    |
    v
LLM Generates Grounded Answer
```

ตัวอย่าง Tool interface (เป็นแนวคิด ไม่ใช่ schema สุดท้าย):

```json
{
  "name": "search_cars",
  "description": "Search vehicle listings in the authorized data sources",
  "parameters": {
    "brand": "string",
    "model": "string",
    "min_year": "integer",
    "max_price": "number",
    "max_mileage": "number",
    "sources": ["one2car", "taladrod", "facebook"]
  }
}
```

**ข้อดี**
- ควบคุมแหล่งข้อมูลและรูปแบบผลลัพธ์ได้มากขึ้น
- ใช้ Search Tool ชุดเดียวกันทดสอบกับ LLM หลายค่ายได้
- แยกประเมิน Search/Retrieval ออกจากความสามารถของ LLM ได้
- สามารถบังคับให้คำตอบอ้างอิงประกาศต้นทางได้

**ข้อจำกัด**
- ต้องพัฒนาและดูแล Search Tool เอง
- LLM อาจแปลงเงื่อนไขหรือเลือกเรียก Tool ผิด
- API มีค่าใช้จ่ายและข้อจำกัดด้าน Rate Limit
- ผลลัพธ์ยังขึ้นกับคุณภาพข้อมูลและ Retrieval ของระบบ

การทดลองที่ควรแยก:
- GPT + Custom Search Tool
- Gemini + Custom Search Tool
- Claude + Custom Search Tool

ควรใช้ชุดข้อมูลและ Search Tool เดียวกัน รวมถึงกำหนดค่าโมเดลและ Prompt ให้บันทึกตรวจสอบย้อนหลังได้

### Approach E — Hybrid: Database + On-demand Retrieval

**แนวคิด:** ค้นจากฐานข้อมูลก่อน จากนั้นจึงค้นหาเพิ่มเติมจากแหล่งที่ได้รับอนุญาตเมื่อข้อมูลไม่พอหรือเก่าเกินเกณฑ์

```text
Scheduled Collection
        |
        v
Central Database
        |
        v
User Query
        |
        v
Search Existing Database
        |
        +---- Sufficient / Fresh -> Use Existing Results
        |
        +---- Insufficient / Stale -> Authorized Additional Retrieval
                                      |
                                      v
                         Merge / Deduplicate / Rank
                                      |
                                      v
                               Final Answer
```

**ข้อดี**
- ลดการเรียกต้นทางซ้ำในกรณีที่มีข้อมูลพร้อมอยู่แล้ว
- ผสมความเร็วของฐานข้อมูลกับโอกาสได้ข้อมูลใหม่จากต้นทาง
- กำหนดนโยบายการค้นหาเพิ่มเติมตามความสดใหม่หรือความครบถ้วนได้

**ข้อจำกัด**
- Logic ซับซ้อนกว่าแนวทาง A และ B
- ต้องกำหนดเกณฑ์ว่าเมื่อใดถือว่าข้อมูลเก่า/ไม่เพียงพอ
- ต้องจัดการข้อมูลซ้ำและความขัดแย้งระหว่างแหล่งข้อมูล

### Approach F — Search Index-based Retrieval

**แนวคิด:** นำข้อมูลที่ได้รับอนุญาตให้เก็บมาสร้างดัชนีค้นหา แทนการค้นด้วยการไล่อ่านข้อมูลทั้งหมดในฐานข้อมูลทุกครั้ง

เทคโนโลยีที่ควรศึกษา:
- PostgreSQL Full-text Search
- Elasticsearch
- OpenSearch
- Vector Search (เป็นทางเลือกเมื่อมี use case ที่เหมาะสม)

แนวทางนี้เป็นส่วนประกอบของระบบ Retrieval ได้ ไม่จำเป็นต้องเป็น Pipeline แยกจาก A หรือ E

### Approach G — Retrieval Only vs Retrieval + LLM

**แนวคิด:** แยกวัดว่าคุณค่าที่เพิ่มขึ้นมาจาก Search Engine หรือ LLM

เปรียบเทียบ:
1. User Query → Search Engine → แสดงรายการรถ
2. User Query → Search Engine → LLM → สรุป/เปรียบเทียบ/อธิบาย

ช่วยตอบว่า LLM เพิ่มประโยชน์ด้าน Query Understanding, การจัดอันดับ, การเปรียบเทียบ หรือการสรุปมากน้อยเพียงใด

---

## 4. Evaluation Plan

ควรกำหนด Evaluation ตั้งแต่ต้น ไม่ควรรอให้พัฒนาระบบเสร็จแล้วค่อยคิดว่าจะวัดอะไร

### 4.1 Retrieval Quality

วัดว่าระบบค้นพบประกาศที่ตรงกับความต้องการและจัดอันดับได้ดีเพียงใด

Metrics ที่ควรศึกษา:
- **Precision@K:** ในผลลัพธ์ K รายการ มีรายการที่เกี่ยวข้องกี่ส่วน
- **Recall@K:** จากรายการที่เกี่ยวข้องทั้งหมด ระบบค้นพบได้กี่ส่วน
- **NDCG@K:** คุณภาพการจัดอันดับ โดยให้ความสำคัญกับรายการที่เกี่ยวข้องและอยู่ลำดับต้น
- **MRR:** ลำดับของผลลัพธ์ที่เกี่ยวข้องรายการแรก

ต้องสร้าง Ground Truth หรือชุดคำตอบอ้างอิงที่มนุษย์ตรวจสอบแล้ว และกำหนดเกณฑ์ relevance ให้ชัดเจน

### 4.2 Data Freshness

วัดอายุและความถูกต้องของข้อมูล ณ เวลาที่ค้นหา

ข้อมูลที่ควรเก็บ:
- `published_at`
- `fetched_at`
- `last_seen_at`
- `last_updated_at`
- `listing_status`
- `status_checked_at`

แนวทางประเมิน:
- อายุของข้อมูล ณ เวลาค้นหา
- สัดส่วนประกาศที่ยังเข้าถึงได้
- สัดส่วนประกาศที่สถานะยังถูกต้อง
- ความล่าช้าระหว่างการเปลี่ยนแปลงที่ต้นทางกับเวลาที่ระบบตรวจพบ

ควรแยก “วันที่ประกาศ” ออกจาก “เวลาที่ระบบพบประกาศ” และ “เวลาที่ตรวจสอบสถานะล่าสุด”

### 4.3 Performance

Metrics:
- **End-to-end Response Time:** เวลาตั้งแต่รับ Query จนส่งผลลัพธ์
- **Stage Latency:** เวลาของแต่ละขั้นตอน เช่น Query Understanding, Retrieval, Processing และ LLM Generation
- **Throughput:** จำนวน Query ที่รองรับได้ต่อช่วงเวลา
- **Failure Rate:** สัดส่วนคำขอที่ล้มเหลวหรือได้ผลลัพธ์ไม่ครบ

ควรรายงานค่าเฉลี่ยและ Percentiles เช่น p50, p95 และ p99 ไม่ควรรายงานเฉพาะค่าเฉลี่ย

### 4.4 Cost & Resource Consumption

สิ่งที่ควรเก็บ:
- จำนวน HTTP/API Requests ที่ได้รับอนุญาต
- ปริมาณข้อมูลรับส่ง
- CPU / RAM Usage
- Database Storage
- LLM Input / Output Tokens
- LLM API Cost
- จำนวนการเรียก Tool ต่อ Query
- ค่าใช้จ่ายต่อ Query
- ค่าใช้จ่ายต่อรอบการเก็บข้อมูล

ควรแยกต้นทุนคงที่ (เช่น การตั้งระบบและ Storage) กับต้นทุนผันแปร (เช่น API Calls และ LLM Tokens) และกำหนดหน่วยเปรียบเทียบให้เหมือนกัน

### 4.5 Answer Quality

ประเมินคำตอบที่ผู้ใช้เห็น เช่น:
- Correctness
- Relevance
- Completeness
- Groundedness / Faithfulness
- Source Attribution
- ความสามารถในการแจ้งว่าข้อมูลไม่เพียงพอ

ควรมี Human Evaluation โดยใช้ rubric เดียวกัน และไม่ให้ผู้ประเมินทราบว่าเป็นผลจากระบบใดหากทำได้

---

## 5. Data Model / Unified Schema เบื้องต้น

ข้อมูลจากแต่ละแหล่งมีโครงสร้างไม่เหมือนกัน จึงต้องออกแบบ Canonical Schema เพื่อให้เปรียบเทียบกันได้

ตัวอย่าง Field:

| Field | คำอธิบาย |
|---|---|
| `listing_id` | รหัสประกาศภายในระบบ |
| `source` | แหล่งข้อมูล เช่น one2car, taladrod, facebook |
| `source_listing_id` | รหัสประกาศจากต้นทาง ถ้ามี |
| `brand` | ยี่ห้อรถ |
| `model` | รุ่นรถ |
| `submodel` | รุ่นย่อย ถ้ามี |
| `year` | ปีรถ โดยต้องกำหนดความหมายให้ชัด |
| `price` | ราคาในรูปแบบตัวเลข |
| `mileage` | เลขไมล์และหน่วย |
| `transmission` | ระบบเกียร์ |
| `fuel_type` | ประเภทเชื้อเพลิง |
| `location` | พื้นที่ของรถ |
| `published_at` | วันที่ประกาศ ถ้าทราบ |
| `fetched_at` | เวลาที่ระบบดึงข้อมูล |
| `last_seen_at` | เวลาล่าสุดที่ระบบพบประกาศ |
| `last_updated_at` | เวลาที่ตรวจพบการเปลี่ยนแปลง |
| `listing_status` | สถานะ เช่น active, unavailable, unknown |
| `listing_url` | URL ต้นทาง |
| `raw_data_reference` | ที่อ้างอิงข้อมูลดิบ หากได้รับอนุญาตให้เก็บ |

ประเด็นที่ต้องกำหนด:
- ปีรถหมายถึงปีผลิต ปีจดทะเบียน หรือปีรุ่น
- ราคาต้องเก็บเป็นตัวเลขและสกุลเงินที่ชัดเจน
- เลขไมล์ต้องเก็บหน่วยมาตรฐาน
- ค่า Missing ต้องไม่ถูกแทนด้วยค่าที่ทำให้เข้าใจผิด
- ต้องแยกข้อมูลที่ผู้ขายระบุออกจากค่าที่ระบบอนุมาน
- ต้องเก็บแหล่งที่มาเพื่อให้ตรวจสอบย้อนกลับได้

### Duplicate Listing Detection

รถคันเดียวกันอาจถูกประกาศซ้ำในเว็บไซต์เดียวกันหรือหลายเว็บไซต์ ควรศึกษา:
- Exact matching จาก URL หรือ Source Listing ID
- Matching จากยี่ห้อ รุ่น ปี ราคา เลขไมล์ และพื้นที่
- Fuzzy matching สำหรับข้อความที่สะกดต่างกัน
- การใช้รูปภาพเป็นสัญญาณเสริม เฉพาะเมื่อมีสิทธิ์และความเหมาะสม

ไม่ควรรวมประกาศเป็นรายการเดียวโดยอัตโนมัติหากหลักฐานไม่เพียงพอ ควรเก็บความเชื่อมั่นหรือสถานะการจับคู่ไว้ด้วย

---

## 6. Technology Candidates

รายการต่อไปนี้เป็นตัวเลือกสำหรับศึกษา ไม่ใช่ข้อบังคับให้ใช้ทั้งหมด

| Component | Candidate Technologies | หน้าที่ |
|---|---|---|
| Backend API | Python, FastAPI | ให้บริการ Search API |
| Data Access | HTTP client / Approved APIs | เข้าถึงข้อมูลตามสิทธิ์ |
| HTML Parsing | BeautifulSoup | Parse HTML ในกรณีที่ได้รับอนุญาต |
| Browser Automation | Playwright | ใช้กับหน้าเว็บที่จำเป็นและได้รับอนุญาต |
| Orchestration | Prefect / Apache Airflow | จัดการ Workflow และ Schedule |
| Database | PostgreSQL | เก็บข้อมูลประกาศและ Metadata |
| Search | PostgreSQL FTS / Elasticsearch / OpenSearch | ค้นหาข้อความและกรองข้อมูล |
| Cache | Redis | Cache ผลลัพธ์หรือข้อมูลที่เหมาะสม |
| LLM | OpenAI / Gemini / Claude APIs | Query Understanding และ Answer Generation |
| Evaluation | Python, Pandas, Scikit-learn | วิเคราะห์ผลการทดลอง |

**ข้อเสนอสำหรับ Prototype:** เริ่มจาก Python + FastAPI + PostgreSQL และ Search แบบพื้นฐานก่อน เพิ่มเครื่องมืออื่นเมื่อมีเหตุผลจากผลการทดลอง ไม่ควรเพิ่มความซับซ้อนโดยยังไม่มีความจำเป็น

---

## 7. Learning Roadmap

### 7.1 Web Technology & Data Access
- HTTP Request / Response
- HTML / DOM
- CSS Selector
- JSON และ REST API
- Pagination
- Authentication / Authorization
- Robots Exclusion Protocol (`robots.txt`)
- Terms of Use และข้อจำกัดการใช้ข้อมูล
- Rate Limits และการจัดการข้อผิดพลาด

### 7.2 Data Engineering
- ETL / ELT
- Data Cleaning และ Normalization
- Incremental Extraction
- Scheduling / Orchestration
- Data Validation
- Deduplication
- Data Lineage / Provenance
- Logging และ Monitoring
- Retry / Idempotency

### 7.3 Database & Information Retrieval
- Relational Database Design
- SQL และ Indexing
- PostgreSQL Full-text Search
- Elasticsearch / OpenSearch
- Filtering และ Ranking
- Query Expansion
- Hybrid Search
- Vector Search และข้อจำกัดของ Semantic Retrieval

### 7.4 LLM Engineering
- LLM APIs
- Prompt Design
- Function Calling / Tool Calling
- Structured Outputs
- Context Window และ Token Usage
- Retrieval-Augmented Generation (RAG)
- Reranking
- Grounded Answer Generation
- Model-specific API differences

### 7.5 Evaluation & Experimental Design
- Ground Truth Construction
- Relevance Judgement
- Precision / Recall / NDCG / MRR
- Latency Benchmarking
- Cost Measurement
- Human Evaluation Rubrics
- Reproducibility
- Statistical Comparison และการรายงานความไม่แน่นอน

---

## 8. Research Topics ที่ควรศึกษาเพิ่มเติม

รายการนี้เป็น Research Backlog ที่ควรทำก่อนหรือระหว่างการพัฒนา โดยเรียงตามความสำคัญ

### Priority 0 — ต้องตอบก่อนเริ่มเก็บข้อมูลจริง

1. **Data Access Permission & Platform Policies**
   - Terms of Use ของ One2car และ Taladrod
   - `robots.txt` และนโยบายการเข้าถึงเว็บไซต์
   - มี API หรือช่องทางขอข้อมูลอย่างเป็นทางการหรือไม่
   - เงื่อนไขของ Meta สำหรับ Automated Data Collection
   - การเข้าถึง Facebook Group ผ่านช่องทางที่ได้รับอนุญาต
   - การขออนุญาตจากผู้ดูแลกลุ่มหรือผู้ให้บริการ หากจำเป็น

2. **Privacy & PDPA**
   - ข้อมูลใดเป็นข้อมูลส่วนบุคคล
   - จำเป็นต้องเก็บชื่อ เบอร์โทร หรือข้อมูลผู้ขายหรือไม่
   - วัตถุประสงค์และฐานทางกฎหมายในการประมวลผล
   - การลดข้อมูลที่เก็บ (Data Minimization)
   - Retention Period, Access Control และการลบข้อมูล
   - การจัดการรูปภาพและข้อความที่อาจมีข้อมูลส่วนบุคคล

3. **Source Feasibility Study**
   - แต่ละแหล่งมีข้อมูลอะไรให้เข้าถึงได้
   - มี Search Endpoint, API หรือ Export ที่ได้รับอนุญาตหรือไม่
   - ข้อมูลมี Pagination หรือข้อจำกัดอย่างไร
   - ข้อมูลเปลี่ยนแปลงบ่อยเพียงใด
   - มีข้อจำกัดด้านภาษา รูปแบบราคา ปีรถ และเลขไมล์หรือไม่

### Priority 1 — ออกแบบระบบและการทดลอง

4. **Incremental Data Collection**
   - จะรู้ได้อย่างไรว่าประกาศใหม่หรือเปลี่ยนแปลง
   - ใช้ Source ID, Timestamp หรือ Checkpoint อย่างไร
   - จะตรวจจับประกาศที่หายไปหรือถูกปิดได้อย่างไร
   - กำหนดรอบ Update ตามความสามารถและข้อกำหนดของแต่ละแหล่งอย่างไร

5. **Data Freshness Model**
   - นิยามคำว่า Fresh สำหรับ use case นี้
   - กำหนด Maximum Data Age ตามประเภทข้อมูล
   - วัดเวลาตั้งแต่ประกาศเปลี่ยนแปลงจนระบบตรวจพบ
   - จัดการข้อมูลที่ไม่สามารถตรวจสอบสถานะได้อย่างไร

6. **Car Listing Data Standardization**
   - มาตรฐานยี่ห้อ รุ่น รุ่นย่อย และปีรถ
   - ปีผลิตเทียบกับปีจดทะเบียน
   - ราคาและหน่วยเลขไมล์
   - การแปลงข้อความอิสระเป็น Field ที่ค้นหาได้
   - การจัดการข้อมูลหายหรือข้อมูลขัดแย้ง

7. **Entity Resolution / Duplicate Detection**
   - วิธีระบุว่าประกาศสองรายการเป็นรถคันเดียวกันหรือไม่
   - วิธีแยกประกาศซ้ำจากการลงขายซ้ำจริง
   - การประเมิน Precision / Recall ของระบบจับคู่รายการซ้ำ

8. **Search & Ranking**
   - Exact Filtering เทียบกับ Semantic Search
   - Full-text Search
   - Hybrid Retrieval
   - Ranking Features เช่น ราคา ปี เลขไมล์ และความครบถ้วน
   - การจัดการคำค้นภาษาไทยและชื่อรุ่นรถที่มีหลายรูปแบบ

9. **LLM Tool Calling Reliability**
   - โมเดลแปลงภาษาธรรมชาติเป็นเงื่อนไขค้นหาได้ถูกต้องแค่ไหน
   - เลือก Tool และส่ง Parameters ถูกต้องหรือไม่
   - จัดการกรณีไม่พบข้อมูลหรือ Tool ล้มเหลวอย่างไร
   - บังคับให้คำตอบอ้างอิงเฉพาะข้อมูลที่ Retrieval คืนมาได้อย่างไร

10. **Benchmark Design**
    - ออกแบบชุด Query ที่ครอบคลุมกรณีทั่วไปและกรณียาก
    - สร้าง Ground Truth อย่างเป็นระบบ
    - กำหนด K และ Relevance Judgement
    - ควบคุมเวลาทดลองและสภาพแวดล้อม
    - ทำซ้ำการทดลองและรายงาน p50 / p95 / p99

### Priority 2 — เพิ่มความลึกของงาน

11. **Cache Strategy & Cache Invalidation**
    - Cache อะไรได้บ้าง
    - TTL ควรขึ้นกับประเภทข้อมูลหรือไม่
    - จะทำอย่างไรเมื่อราคาหรือสถานะประกาศเปลี่ยน

12. **Fault Tolerance**
    - Partial Results เมื่อบาง Source ใช้งานไม่ได้
    - Timeout และ Retry Policy
    - Circuit Breaker
    - การรายงานแหล่งข้อมูลที่ค้นหาไม่สำเร็จ

13. **Observability**
    - Structured Logging
    - Metrics และ Tracing
    - ติดตามเวลาของแต่ละ Pipeline Stage
    - ตรวจสอบความผิดพลาดและต้นทุนต่อ Query

14. **Scalability & Load Testing**
    - Concurrent Users
    - Throughput
    - Database Query Performance
    - Queue และ Worker เมื่อจำเป็น

15. **LLM Cost and Model Comparison**
    - Token Cost
    - จำนวน Tool Calls
    - ความเร็วและคุณภาพของแต่ละโมเดล
    - การตั้งค่าให้เปรียบเทียบอย่างเป็นธรรม

16. **Security**
    - API Key Management
    - Secrets ไม่ควรอยู่ใน Source Code
    - Input Validation
    - Prompt Injection จากข้อความประกาศหรือข้อมูลภายนอก
    - การแยกข้อมูลที่ดึงมาเป็น Untrusted Data

---

## 9. Experimental Design ที่ควรเตรียม

เพื่อให้การเปรียบเทียบยุติธรรม ควรเตรียมสิ่งต่อไปนี้

### 9.1 Query Test Set

สร้างชุดคำถามมาตรฐาน เช่น:
- ค้นหาตามยี่ห้อ รุ่น ปี และงบประมาณ
- ค้นหาตามเลขไมล์สูงสุด
- ค้นหาตามจังหวัด
- มีหลายเงื่อนไขในประโยคเดียว
- ใช้คำเรียกรุ่นรถหลายรูปแบบ
- เงื่อนไขขัดแย้งกัน
- คำถามที่ไม่มีผลลัพธ์
- คำถามที่ข้อมูลบาง Field ไม่มีในต้นทาง

### 9.2 Ground Truth

- กำหนดว่ารายการใดเกี่ยวข้องกับแต่ละ Query
- ใช้ผู้ประเมินและเกณฑ์เดียวกัน
- เก็บเวลาที่สร้าง Ground Truth
- ระบุข้อจำกัดว่า Ground Truth อาจเปลี่ยนตามสถานะประกาศ

### 9.3 Fair Comparison

- ใช้ Query เดียวกันกับทุก Approach
- ใช้ช่วงเวลาทดลองที่ใกล้เคียงกัน
- บันทึก Timestamp ของทุกการทดลอง
- บันทึก Model Name / Version และ Parameters
- กำหนด K เท่ากันเมื่อวัด Retrieval
- แยกการเปรียบเทียบ Web AI Baseline กับ API + Custom Tool
- รายงานกรณีที่ Source เข้าถึงไม่ได้อย่างโปร่งใส
- ทำซ้ำหลายรอบเมื่อผลลัพธ์มีความแปรปรวน

### 9.4 Suggested Result Table

| Approach | Precision@K | Recall@K | NDCG@K | p95 Latency | Cost / Query | Freshness |
|---|---:|---:|---:|---:|---:|---:|
| A: Scheduled DB | TBD | TBD | TBD | TBD | TBD | TBD |
| B: On-demand | TBD | TBD | TBD | TBD | TBD | TBD |
| C: Direct Web AI | TBD | TBD | TBD | TBD | TBD | TBD |
| D: LLM + Custom Tool | TBD | TBD | TBD | TBD | TBD | TBD |
| E: Hybrid | TBD | TBD | TBD | TBD | TBD | TBD |
| F/G: Search variants | TBD | TBD | TBD | TBD | TBD | TBD |

ไม่จำเป็นต้องใช้ทุก Metric กับทุก Approach หากไม่สามารถวัดได้อย่างเท่าเทียมกัน ให้ระบุ N/A พร้อมเหตุผล แทนการสร้างตัวเลขประมาณขึ้นมา

---

## 10. Proposed Project Phases

### Phase 1 — Research & Feasibility
- ยืนยันโจทย์และขอบเขตกับอาจารย์
- ตรวจสอบสิทธิ์เข้าถึงข้อมูลจากทั้ง 3 Sources
- ระบุ Use Cases และกลุ่มผู้ใช้
- สำรวจ Field ที่แต่ละแหล่งมีให้
- เลือก Metrics และออกแบบ Query Test Set เบื้องต้น
- สรุปความเสี่ยงและข้อจำกัด

**Deliverables:** Feasibility Report, Source Matrix, Initial Research Questions, Evaluation Plan

### Phase 2 — Data Foundation
- ทดลองเข้าถึงข้อมูลจากช่องทางที่ได้รับอนุญาต
- สร้าง Unified Schema
- พัฒนา Data Validation / Normalization
- วางแผน Duplicate Detection
- จัดเก็บข้อมูลและ Metadata ใน Database
- เพิ่ม Logging และ Timestamp

**Deliverables:** Data Schema, Sample Dataset, Data Pipeline Prototype, Data Quality Report

### Phase 3 — Retrieval & LLM
- พัฒนา Search API
- ทำ Query Understanding
- ทำ Search Tool สำหรับ LLM
- เชื่อมต่อ LLM APIs
- พัฒนา Approach ที่เลือก
- เพิ่ม Source Attribution และการจัดการ No Results

**Deliverables:** Search API, LLM Tool Integration, Working Prototype

### Phase 4 — Evaluation & Analysis
- สร้าง Ground Truth
- รันทดสอบทุก Approach
- เก็บ Quality, Freshness, Latency และ Cost
- วิเคราะห์ Trade-offs
- สรุปข้อจำกัดและแนวทางพัฒนาต่อ

**Deliverables:** Evaluation Dataset, Benchmark Results, Analysis, Final Report / Presentation

---

## 11. ข้อเสนอแนะสำหรับการเริ่มต้น

ไม่ควรเริ่มจากการพยายามเก็บข้อมูลจำนวนมากหรือทำ Scraper ทุกแหล่งให้เสร็จทันที ลำดับที่แนะนำคือ:

1. **ยืนยันโจทย์กับอาจารย์:** งานเน้นการเปรียบเทียบ Pipeline, การสร้างระบบ หรือทั้งสองอย่าง
2. **ตรวจสอบสิทธิ์การเข้าถึง:** โดยเฉพาะ Facebook Group และข้อกำหนดของแต่ละเว็บไซต์
3. **ทำ Source Feasibility Matrix:** ระบุว่าดึงอะไรได้ ผ่านช่องทางใด และมีข้อจำกัดอะไร
4. **กำหนด Use Cases และ Evaluation:** รู้ก่อนว่าระบบต้องตอบคำถามแบบใดและจะวัดผลอย่างไร
5. **สร้าง Schema และชุดข้อมูลทดลองขนาดเล็ก:** ใช้ข้อมูลที่ได้รับอนุญาต
6. **สร้าง Baseline Retrieval:** เริ่มจากการค้นหาแบบมีเงื่อนไขและแสดงผลโดยยังไม่ต้องใช้ LLM
7. **เพิ่ม LLM Tool Calling:** เมื่อ Retrieval พื้นฐานทำงานและประเมินได้แล้ว
8. **ค่อยเพิ่ม Scheduled / On-demand / Hybrid:** ตามแนวทางที่ต้องการเปรียบเทียบ

---

## 12. คำถามที่ยังต้องตัดสินใจ (Open Questions)

รายการนี้ยังไม่มีคำตอบและไม่ควรให้ AI สมมติคำตอบขึ้นเอง

- [ ] เป้าหมายหลักคือ Research, System Development หรือทั้งสองอย่าง?
- [ ] อาจารย์กำหนดให้ใช้ข้อมูลจริงจากทั้ง 3 Sources หรือไม่?
- [ ] มีหนังสืออนุญาตหรือช่องทาง API/ข้อมูลที่ได้รับอนุญาตหรือไม่?
- [ ] Facebook Group ที่จะใช้คือกลุ่มใด และใครเป็นผู้อนุมัติการเข้าถึง?
- [ ] ขนาดข้อมูลเป้าหมายเป็นหลักร้อย หลักพัน หรือมากกว่านั้น?
- [ ] ต้องการให้ User ใช้งานผ่าน Chatbot, ตาราง หรือทั้งสองแบบ?
- [ ] ต้องรองรับการค้นหาแบบภาษาไทยอย่างไร?
- [ ] ต้องเก็บประวัติราคาและสถานะประกาศหรือไม่?
- [ ] จะกำหนดนิยาม “ข้อมูลสดใหม่” อย่างไร?
- [ ] มีงบประมาณสำหรับ LLM API และ Infrastructure เท่าใด?
- [ ] ระยะเวลาและข้อกำหนดการส่งงานของอาจารย์เป็นอย่างไร?

---

## 13. Instructions for AI Assistant / Coding Agent

เมื่ออ่าน README นี้แล้ว ให้ปฏิบัติตามแนวทางต่อไปนี้:

1. อ่านเอกสารนี้เพื่อทำความเข้าใจบริบทก่อนเสนอ Architecture, เขียนโค้ด หรือวางแผนงาน
2. แยก **ข้อเท็จจริงที่ยืนยันแล้ว**, **สมมติฐาน**, **ข้อเสนอแนะ** และ **คำถามที่ยังเปิดอยู่** ออกจากกัน
3. ห้ามสมมติว่าเว็บไซต์หรือ Facebook อนุญาตให้ Scrape หรือเข้าถึงข้อมูลอัตโนมัติได้
4. ห้ามเสนอวิธีหลบ CAPTCHA, ระบบป้องกัน Bot, Login Controls, Rate Limits หรือมาตรการควบคุมการเข้าถึง
5. หากยังไม่ยืนยันสิทธิ์การเข้าถึง ให้เสนอช่องทางที่ได้รับอนุญาต เช่น API, การขออนุญาต, Dataset ที่ได้รับอนุญาต หรือข้อมูลจำลองสำหรับทดสอบ
6. อย่าเริ่มจากการสร้างระบบขนาดใหญ่ ให้เสนอ MVP และเหตุผลของแต่ละองค์ประกอบก่อน
7. อย่าเลือกเทคโนโลยีเพียงเพราะเป็นที่นิยม ให้เชื่อมโยงการเลือกกับ Requirements และ Evaluation
8. ทุกข้อมูลประกาศควรเก็บ Source Attribution และ Timestamp ที่จำเป็น
9. ห้ามสร้าง Ground Truth, ผลการทดลอง, ราคา, สถานะประกาศ หรือ Metrics ขึ้นมาเอง
10. เมื่อเสนอการทดลอง ให้ระบุ Independent Variables, Controlled Variables, Metrics และข้อจำกัด
11. เมื่อเขียนโค้ด ให้แยก Source Adapter, Normalization, Retrieval, LLM Integration และ Evaluation ออกจากกันเท่าที่เหมาะสม
12. ให้ความสำคัญกับ Privacy, Data Minimization, Secret Management และการป้องกัน Prompt Injection จากข้อมูลภายนอก
13. หากข้อมูลใน README ไม่เพียงพอ ให้ถามคำถามที่จำเป็นก่อนตัดสินใจเรื่องสำคัญ แทนการเดา

### Expected first response from the AI

หลังอ่าน README แล้ว ให้ตอบกลับเป็น:
1. สรุปความเข้าใจโปรเจกต์แบบย่อ
2. แยกสิ่งที่ทราบแล้ว / สิ่งที่ยังไม่ยืนยัน
3. ระบุ Research ที่ควรทำก่อนเป็นลำดับแรก
4. เสนอ MVP ที่เล็กที่สุดซึ่งยังตอบโจทย์การทดลองได้
5. ระบุคำถามสำคัญที่ต้องถามทีม/อาจารย์

**อย่าเพิ่งเริ่มเขียน Scraper หรือโค้ดเชื่อมต่อเว็บไซต์ จนกว่าจะตรวจสอบช่องทางและสิทธิ์การเข้าถึงข้อมูลแล้ว**

---

## 14. Suggested Reference Topics

เมื่อเริ่ม Research ให้ค้นจากเอกสารทางการและแหล่งที่เชื่อถือได้เป็นหลัก:

- One2car Terms / Privacy / Robots Policy / ช่องทางติดต่อ
- Taladrod Terms / Privacy / Robots Policy / ช่องทางติดต่อ
- Meta Automated Data Collection Terms และเอกสาร Facebook/Meta Platform
- กฎหมายคุ้มครองข้อมูลส่วนบุคคลของไทย (PDPA) และคำแนะนำจากหน่วยงานที่เกี่ยวข้อง
- HTTP Semantics และ Robots Exclusion Protocol (RFC 9309)
- PostgreSQL Full Text Search Documentation
- Elasticsearch / OpenSearch Search Documentation
- OpenAI, Google Gemini และ Anthropic API / Tool Calling Documentation
- Information Retrieval Evaluation: Precision, Recall, MRR, NDCG
- RAG Evaluation และแนวทาง Human Evaluation

ควรบันทึกชื่อเอกสาร URL วันที่เข้าถึง สรุปสาระสำคัญ และผลกระทบต่อการออกแบบโปรเจกต์ไว้ใน Research Log

---

## 15. Glossary

| Term | ความหมายโดยย่อ |
|---|---|
| Data Acquisition | การได้มาซึ่งข้อมูลจากแหล่งต่าง ๆ |
| Extraction | การดึงข้อมูลออกจากแหล่งต้นทาง |
| ETL | Extract, Transform, Load |
| Incremental Update | การดึงเฉพาะข้อมูลใหม่หรือข้อมูลที่เปลี่ยน |
| Central Database | ฐานข้อมูลกลาง |
| On-demand | ทำงานเมื่อมีคำขอจากผู้ใช้ |
| Hybrid Pipeline | ผสมการใช้ข้อมูลที่เก็บไว้กับการค้นหาเพิ่มเติม |
| Data Freshness | ความใหม่/ความทันสมัยของข้อมูล |
| Retrieval | กระบวนการค้นคืนข้อมูล |
| Ranking | การจัดลำดับผลลัพธ์ |
| RAG | การให้ LLM สร้างคำตอบโดยอาศัยข้อมูลที่ค้นคืนมา |
| Tool Calling | ความสามารถของ LLM ในการเรียกใช้เครื่องมือภายนอก |
| Ground Truth | คำตอบอ้างอิงที่ใช้ประเมินระบบ |
| Precision@K | สัดส่วนผลลัพธ์ที่เกี่ยวข้องใน K อันดับแรก |
| Recall@K | สัดส่วนรายการที่เกี่ยวข้องซึ่งระบบค้นพบใน K อันดับแรก |
| NDCG@K | ตัวชี้วัดคุณภาพการจัดอันดับ |
| MRR | ตัวชี้วัดอันดับของผลลัพธ์ที่เกี่ยวข้องรายการแรก |
| Idempotency | การทำงานซ้ำโดยไม่ทำให้เกิดผลข้างเคียงซ้ำโดยไม่ตั้งใจ |
| Data Provenance | ที่มาและประวัติของข้อมูล |

---

**End of README — เอกสารนี้เป็นจุดเริ่มต้นสำหรับการ Research และออกแบบระบบ ไม่ใช่ข้อสรุป Architecture ขั้นสุดท้าย**
