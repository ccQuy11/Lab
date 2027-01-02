<img width="1286" height="595" alt="image" src="https://github.com/user-attachments/assets/c0088455-e228-4971-8c23-0331499b564f" />

Req của bài

<img width="1917" height="1058" alt="image" src="https://github.com/user-attachments/assets/b6ca59f2-8835-4630-9f97-0d8ba2c19309" />

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/081ccddd-9e90-4c4b-b2d0-3943fa89f874" />

Tôi nghĩ nếu muốn biết thông tin phiên bản bên thứ 3 của web thì tôi cần gây ra lỗi hoặc check thông tin src code 

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2e40dd3a-bca1-4707-a0fd-599e0b5680ef" />

Thay vì dùng số thì tôi dùng string 

<img width="1917" height="996" alt="image" src="https://github.com/user-attachments/assets/06680e91-4445-483b-a4ab-639114ceb2b5" />

<img width="1917" height="956" alt="image" src="https://github.com/user-attachments/assets/90818c81-47da-4110-8252-3545cb00d4f9" />

--------------------------

<img width="1917" height="1051" alt="image" src="https://github.com/user-attachments/assets/ca9c4e0c-cd18-44de-b5b6-391fd5d21835" />

Tôi dùng Discover Content để quét hết tất cả site trong trang web này 

Trong lúc đợi tôi ngồi đọc src thì thấy hiện ra 1 cái tên `<!-- <a href=/cgi-bin/phpinfo.php>Debug</a> -->`

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/67872597-ab2a-484f-9137-1366eff21593" />

Truy cập thì nó ra SECRET_KEY

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/c11f4fbc-de33-4c08-b5d3-75ea80e9e686" />

-------------------------

<img width="1326" height="797" alt="image" src="https://github.com/user-attachments/assets/e78c597f-50ce-4c0e-b540-e119382b5f4a" />

Quét file thì có 1 file /backup. Trong này có ProductTemplate.java.bak

<img width="1913" height="1077" alt="image" src="https://github.com/user-attachments/assets/ba9eaab1-2b14-440a-979e-32cacf66f5fa" />

File này lộ src code

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f9fe835a-61d1-438b-b5fb-c018b60514a4" />

---------------------------

<img width="1311" height="622" alt="image" src="https://github.com/user-attachments/assets/cbcda6bb-9b85-4020-8494-eca4d527b767" />

Khi log với vai trò wiener

<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/673ecdc7-dc07-4f34-8380-abcc40edd6e4" />

Tôi log vào /admin không được, server yêu cầu `Admin interface only available to local users`

<img width="1917" height="1001" alt="image" src="https://github.com/user-attachments/assets/860a9f72-15c8-457d-851a-42b239b4f05c" />

Tôi dùng TRACE để gửi req, khi client gửi một yêu cầu TRACE, server sẽ phản hồi chính xấc nội dung của yêu cầu đó, giúp kiểm tra xem có bất kì sự thay đổi nào trong quá trình truyền tải hay không, và để ý res có `X-Custom-IP-Authorization: 14.191.161.79`

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2709e802-43a1-47c2-b354-8573d87b540c" />

Khi thêm X-Custom-IP-Authorization: 14.191.161.79 và đổi localhost là 127.0.0.1 thì vào được admin panel 

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f5a9a4e7-182f-49f0-8c3f-ed3b4d701555" />

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/3eaf77cb-541d-42fa-9ad1-f03f8eae0a9d" />

-------------------------

<img width="1282" height="642" alt="image" src="https://github.com/user-attachments/assets/99aad90c-2e7b-430e-aba9-1ddc2a5b907c" />

Bài này có nhắc với version control history, tôi search thử thì ra cái này 

<img width="852" height="663" alt="image" src="https://github.com/user-attachments/assets/e86cbb8c-d230-42fa-8e98-5e5f72e3c369" />

 Đọc thêm thì biết được là thêm cái .git vào là được 

 <img width="1917" height="1071" alt="image" src="https://github.com/user-attachments/assets/da610f82-5310-4487-8867-c56f4ae92570" />

Tôi dùng `wget --mirror https://0aa400bc0461e09d805a307900e100d8.web-security-academy.net/.git` để tải cái .git về máy 

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/eee97756-f9c8-4082-9088-27ab4ea6c8c6" />

Check log thì password admin đã bị xóa 

<img width="1917" height="360" alt="image" src="https://github.com/user-attachments/assets/18b5c6fa-9f62-45ba-9125-a04baed2c358" />

Lệnh git checkout 430d4a22e6994826951122cfe9000b56f2bf3310 quay lại hành động Add Skeleton admin panell, sau đó ls thấy có admin.conf

<img width="1917" height="1023" alt="image" src="https://github.com/user-attachments/assets/556964a7-6345-41ed-909d-b7c62bc3d861" />

Lấy được mật khẩu admin

<img width="1515" height="98" alt="image" src="https://github.com/user-attachments/assets/f5efffa8-5192-4e47-8aea-1856e204dabf" />

