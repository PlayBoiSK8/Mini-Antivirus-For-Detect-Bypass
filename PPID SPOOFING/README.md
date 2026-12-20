

#  PPID Spoofing Challenge !

<p align="center">
&#x20; <img src="./pic/1.png" alt="1.png">
</p>

**Đề bài :** 
Mấy ông vừa ký 1 hợp đồng redteam giả lập với mục tiêu là công ty A. Qua kết quả recon , mấy ông biết được công ty A đang thuê 1 phần mềm bảo vệ. Và nó được cài cho toàn bộ máy tính của nhân viên, nhằm ngăn chặn mã độc ẩn mình. 

**Yêu cầu :** 
Hãy dùng kỹ thuật ppid spoofing để tạo PowerShell núp bên dưới các tiến trình hợp lệ mà không bị detect bởi con AV của tui ! (  sẽ có bản nâng cấp deep scan để chặn đứng tuyệt đối kỹ thuật đổ vỏ này ở đợt sau ; )

<p align="center">
&#x20; <img src="./pic/2.png" alt="2.png">
</p>

**Tips :**
1/ Có thể tăng độ khó tối đa với việc tưởng tượng là mấy ông sẽ chẳng biết được máy mục tiêu đang chạy những tiến trình nào trong tgian thực ^^ ( Tui sẽ lải nhải chi tiết ở writeup )
2/ Mấy ông cần có kinh nghiệm RE cơ bản để hiểu AV tui viết hoạt động như nào ( Sẽ rất dễ tìm ra điểm yếu vì tui newbie nên chẳng làm nó phức tạp đc hahaa )
3/ Có kiến thức lập trình ( điều mắc cừi là tui dev cái AV này, để rồi tái sử dụng lại code của chính AV khoảng 70% để viết PoC  ;”))  

**Lời cúi :**
Kỹ thuật này đã có từ lâu và đc tích hợp vào những tool như [Cobalt Strike](https://www.cobaltstrike.com/blog/cobalt-strike-3-8-whos-your-daddy). Có thể đã out meta ( tui ch đi làm nên kb còn ai dùng k ). Hi vọng những bài truyền tải kiến thức tiếp theo của tui sẽ thực tế hơn ^^ và writeup bài này sẽ được up kèm mã nguồn của AV lẫn PoC vài tuần nữa ^^

<p align="center">
&#x20; <img src="./pic/3.png" alt="3.png">
</p>