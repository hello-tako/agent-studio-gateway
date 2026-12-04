# LUẬT KHOÁ — DỰ ÁN "LÀNG NGHỀ CODE TAY"

_Bản nguyên văn từ Bible seri. Mọi Muse sinh clip cho dự án này phải tuân thủ
100%. Không tự ý sửa chữ trong các khối khoá._

## 1. Cụm phong cách — NGUYÊN VĂN, đặt ở CUỐI mọi prompt video

```
Blocky voxel 3D animation, chunky cube-shaped characters and objects, matte plastic-like surfaces, soft warm lighting, playful stylized 3D render like a high-quality voxel cartoon, cinematic 16:9, no text, no watermark.
```

## 2. Thẻ khoá nhân vật — NGUYÊN VĂN, chèn đúng nhân vật xuất hiện trong đoạn

**Ông Cả Bàn (ONG):**
```
an elderly Vietnamese craftsman, 78 years old, thin, silver-white hair in a small topknot, round red-framed glasses, a long teal-green traditional robe with gold cloud embroidery on the cuffs
```

**Tí (TI):**
```
a 12-year-old Vietnamese boy with a round face and black bowl-cut hair, wearing an orange hoodie and a blue backpack
```

**Bà Hai (BAHAI):**
```
a cheerful elderly Vietnamese woman, 72 years old, grey hair in a bun with a small red flower pin, a purple traditional outfit with floral embroidery, a colorful beaded necklace, round cheerful face
```

**Tư QA (TUQA):**
```
a Vietnamese woman, 45 years old, black hair in a low ponytail, dark blue-framed glasses, an indigo-blue traditional outfit, holding a brass magnifying glass
```

**Anh Sáu (SAU):**
```
a Vietnamese man, 38 years old, short black hair, tan skin, a brown work jacket over a white t-shirt, a tool belt with coiled cables, a canvas shoulder bag
```

**Giám đốc (GIAMDOC):**
```
a Vietnamese man, 50 years old, slicked-back black hair with grey temples, a dark grey modern suit, thin silver-framed glasses, holding a sleek black tablet
```

**Cụ Tổ (CUTO) — chỉ là đạo cụ/thực thể, mô tả:**
```
an ancient beige server tower enshrined on a wooden altar, covered in moss, red paper talismans stuck on its case, incense sticks burning in front, small amber lights blinking slowly
```

## 3. Ảnh tham chiếu — CHỈ dùng bản NGANG

- Bộ ảnh chuẩn nằm trên Drive dự án: folder `Làng Nghề Code Tay/02 - Ảnh Tham
  Chiếu/ban-ngang-landscape/` (ong-ca-ban.png, ba-hai.png, ti-prompt.png,
  tu-qa.png, anh-sau.png, giam-doc.png, cu-to.png). Repo này không chứa file
  ảnh; Muse điều phối cấp quyền/đường lấy ảnh theo từng thẻ việc.
- **TUYỆT ĐỐI không dùng ảnh tham chiếu bản dọc** — ảnh dọc làm clip sinh ra bị
  dọc theo (672×1344), đã kiểm chứng và bị loại.

## 4. Đạo cụ khoá

- **Sổ Dòng:** cuốn sổ dày bìa ĐỎ.
- **Bàn phím của Ông Cả Bàn:** bàn phím cơ khổng lồ cổ xưa.
- **Tablet của Tí:** phát sáng, càng về cuối seri càng mờ/yếu pin dần.
- **Tablet của Giám đốc:** mỏng, ĐEN, hiện đại.
- Không để chữ đọc được xuất hiện trong bất kỳ khung hình nào.

## 5. Chuẩn clip đầu ra

- Độ phân giải 1280×720 (ngang 16:9), thời lượng ~10 giây/đoạn.
- Tên file chứa đúng mã đoạn (ví dụ `canh11-02-...`), định dạng mp4.
- Đoạn ghi "NỐI TIẾP": cùng bối cảnh và nhân vật như đoạn ngay trước, chỉ đổi
  góc máy (cận hơn hoặc rộng hơn), chuyển động tiếp nối tự nhiên — vì khi dựng
  sẽ nối bằng hòa tan 0,4 giây.
- Prompt mỗi đoạn = mô tả trong thẻ việc + thẻ khoá NGUYÊN VĂN của các nhân vật
  xuất hiện + cụm phong cách NGUYÊN VĂN ở cuối.
