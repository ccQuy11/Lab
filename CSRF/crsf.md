<img width="1207" height="743" alt="image" src="https://github.com/user-attachments/assets/10fe0bde-97e4-43aa-bb32-255bb9de6fb0" />

Trong cookie có cả cái csrfkey

<img width="1763" height="946" alt="image" src="https://github.com/user-attachments/assets/94d36b93-ae29-4a1a-b080-b47dc33caa61" />

Thử đổi riêng token csrf và csrfkey thì ko được, nhưng đổi cả token lẫn csrfkey thì được 

Vấn đề là làm sao để lấy được token của nạn nhân hoặc đưa token của mình vào. Nhìn vào cái tính năng search của bài, khi search thì cái req có chứa cookie

<img width="1553" height="622" alt="image" src="https://github.com/user-attachments/assets/46d99624-10b3-4087-b416-caa379e4f7df" />

Với cái này thì dùng loại inject đầu với payload ?search=123%3b%0d%0aSet-Cookie:%20csrfKey=h5Yivcx8d4wh2B6N1LIrqKnYHKagpeie, trong đây có đưa con trỏ về đầu bằng %0d và xuống dòng với %0a, cái này để set csrfkey cookie của nạn nhân thành cái giống với wiener

<img width="1683" height="987" alt="image" src="https://github.com/user-attachments/assets/65d47b82-d3d7-4987-82c5-2427e19f2f03" />

Tạo cái csrf PoC và sửa như này

<img width="1916" height="997" alt="image" src="https://github.com/user-attachments/assets/217ee030-7614-4ede-b0a2-8b675b877fac" />

Thử thì ko thấy solve nên tôi thêm vào cả Secure; HttpOnly vào để xem 

<img width="1557" height="633" alt="image" src="https://github.com/user-attachments/assets/aa664b86-196c-4ce4-8e80-0fac7387d24f" />

<img width="1811" height="973" alt="image" src="https://github.com/user-attachments/assets/169bfa4a-db1b-4187-a337-c9821a5bd240" />

Payload này sẽ đổi cookie của nạn nhân, cụ thể là csrfkey và token csrf, sau đó tự động đổi email 
