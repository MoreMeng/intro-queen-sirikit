# Queen Sirikit Intro Modal

Landing page แสดงผล Modal ภาพพระบรมราชินีเมื่อเปิดหน้าเว็บครั้งแรก พร้อมระบบ Session Storage ที่จดจำว่าผู้ใช้เคยเห็น Modal แล้ว

## 📋 คุณสมบัติ (Features)

- ✅ Modal Popup แสดงภาพเต็มหน้าจอเมื่อเปิดหน้าเว็บครั้งแรก
- ✅ Session Storage บันทึกสถานะการแสดง Modal (แสดงครั้งเดียวต่อ 1 Session)
- ✅ Fade In/Out Animation ที่ลื่นไหล
- ✅ Scale Animation สำหรับภาพ
- ✅ Responsive Design รองรับทุกขนาดหน้าจอ (Desktop, Tablet, Mobile)
- ✅ ปิด Modal ได้ 2 วิธี: คลิกที่ไหนก็ได้ หรือกด ESC
- ✅ ข้อความแนะนำการปิด Modal

## 📁 โครงสร้างไฟล์

```
intro-queen-sirikit/
├── index.html              # ไฟล์หลัก Landing Page
├── images/                 # โฟลเดอร์เก็บภาพ
│   └── queen-sirikit-2025.jpg
└── README.md              # ไฟล์เอกสารนี้
```

## 🚀 การติดตั้งและใช้งาน

### วิธีที่ 1: ใช้งานแบบ Standalone
1. คัดลอกไฟล์ `index.html` ไปยังโฟลเดอร์เว็บของคุณ
2. สร้างโฟลเดอร์ `images/`
3. วางไฟล์ภาพของคุณในโฟลเดอร์ `images/`
4. เปิดไฟล์ `index.html` ในเบราว์เซอร์

### วิธีที่ 2: ใช้กับเว็บไซต์ที่มีอยู่แล้ว
คุณสามารถนำโค้ดบางส่วนไปใช้กับเว็บไซต์ของคุณได้

## 🎨 การปรับแต่งและดัดแปลง

### 1. เปลี่ยนภาพที่แสดงใน Modal

**ส่วนที่ต้องแก้:**
```html
<img src="images/queen-sirikit-2025.jpg" alt="Queen Sirikit 2025" class="center-block intro-img">
```

**วิธีแก้:**
- เปลี่ยน `src="images/ชื่อไฟล์ของคุณ.jpg"` เป็นภาพที่ต้องการ
- เปลี่ยน `alt="คำอธิบายภาพ"` เป็นคำอธิบายที่เหมาะสม

---

### 2. เปลี่ยนข้อความหัวเรื่องและเนื้อหา

**ส่วนที่ต้องแก้:**
```html
<div class="content">
    <h1>สมเด็จพระนางเจ้าสิริกิติ์ พระบรมราชินีนาถ พระบรมราชชนนีพันปีหลวง</h1>
    <p>ข้าพระพุทธเจ้า ขอน้อมเกล้าน้อมกระหม่อมถวายความอาลัย<br>
       แด่สมเด็จพระนางเจ้าสิริกิติ์ พระบรมราชินีนาถ พระบรมราชชนนีพันปีหลวง<br>
       ผู้ทรงเป็นมารดาแห่งแผ่นดิน และเป็นที่รักยิ่งของปวงชนชาวไทยทั้งมวล<br>
       ขอพระองค์ท่านเสด็จสู่สวรรคาลัย และจงดำรงมั่นคงในดวงใจของข้าพระพุทธเจ้าตลอดไป</p>
</div>
```

**วิธีแก้:**
- แก้ไขข้อความใน `<h1>` และ `<p>` ตามต้องการ
- ใช้ `<br>` เพื่อขึ้นบรรทัดใหม่

---

### 3. ปรับสีพื้นหลัง

**ส่วนที่ต้องแก้:**
```css
body {
    background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
}
```

**ตัวอย่างสีที่แนะนำ:**
```css
/* สีน้ำเงิน-ม่วง */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* สีดำ-เทา (เหมาะสำหรับไว้ทุกข์) */
background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);

/* สีชมพู-ส้ม */
background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);

/* สีเขียว-ฟ้า */
background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
```

---

### 4. ปรับสีพื้นหลัง Modal

**ส่วนที่ต้องแก้:**
```css
#modal {
    background: linear-gradient(189deg, rgba(30, 30, 30, 1) 0%, rgba(60, 60, 60, 1) 100%);
}
```

**วิธีแก้:**
- เปลี่ยนค่า `rgba(30, 30, 30, 1)` เป็นสีที่ต้องการ
- หรือใช้สีเดียว: `background: rgba(0, 0, 0, 0.9);` (สีดำโปร่งแสง 90%)

---

### 5. ปรับขนาดภาพใน Modal

**ส่วนที่ต้องแก้:**
```css
.intro-img {
    width: 85vw;        /* ความกว้าง 85% ของหน้าจอ */
    max-height: 90vh;   /* ความสูงสูงสุด 90% ของหน้าจอ */
}
```

**วิธีแก้:**
- เพิ่มขนาด: เปลี่ยนเป็น `width: 95vw;` และ `max-height: 95vh;`
- ลดขนาด: เปลี่ยนเป็น `width: 70vw;` และ `max-height: 80vh;`

---

### 6. ปรับความเร็ว Animation

**ส่วนที่ต้องแก้:**
```css
#modal {
    transition: opacity 0.3s ease;  /* Fade In/Out */
}

.intro-img {
    animation: scaleIn 0.5s ease-out;  /* Scale Animation */
}
```

**วิธีแก้:**
- เร็วขึ้น: เปลี่ยนเป็น `0.2s` หรือ `0.3s`
- ช้าลง: เปลี่ยนเป็น `0.8s` หรือ `1s`

---

### 7. เปลี่ยน Session Storage เป็น Local Storage

หาก**ต้องการให้ Modal แสดงครั้งเดียวถาวร** (จนกว่าจะล้าง Cache)

**ส่วนที่ต้องแก้:**
```javascript
const SESSION_KEY = 'modalShown';
const modalShown = sessionStorage.getItem(SESSION_KEY);
sessionStorage.setItem(SESSION_KEY, 'true');
```

**เปลี่ยนเป็น:**
```javascript
const SESSION_KEY = 'modalShown';
const modalShown = localStorage.getItem(SESSION_KEY);
localStorage.setItem(SESSION_KEY, 'true');
```

---

### 8. ตั้งเวลาให้ Modal แสดงหลังจากเปิดหน้า

**ส่วนที่ต้องแก้:**
```javascript
setTimeout(() => {
    modal.classList.add('show');
}, 100);  // แสดงหลังจาก 0.1 วินาที
```

**วิธีแก้:**
- แสดงทันที: เปลี่ยนเป็น `0`
- แสดงหลัง 2 วินาที: เปลี่ยนเป็น `2000`
- แสดงหลัง 5 วินาที: เปลี่ยนเป็น `5000`

---

### 9. ปิดการทำงาน Session Storage (แสดง Modal ทุกครั้ง)

**ลบหรือ Comment ส่วนนี้:**
```javascript
// const modalShown = sessionStorage.getItem(SESSION_KEY);
// if (!modalShown && modal && popup) {
```

**เปลี่ยนเป็น:**
```javascript
if (modal && popup) {
```

**และลบบรรทัดนี้:**
```javascript
// sessionStorage.setItem(SESSION_KEY, 'true');
```

---

## 🔧 การนำไปใช้กับเว็บไซต์ที่มีอยู่

### ขั้นตอนการนำโค้ดไปใช้:

#### 1. คัดลอกส่วน CSS ไปใส่ในไฟล์ CSS หรือ `<style>` ของคุณ

**คัดลอกส่วนนี้:**
```css
#modal {
    left: 0;
    top: 0;
    position: fixed;
    z-index: 9998;
    display: none;
    height: 100%;
    width: 100%;
    cursor: pointer;
    background: rgb(45, 45, 45);
    background: linear-gradient(189deg, rgba(30, 30, 30, 1) 0%, rgba(60, 60, 60, 1) 100%);
    opacity: 0;
    transition: opacity 0.3s ease;
}

#modal.show {
    display: block;
    opacity: 1;
}

#popup {
    z-index: 9999;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    padding: 0;
}

.intro-img {
    width: 85vw;
    height: auto;
    max-height: 90vh;
    object-fit: contain;
    margin: auto;
    -webkit-box-shadow: 12px -15px 99px -18px rgba(0, 0, 0, 0.75);
    -moz-box-shadow: 12px -15px 99px -18px rgba(0, 0, 0, 0.75);
    box-shadow: 12px -15px 99px -18px rgba(0, 0, 0, 0.75);
    animation: scaleIn 0.5s ease-out;
}

@keyframes scaleIn {
    from {
        transform: scale(0.8);
        opacity: 0;
    }
    to {
        transform: scale(1);
        opacity: 1;
    }
}

.close-hint {
    position: fixed;
    bottom: 30px;
    left: 50%;
    transform: translateX(-50%);
    color: rgba(255, 255, 255, 0.8);
    font-size: 1rem;
    z-index: 10000;
    animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
    0%, 100% {
        opacity: 0.6;
    }
    50% {
        opacity: 1;
    }
}

/* Responsive */
@media (min-width: 481px) and (max-width: 768px) {
    .intro-img {
        width: 88vw;
        max-height: 90vh;
    }
}

@media (min-width: 320px) and (max-width: 480px) {
    .intro-img {
        width: 90vw;
        max-height: 90vh;
    }
}
```

#### 2. คัดลอกส่วน HTML ไปใส่ก่อน `</body>`

**คัดลอกส่วนนี้:**
```html
<div id="modal">
    <div id="popup">
        <img src="images/your-image.jpg" alt="Your Image" class="intro-img">
    </div>
    <div class="close-hint">คลิกเพื่อปิด</div>
</div>
```

#### 3. คัดลอกส่วน JavaScript ไปใส่ก่อน `</body>` หรือในไฟล์ JS ของคุณ

**คัดลอกส่วนนี้:**
```javascript
document.addEventListener('DOMContentLoaded', () => {
    const modal = document.getElementById('modal');
    const popup = document.getElementById('popup');
    const SESSION_KEY = 'modalShown';

    // Check if modal has been shown in this session
    const modalShown = sessionStorage.getItem(SESSION_KEY);

    if (!modalShown && modal && popup) {
        // Show modal with fade in effect
        setTimeout(() => {
            modal.classList.add('show');
        }, 100);

        // Hide modal and popup on click
        const closeModal = () => {
            modal.classList.remove('show');

            // Wait for fade out animation to complete
            setTimeout(() => {
                modal.style.display = 'none';
                popup.style.display = 'none';
            }, 300);

            // Save to session storage
            sessionStorage.setItem(SESSION_KEY, 'true');
        };

        // Click anywhere to close
        modal.addEventListener('click', closeModal, { once: true });

        // Also support ESC key to close
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && modal.classList.contains('show')) {
                closeModal();
            }
        }, { once: true });
    }
});
```

---

## 💡 การทำงานของระบบ

### 1. เมื่อเปิดหน้าเว็บครั้งแรก

```
User เปิดหน้าเว็บ
    ↓
ตรวจสอบ sessionStorage.getItem('modalShown')
    ↓
ไม่พบค่า (null) → แสดง Modal
    ↓
Fade In Animation (opacity 0 → 1)
    ↓
Scale Animation (ภาพซูมเข้า)
    ↓
แสดงข้อความ "คลิกเพื่อปิด"
```

### 2. เมื่อผู้ใช้คลิกปิด Modal

```
User คลิกที่ Modal หรือกด ESC
    ↓
เรียกฟังก์ชัน closeModal()
    ↓
Fade Out Animation (opacity 1 → 0)
    ↓
ซ่อน Modal (display: none)
    ↓
บันทึกค่า sessionStorage.setItem('modalShown', 'true')
```

### 3. เมื่อ Refresh หน้าเว็บ (ภายใน Session เดียวกัน)

```
User กด F5 หรือ Refresh
    ↓
ตรวจสอบ sessionStorage.getItem('modalShown')
    ↓
พบค่า 'true' → ไม่แสดง Modal
    ↓
แสดงเฉพาะเนื้อหาหน้าเว็บ
```

### 4. เมื่อปิด Browser/Tab และเปิดใหม่

```
User ปิด Browser/Tab
    ↓
sessionStorage ถูกล้างอัตโนมัติ
    ↓
เปิดหน้าเว็บใหม่
    ↓
sessionStorage.getItem('modalShown') → null
    ↓
แสดง Modal อีกครั้ง (วนกลับไปขั้นตอนที่ 1)
```

---

## 🎯 Session Storage vs Local Storage

| คุณสมบัติ | Session Storage | Local Storage |
|----------|-----------------|---------------|
| **อายุการใช้งาน** | จนกว่าจะปิด Tab/Browser | ถาวร (จนกว่าจะล้าง Cache) |
| **การแชร์ข้อมูล** | แยกต่าง Tab | ใช้ร่วมกันทุก Tab |
| **ความเหมาะสม** | แสดง Modal ครั้งเดียวต่อ Session | แสดง Modal ครั้งเดียวถาวร |
| **การใช้งานปัจจุบัน** | ✅ กำลังใช้อยู่ | ❌ ไม่ได้ใช้ |

---

## 🐛 การแก้ไขปัญหาที่พบบ่อย

### ปัญหา: Modal ไม่แสดง
**วิธีแก้:**
1. เปิด Browser Console (F12) ดู Error
2. ตรวจสอบว่าไฟล์ภาพอยู่ในโฟลเดอร์ `images/` หรือไม่
3. ตรวจสอบว่า ID `modal` และ `popup` ไม่ซ้ำกับโค้ดอื่น

### ปัญหา: Modal แสดงทุกครั้งแม้จะกด Refresh
**วิธีแก้:**
1. ตรวจสอบว่าโค้ด `sessionStorage.setItem()` ทำงานหรือไม่
2. เปิด Developer Tools → Application/Storage → Session Storage
3. ตรวจสอบว่ามีค่า `modalShown: true` หรือไม่

### ปัญหา: ภาพไม่แสดง
**วิธีแก้:**
1. ตรวจสอบ path ของภาพ: `images/queen-sirikit-2025.jpg`
2. ตรวจสอบชื่อไฟล์ (case-sensitive)
3. ใช้ path แบบเต็ม: `/images/queen-sirikit-2025.jpg`

### ปัญหา: Animation ไม่ลื่นไหล
**วิธีแก้:**
1. ตรวจสอบ Browser รองรับ CSS Transition/Animation หรือไม่
2. ลองเพิ่ม vendor prefixes: `-webkit-`, `-moz-`
3. ลดความเร็ว animation: เปลี่ยน `0.3s` เป็น `0.5s`

---

## 📱 การทดสอบ Responsive

### Desktop (1920x1080)
- ภาพขนาด 85vw (กว้าง 1632px)
- แสดงเต็มหน้าจอสวยงาม

### Tablet (768x1024)
- ภาพขนาด 88vw (กว้าง 676px)
- ปรับขนาดอัตโนมัติ

### Mobile (375x667)
- ภาพขนาด 90vw (กว้าง 337px)
- แสดงผลเต็มหน้าจอ

---

## 🔒 ข้อควรระวัง

1. **z-index:** Modal ใช้ `z-index: 9998-10000` อาจชนกับ element อื่น
2. **ID Conflict:** ตรวจสอบว่า ID `modal` และ `popup` ไม่ซ้ำ
3. **Performance:** ภาพควรมีขนาดไม่เกิน 500KB เพื่อความเร็วในการโหลด
4. **Browser Support:** รองรับ Chrome, Firefox, Safari, Edge (เวอร์ชั่นใหม่)

---

## 📝 License

โค้ดนี้เป็น Open Source สามารถนำไปใช้ได้ฟรี แต่ขอให้เคารพลิขสิทธิ์ภาพที่นำไปใช้

---

## 👨‍💻 Support

หากพบปัญหาหรือต้องการความช่วยเหลือ:
- ตรวจสอบเอกสารนี้อีกครั้ง
- เปิด Browser Console (F12) เพื่อดู Error
- ทดสอบใน Browser อื่นเพื่อเปรียบเทียบ

---

## 🎉 ขอบคุณ

ขอบคุณที่ใช้โค้ดนี้ หวังว่าจะเป็นประโยชน์ในการพัฒนาเว็บไซต์ของคุณ! 🙏
