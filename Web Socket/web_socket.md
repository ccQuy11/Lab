<img width="1266" height="893" alt="image" src="https://github.com/user-attachments/assets/b21bf191-91c9-4ff8-8401-db05155b9bf5" />

Req live chat

<img width="1917" height="1006" alt="image" src="https://github.com/user-attachments/assets/9087cf9c-85a5-44ff-a646-fc72abc55017" />

Tôi test thử `<img src=1 onerror='alert(1)'>`

<img width="1917" height="908" alt="image" src="https://github.com/user-attachments/assets/6df637c8-e1b5-4b91-9c67-ca0e0532f31c" />

Không có phản hồi gì. Check lịch sử thì thấy nó đẫ bị mã hóa trước khi gửi lên server 

<img width="1796" height="711" alt="image" src="https://github.com/user-attachments/assets/da45d28a-910e-4b01-b99b-9afe08583cf2" />

Bật intercept lên thay đổi content xem thế nào 

<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/f07162d3-ce2a-4f3c-bd1f-265fa09dd212" />

----------------------------------

<img width="1385" height="881" alt="image" src="https://github.com/user-attachments/assets/96a9a4b3-a07e-49ec-85d2-89ce75688d9c" />

Live chat của web 

<img width="1913" height="997" alt="image" src="https://github.com/user-attachments/assets/4ccdf323-eb5b-4c77-892f-1bcf2a0739d6" />

Để ý thấy có cái READY, READY thường xuất hiện trong giao thức websockets, nó cho biết kết nối WebSockets đã được thiết lập thành công và máy chủ gửi thông tin khởi tạo về client

<img width="1908" height="732" alt="image" src="https://github.com/user-attachments/assets/414e2ae3-7014-4a84-aae3-e2ab1c4c2f98" />

Ném vào Repeater nó sẽ hiện lại toàn bộ lịch sử cuộc trò chuyện do server sẽ check cookie và gửi lại cuộc trò chuyện 

<img width="1917" height="945" alt="image" src="https://github.com/user-attachments/assets/7bf8b401-0484-4104-98d9-922222e7dff8" />

Viết 1 script gửi READY và trả về kết quả tại burp collaborator

<img width="1886" height="811" alt="image" src="https://github.com/user-attachments/assets/55938835-8180-4c13-8fe7-7bbf2dee03af" />

Res trả về 

<img width="1912" height="970" alt="image" src="https://github.com/user-attachments/assets/c38f5c55-7140-4a29-9bbc-e279180218de" />

Quay về live chat, thêm header Sec-WebSocket-Key, header này xác nhận client muốn nâng cấp kết nối từ HTTP sang WebSocket và tránh việc nâng cấp nhầm với các endpoint không hỗ trợ WebsSocket

<img width="1917" height="1013" alt="image" src="https://github.com/user-attachments/assets/7012555c-1986-4758-8292-54bf5b22cf2d" />

Hình như tôi nhầm đây mới là pass thì phải 

<img width="1897" height="826" alt="image" src="https://github.com/user-attachments/assets/ff3f71b1-254d-44e3-bdce-8d8b38ac98c2" />

<img width="1917" height="1036" alt="image" src="https://github.com/user-attachments/assets/016c0b8f-fd8f-403f-adf7-3e2f18ea4168" />

------------------------------

<img width="1422" height="817" alt="image" src="https://github.com/user-attachments/assets/a697513d-ba65-47cd-aebc-f65ee5391f48" />

Test thử  `<script>alert(1)</script>

<img width="1897" height="986" alt="image" src="https://github.com/user-attachments/assets/674efb2c-2af4-4487-b8e2-7f409f0c952f" />

<img width="1838" height="672" alt="image" src="https://github.com/user-attachments/assets/eea698f5-234c-4657-9d64-8aa8920f968f" />

Dính chưởng rồi. Này khả năng nó cấm alert() với onerror()

Quên trước đấy cần thêm cả header X-Forwarded-For: www.google.com  để kết nối lại, thêm cái này vào thì mọi req đều có x-forward-for:

<img width="1757" height="1037" alt="image" src="https://github.com/user-attachments/assets/2899456e-f191-42de-a125-e193f7d1dc46" />

Lại với payload `<img src=1 oNeRrOr=alert``1``>` để bypass, trong đó có 1 dấu backstick  chứ không phải 2

<img width="1917" height="1030" alt="image" src="https://github.com/user-attachments/assets/8216ba95-b1d4-4031-a23d-ea82bf201aa9" />

