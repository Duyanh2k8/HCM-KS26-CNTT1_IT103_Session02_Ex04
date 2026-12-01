# Kiểm thang chữ của biên lai điện tử cuối chuyến
### Bước 1: Tính tỷ lệ
|Tầng|Cỡ chữ|Line-height hiện tại|Tỷ lệ|Ngưỡng|Kết quả|
|---|---|---|---|---|---|
|H1|32px|36px|36/32=1.13|1.2-1.35|Trượt|
|H2|24px|40px|40/24=1.67|1.2-1.35|Trượt|
|H3|20px|28px|28/20=1.4|1.2-1.35|Trượt|
|Body|16px|20px|20/16=1.25|1.4-1.6|Trượt|
|Caption|12px|12px|12/12=1|1.4-1.6|Trượt|
### Bước 2: Chọn line-height mới
|Tầng|Phép tính|Khoảng cho phép|Chọn|Tỷ lệ|
|---|---|---|---|---|
|H1 (Trên 16px)|32x1.2= 38.4; 32x1.35= 43.2|39-43px|40px|1.25|
|H2 (Trên 16px)|24x1.2= 28.8; 24x1.35= 32.4|29-32px|30px|1.25|
|H3 (Trên 16px)|20x1.2= 24; 20x1.35= 27|24-27px|26px|1.3|
|Body (Dưới 16px)|16x1.4=22.4; 16x1.6= 25.6|22-25px|24px|1.5|
|Caption (Dưới 16px)|12x1.4= 16.8; 12x1.6= 19.2|16-19px|18px|1.5|
