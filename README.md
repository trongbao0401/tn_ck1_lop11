<!DOCTYPE html>
<html lang="vi"><head><meta charset="utf-8"><title>Trắc nghiệm Lịch sử</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
:root{--bg:#f6f7fb;--c:#fff;--t:#1d2433;--b:#d8dce6;--ok:#d8f3e3;--okb:#1e9b5a;--no:#fde0e0;--nob:#d63b3b;--ac:#3563e9}
@media(prefers-color-scheme:dark){:root{--bg:#14171f;--c:#1e2330;--t:#e8ebf2;--b:#3a4154;--ok:#17402b;--no:#4a1f1f}}
body{margin:0;background:var(--bg);color:var(--t);font:16px/1.5 system-ui,sans-serif}
main{max-width:720px;margin:auto;padding:16px}
.bar{position:sticky;top:0;background:var(--bg);padding:8px 0;display:flex;justify-content:space-between;font-weight:600}
.q{background:var(--c);border:1px solid var(--b);border-radius:12px;padding:14px;margin:12px 0}
.q h3{margin:0 0 8px;font-size:16px}
.o{display:block;width:100%;text-align:left;background:var(--c);color:var(--t);border:1px solid var(--b);border-radius:8px;padding:9px 12px;margin:6px 0;font:inherit;cursor:pointer}
.o:hover:not(:disabled){border-color:var(--ac)}
.o.ok{background:var(--ok);border-color:var(--okb)}.o.no{background:var(--no);border-color:var(--nob)}
.m{margin-top:6px;font-weight:600}.m.ok{color:var(--okb)}.m.no{color:var(--nob)}
button.r{background:var(--ac);color:#fff;border:0;border-radius:8px;padding:8px 14px;font:inherit;cursor:pointer}
</style></head><body><main>
<h2>Trắc nghiệm Lịch sử</h2>
<div class="bar"><span id="p">Đã làm: 0/0</span><span id="s">Điểm: 0</span><button class="r" onclick="init()">Làm lại</button></div>
<div id="l"></div></main>
<script>
// Mỗi câu: ["Câu hỏi", ["A","B","C","D"], vị trí đáp án đúng (0=A, 1=B, 2=C, 3=D)]
const D=[
["Từ nửa sau thế kỉ XIX, nhân dân ba nước Đông Dương đấu tranh chống kẻ thù xâm lược nào?",["Anh","Pháp","Hà Lan","Tây Ban Nha"],1],
["Từ 1945 đến 1954, nhân dân ba nước Đông Dương đấu tranh chống kẻ thù chung là",["thực dân Pháp","thực dân Anh","đế quốc Mĩ","phát xít Nhật"],0],
["Kế sách nào của Ngô Quyền được nhà Tiền Lê kế thừa để đánh quân Tống (981)?",["Vườn không nhà trống","Tiên phát chế nhân","Đóng cọc trên sông Bạch Đằng","Đánh thành diệt viện"],2],
["Nguyên nhân chủ quan thắng lợi của các cuộc kháng chiến bảo vệ Tổ quốc trước CMT8 1945?",["Kẻ thù gặp khó khăn","Lực lượng quân sự ta mạnh hơn kẻ thù","Được bên ngoài ủng hộ to lớn","Mục đích kháng chiến của ta là chính nghĩa"],3],
["Tính chất chính nghĩa của chiến tranh bảo vệ Tổ quốc thể hiện chủ yếu qua",["mục đích chiến tranh","lực lượng tham gia","thành phần lãnh đạo","hình thức chiến tranh"],0],
["Từ thế kỉ XVI đến XIX, nhân dân In-đô-nê-xi-a chống thực dân nào?",["Pháp","Tây Ban Nha","Anh","Hà Lan"],3],
["Nguyên nhân khách quan khiến một số cuộc chiến tranh bảo vệ Tổ quốc trước 1945 thất bại?",["Sai lầm trong tổ chức, lãnh đạo","Tương quan lực lượng không có lợi cho Việt Nam","Không có giai cấp lãnh đạo","Không xây dựng khối đại đoàn kết"],1],
["Vị trí địa chiến lược của Việt Nam ở Đông Nam Á là",["Trục giao thông nối châu Á và châu Phi","Diện tích, dân số lớn nhất ĐNÁ","Cầu nối giữa Trung Quốc với ĐNÁ","Lãnh thổ gồm cả ĐNÁ lục địa và hải đảo"],2],
["Lý giải KHÔNG đúng về vị trí địa chiến lược của Việt Nam là",["Liền kề Trung Quốc, án ngữ biển Đông","Địa bàn tiền tiêu, cửa ngõ vào bán đảo Trung Ấn","Là trung tâm kinh tế - tài chính duy nhất của thế giới","Nằm trên tuyến giao thương lâu đời giữa các nước lớn"],2],
["Các cuộc khởi nghĩa thời Bắc thuộc đều diễn ra trong bối cảnh",["Nhân dân bị đồng hóa","Đất nước mất độc lập, tự chủ","Chính quyền phương Bắc suy yếu","Lực lượng vũ trang ta lớn mạnh"],1],
["Giữa những năm 60 đến cuối 80 thế kỉ XX, nhóm 5 nước sáng lập ASEAN tiến hành",["Công nghiệp hóa lấy xuất khẩu làm chủ đạo","Quốc hữu hóa doanh nghiệp nước ngoài","Công nghiệp hóa, điện khí hóa toàn quốc","Công nghiệp hóa thay thế nhập khẩu"],0],
["Thơ Trần Quang Khải \"Chương Dương cướp giáo giặc, Hàm Tử bắt quân thù\" gợi đến",["Kháng chiến chống Nguyên 1287-1288","Kháng chiến chống Nguyên 1258","Kháng chiến chống Tống 1075-1077","Kháng chiến chống Nguyên 1285"],3],
["Năm 1930, ở Đông Nam Á, quốc gia nào thành lập Đảng Cộng sản?",["Việt Nam","Thái Lan","In-đô-nê-xi-a","Miến Điện"],0],
["Ý nghĩa chiến thắng Bạch Đằng năm 938?",["Lật đổ nhà Đường, mở thời đại độc lập","Đánh bại hoàn toàn mọi triều đại phương Bắc","Đánh bại hoàn toàn tham vọng bành trướng và ý chí xâm lược của quân Nam Hán","Mở đầu thời kì chống Bắc thuộc"],2],
["Việt Nam được coi là \"cầu nối\" giữa Trung Quốc với khu vực nào?",["Tây Nam Á","Đông Nam Á","Nam Á","Đông Bắc Á"],1],
["Chính sách nô dịch, áp đặt văn hóa ngoại lai của thực dân tác động đến văn hóa ĐNÁ như thế nào?",["Khai hóa văn minh","Xói mòn những giá trị văn hóa truyền thống","Thúc đẩy hòa hợp tôn giáo","Đặt cơ sở hình thành văn hóa truyền thống"],1],
["Vai trò của chiến tranh bảo vệ Tổ quốc của nhân dân Việt Nam là",["Định hình bản sắc văn hóa Việt","Góp phần bảo vệ vững chắc nền độc lập dân tộc","Khẳng định VN là cường quốc quân sự","Củng cố vị thế cường quốc kinh tế"],1],
["Ai nói: \"Tôi muốn cưỡi cơn gió mạnh, đạp luồng sóng dữ, chém cá kình ở bể Đông...\"?",["Nguyễn Thị Định","Bùi Thị Xuân","Triệu Thị Trinh","Lê Chân"],2],
["Câu đố: \"Lấy Dạ Trạch làm nơi kháng chiến, mơ ngày về đánh chiếm Long Biên\" nói về",["Triệu Quang Phục","Triệu Thị Trinh","Mai Thúc Loan","Phùng Hưng"],0],
["Khởi nghĩa Bà Triệu (248) chống ách đô hộ của",["Nhà Hán","Nhà Minh","Nhà Đường","Nhà Ngô"],3],
["Nguyên nhân sâu xa bùng nổ các cuộc đấu tranh thời Bắc thuộc là",["Mâu thuẫn thủ lĩnh người Việt với chính quyền đô hộ","Chính quyền đô hộ khủng hoảng","Ách cai trị, bóc lột nặng nề của chính quyền đô hộ","Nhân dân đã có chính quyền vững mạnh"],2],
["Bài học từ thất bại kháng chiến của nhà Hồ (1406-1407)?",["Xây thành lũy kiên cố","Xây lực lượng quân sự mạnh","Đoàn kết được lực lượng toàn dân","Quy tụ tướng lĩnh tài giỏi"],2],
["Sau tập kích đất Tống, Lý Thường Kiệt nhanh chóng rút quân về để",["chuẩn bị phòng tuyến chặn giặc","kêu gọi nhân dân sơ tán","chuẩn bị tiến công tiếp","kêu gọi Chăm-pa đánh Tống"],0],
["Giữa những năm 50 đến giữa những năm 60 thế kỉ XX, 5 nước sáng lập ASEAN tiến hành",["Công nghiệp hóa lấy xuất khẩu làm chủ đạo","Công nghiệp hóa thay thế nhập khẩu","Công nghiệp hóa, điện khí hóa toàn quốc","Quốc hữu hóa doanh nghiệp nước ngoài"],1],
["Năm 1945, ở Đông Nam Á, quốc gia nào tuyên bố độc lập?",["In-đô-nê-xi-a","Phi-lip-pin","Cam-pu-chia","Mã Lai"],0],
["Những cuộc kháng chiến ghi dấu chiến công trên sông Bạch Đằng?",["Nam Hán 938, Tống 981, Xiêm 1785","Nam Hán 938, Nguyên 1285, Thanh 1789","Nam Hán 938, Tống 981, Mông-Nguyên 1287-1288","Nam Hán 938, Xiêm 1785, Thanh 1789"],2],
["Nguyên nhân dẫn đến thất bại của một số cuộc kháng chiến chống ngoại xâm?",["Không có tướng lĩnh tài giỏi","Không có vũ khí hiện đại","Không xây dựng được khối đoàn kết toàn dân","Nhân dân khuất phục trước giặc"],2],
["Cuối thế kỉ XIX - đầu XX, nhân dân Mi-an-ma nổi dậy chống thực dân",["Tây Ban Nha","Pháp","Anh","Hà Lan"],2],
["Mục tiêu hàng đầu của phong trào đấu tranh ĐNÁ sau Chiến tranh thế giới thứ hai là",["giành độc lập dân tộc","đòi tự do kinh doanh","đòi quyền tự quyết","đòi quyền dân chủ, bình đẳng"],0],
["Từ cuối thế kỉ XIX, nhân dân ĐNÁ chuyển từ đấu tranh chống xâm lược sang đấu tranh",["chống thực dân giành độc lập","chống độc tài quân sự","chống phát xít, bảo vệ hòa bình","chống phân biệt chủng tộc"],0],
["Chính sách nào của thực dân là nguyên nhân sâu xa gây chia rẽ các cộng đồng dân cư ĐNÁ?",["Cướp ruộng","Chia để trị","Kinh tế chỉ huy","Ngu dân"],1],
["Một cuộc khởi nghĩa tiêu biểu của nhân dân In-đô-nê-xi-a cuối thế kỉ XIX là",["Hoàng tử Đi-pô-nê-gô-rô","Hô-xê Ri-đan","Vua Nô-rô-đôm","La-pu-la-pu"],0],
["Cách kết thúc chiến tranh độc đáo của Lý Thường Kiệt là",["Chủ động rút lui bảo toàn lực lượng","Chủ động đề nghị giảng hòa","Tổng tiến công, truy kích đến cùng","Hội thề Đông Quan"],1],
["Kháng chiến chống Nam Hán (938) khác các cuộc đấu tranh thời Bắc thuộc ở điểm",["Lần đầu thành lập chính quyền tự trị","Lần đầu khôi phục độc lập","Buộc phương Bắc công nhận độc lập","Mở ra thời kì độc lập, tự chủ lâu dài"],3],
["KHÔNG đúng về công nghiệp hóa của 5 nước sáng lập ASEAN những năm 60?",["Tận dụng vốn, công nghệ nước ngoài","Mở cửa kinh tế, thu hút đầu tư","Từng bước giải quyết vấn đề sắc tộc, tôn giáo","Đẩy mạnh xuất khẩu, phát triển ngoại thương"],2],
["KHÔNG đúng về nguyên nhân thất bại của một số cuộc kháng chiến?",["Tương quan lực lượng chênh lệch","Sai lầm trong đường lối","Không có tướng lĩnh tài giỏi, thành lũy kiên cố","Không xây dựng được đoàn kết toàn dân"],2],
["Một đặc điểm của khởi nghĩa Phùng Hưng (cuối thế kỉ VIII) là",["Do triều đình phong kiến lãnh đạo","Chống ách cai trị của nhà Đường","Thắng lợi trọn vẹn và lâu dài","Bảo vệ độc lập dân tộc"],1],
["Một tác động tiêu cực từ chính sách cai trị của thực dân phương Tây ở ĐNÁ là",["Đặt cơ sở văn hóa truyền thống","Kinh tế phát triển nhanh","Giải quyết triệt để mâu thuẫn xã hội","Chia rẽ sâu sắc khối đoàn kết dân tộc"],3],
["Cuộc khởi nghĩa mà khởi đầu và kết thúc đều là một hội thề lịch sử?",["Bà Triệu","Lam Sơn","Hai Bà Trưng","Mai Thúc Loan"],1],
["Cuối thế kỉ VIII, Phùng Hưng chống ách cai trị của",["nhà Tùy","nhà Đường","nhà Hán","nhà Ngô"],1],
["Lãnh đạo kháng chiến chống Nam Hán năm 938 là",["Quang Trung","Lê Lợi","Ngô Quyền","Trần Hưng Đạo"],2],
["Năm 1975, nhân dân ba nước Đông Dương lật đổ ách thống trị của",["thực dân Anh","đế quốc Mĩ","thực dân Hà Lan","thực dân Pháp"],1],
["Đặc điểm phong trào giải phóng dân tộc ở ĐNÁ sau Chiến tranh thế giới thứ hai?",["Vô sản thắng lợi ở tất cả các nước","Phát triển đồng thời theo hai khuynh hướng tư sản và vô sản","Tư sản thắng lợi ở tất cả các nước","Chủ yếu đấu tranh hòa bình, bất hợp tác"],1],
["Nghệ thuật quân sự tiêu biểu của kháng chiến chống Tống thời Lý (1075-1077)?",["Chớp thời cơ","Vườn không nhà trống","Tiên phát chế nhân","Đóng cọc trên sông, lợi dụng thủy triều"],2],
["Thắng lợi chống quân Thanh thế kỉ XVIII gắn với vương triều nào?",["Tiền Lê","Hồ","Lý","Tây Sơn"],3],
["Điểm giống nhau cơ bản trong đấu tranh chống thực dân phương Tây ở các nước ĐNÁ?",["Hình thức đấu tranh","Lực lượng lãnh đạo","Thời điểm diễn ra","Mục đích đấu tranh"],3],
["Quân Mông Cổ vào Thăng Long (1258), vua Trần thực hiện chủ trương",["Tấn công trước","Đầu hàng","Vườn không nhà trống","Chống trả bảo vệ Kinh đô"],2],
["Một nhiệm vụ của các nước ĐNÁ sau khi giành độc lập là",["Liên minh quân sự chống các nước XHCN","Tái thiết đất nước, khắc phục hậu quả chiến tranh","Hợp tác xây dựng chủ nghĩa xã hội","Vươn lên đứng đầu thế giới về kinh tế"],1],
["Việt Nam nằm trên trục đường giao thông quan trọng nối liền",["Ấn Độ Dương và Thái Bình Dương","châu Mĩ và châu Đại Dương","Thái Bình Dương và Đại Tây Dương","châu Á và châu Mĩ"],0],
["Chiến tranh bảo vệ Tổ quốc có vai trò quyết định đối với",["Sự sinh tồn và phát triển của dân tộc","Chính sách đối nội, đối ngoại","Chiều hướng phát triển kinh tế","Tình hình văn hóa - xã hội"],0],
["Sau Chiến tranh thế giới thứ hai, một số nước ĐNÁ tái thiết đất nước nhằm",["Xây dựng chủ nghĩa xã hội","Xây dựng kinh tế tập trung","Khắc phục hậu quả chiến tranh","Xóa bỏ chế độ phong kiến"],2],
["Trận quyết chiến chiến lược chống quân Nam Hán năm 938 diễn ra tại",["sông Như Nguyệt","cửa ải Hàm Tử","sông Bạch Đằng","bến Đông Bộ Đầu"],2],
["KHÔNG đúng về nguyên nhân thắng lợi chống Mông - Nguyên thời Trần?",["Nhân dân yêu nước, bền bỉ đấu tranh","Quân giặc yếu, chủ quan, không có người lãnh đạo tài giỏi","Đoàn kết và quyết chiến của quân dân","Vua tôi có chính sách đúng đắn, sáng tạo"],1],
["Cuộc khởi nghĩa đầu tiên của nhân dân Âu Lạc chống phong kiến phương Bắc là",["Phùng Hưng","Lý Bí","Hai Bà Trưng","Bà Triệu"],2],
["Thực hiện công nghiệp hóa hướng tới xuất khẩu, 5 nước sáng lập ASEAN đều",["Trở thành nước công nghiệp mới","Dẫn đầu thế giới về xuất khẩu gạo","Có mậu dịch đối ngoại tăng trưởng mạnh","Trở thành những con rồng châu Á"],2],
["Lãnh đạo kháng chiến chống Xiêm và Thanh cuối thế kỉ XVIII là",["Ngô Quyền","Trần Hưng Đạo","Lê Lợi","Nguyễn Huệ - Quang Trung"],3],
["Năm 1258, quân dân nhà Trần thắng vang dội tại",["Đông Bộ Đầu","sông Bạch Đằng","sông Như Nguyệt","Chi Lăng - Xương Giang"],0],
["Dòng sông nào ba lần ghi danh quân dân Việt Nam chiến thắng quân xâm lược?",["Sông Hồng","Sông Đà","Sông Bạch Đằng","Sông Mê-công"],2],
["Quốc gia giành độc lập sớm nhất ở ĐNÁ năm 1945 là",["In-đô-nê-xi-a","Việt Nam","Lào","Cam-pu-chia"],0],
["Ai nói: \"Đầu thần chưa rơi xuống đất, xin bệ hạ đừng lo\"?",["Trần Bình Trọng","Trần Thủ Độ","Trần Khánh Dư","Trần Quốc Tuấn"],1],
["Cuộc đấu tranh nào diễn ra trong thời kì Bắc thuộc?",["Kháng chiến chống Xiêm","Khởi nghĩa Phùng Hưng","Kháng chiến chống Thanh","Khởi nghĩa Lam Sơn"],1],
["Các thành viên sáng lập ASEAN (1967) gồm",["In-đô, Ma-lai, Xin-ga-po, Thái Lan, Mi-an-ma","In-đô, Ma-lai, Xin-ga-po, Thái Lan, Bru-nây","In-đô, Ma-lai, Xin-ga-po, Thái Lan, Phi-líp-pin","In-đô, Ma-lai, Xin-ga-po, Thái Lan, Việt Nam"],2],
["Lãnh đạo kháng chiến chống Tống năm 981 là",["Trần Quốc Tuấn","Ngô Quyền","Lý Thường Kiệt","Lê Hoàn"],3],
["Cuộc kháng chiến chống Tống của nhà Lý đặt dưới sự lãnh đạo của",["Lý Thường Kiệt","Lê Lợi","Lê Long Đĩnh","Lê Hoàn"],0],
["Quốc gia ĐNÁ được coi là một trong 4 \"con rồng\" châu Á?",["Xin-ga-po","Thái Lan","Việt Nam","In-đô-nê-xi-a"],0],
["KHÔNG đúng về đặc điểm các cuộc khởi nghĩa thời Bắc thuộc?",["Mở ra thời kì độc lập tự chủ lâu dài","Đông đảo nhân dân tham gia","Liên tiếp nổ ra ở Giao Chỉ, Cửu Chân, Nhật Nam","Nhiều cuộc lập được chính quyền một thời gian"],0],
["Cuộc khởi nghĩa nào mở ra thời kì đấu tranh giành độc lập, tự chủ thời Bắc thuộc?",["Bà Triệu","Hai Bà Trưng","Phùng Hưng","Mai Thúc Loan"],1],
["Cuộc kháng chiến nào mở đầu truyền thống kết thúc chiến tranh mềm dẻo để giữ hòa hiếu?",["Chống Mông – Nguyên thế kỉ XIII","Chống Tống thế kỉ XI","Chống Nam Hán thế kỉ X","Chống Xiêm thế kỉ XVIII"],1],
["Nghệ thuật quân sự của quân dân nhà Lý trong kháng chiến chống Tống (1075-1077)?",["Vườn không nhà trống","Chủ động tiến công","Đánh nhanh, thắng nhanh","Vây thành, diệt viện"],1],
["Nhận xét đúng về phong trào giành độc lập ở ĐNÁ giai đoạn 1945-1975?",["Kháng chiến chống Nhật mạnh mẽ","Vô sản thắng thế tuyệt đối","Phong kiến và tư sản song song tồn tại","Hầu hết các nước hoàn thành đấu tranh giành độc lập"],3],
["Một cuộc kháng chiến thắng lợi tiêu biểu trước CMT8 1945 là",["Chống quân Nam Hán thế kỉ X","Chống quân Triệu thế kỉ II TCN","Chống thực dân Pháp thế kỉ XIX","Chống quân Mãn thế kỉ XVII"],0],
["Cuộc khởi nghĩa của Bà Triệu (248) đã",["Mở đầu đấu tranh giành độc lập thời Bắc thuộc","Mở ra thời kì độc lập lâu dài","Tiếp tục khẳng định sức mạnh và ý chí của phụ nữ Việt Nam","Thắng lợi hoàn toàn"],2],
["Chính sách nào là nguyên nhân sâu xa chia rẽ các cộng đồng dân cư ở ĐNÁ?",["Đồng hóa văn hóa","Cưỡng ép trồng trọt","Ngu dân","Chia để trị"],3],
["Cuộc kháng chiến nào chống kẻ thù xâm lược đến từ phương Tây?",["Chống thực dân Pháp","Chống Mông Cổ","Chống Thanh","Chống Tống"],0],
["Đoạn sử của Ngô Sĩ Liên (\"Tiền Ngô vương... đánh tan trăm vạn quân của Lưu Hoằng Tháo\") nói về cuộc kháng chiến nào?",["Chống Nam Hán 938","Chống Nguyên 1258","Chống Thanh 1789","Chống Xiêm 1785"],0],
["Năm 1285, quân dân nhà Trần phản công thắng lợi ở",["sông Bạch Đằng","ải Chi Lăng","sông Như Nguyệt","cửa Hàm Tử"],3],
["Trần Quốc Tuấn: \"vua tôi đồng tâm, anh em hòa mục, cả nước góp sức\" nhắc đến nguyên nhân thắng lợi nào?",["Sự chỉ huy tài tình của tướng lĩnh","Khó khăn của kẻ thù","Cuộc kháng chiến chính nghĩa","Lòng yêu nước và tinh thần đoàn kết"],3],
["\"Một xin rửa sạch nước thù, hai xin đem lại nghiệp xưa họ Hùng...\" là lời thề của cuộc khởi nghĩa",["Hai Bà Trưng","Phùng Hưng","Bà Triệu","Lý Bí"],0],
["Từ sau Chiến tranh thế giới thứ nhất, đấu tranh giành độc lập ở ĐNÁ có điểm mới nào?",["Hai khuynh hướng: tư sản và vô sản","Hai khuynh hướng: phong kiến và tư sản","Nhiều nước tuyên bố độc lập","Vô sản nối tiếp sau khi tư sản thất bại"],0],
["Trận quyết chiến chiến lược trong kháng chiến chống Tống thời Lý diễn ra tại",["bến Đông Bộ Đầu","sông Bạch Đằng","đồn Ngọc Hồi - Đống Đa","sông Như Nguyệt"],3],
["Chính sách bóc lột của thực dân phương Tây làm kinh tế các nước ĐNÁ",["khủng hoảng thừa","hội nhập quốc tế","lạc hậu","phát triển mạnh mẽ"],2],
["Điểm giống nhau giữa khởi nghĩa Hai Bà Trưng (40) và Lý Bí (542)?",["Đều mở ra bước ngoặt mới","Đều chống nhà Đường","Đều chống ách đô hộ của nhà Hán","Đều có hai giai đoạn khởi nghĩa và kháng chiến"],2],
["Năm 544, khởi nghĩa Lý Bí thắng lợi, thành lập nhà nước",["Đại Cồ Việt","Vạn Xuân","Đại Việt","Đại Ngu"],1],
["Từ thế kỉ XVI đến XIX, nhân dân Phi-lip-pin chống lại ách cai trị của",["thực dân Tây Ban Nha","thực dân Pháp","thực dân Hà Lan","thực dân Anh"],0],
["Khởi nghĩa Hai Bà Trưng (40-43) đánh bại quân xâm lược nào?",["Nhà Tùy","Nhà Lương","Nhà Hán","Nhà Ngô"],2],
["Điều nào KHÔNG phải tác động tích cực của chính sách cai trị thực dân phương Tây ở ĐNÁ?",["Các mâu thuẫn xã hội được giải quyết triệt để","Gắn kết khu vực với thị trường thế giới","Du nhập nền sản xuất công nghiệp","Thúc đẩy phát triển một số yếu tố văn hóa"],0],
["Sau khi độc lập (1984), Bru-nây đặc biệt chú trọng phát triển ngành",["Điện hạt nhân","Công nghiệp vũ trụ","Nông nghiệp","Chế biến dầu mỏ"],3],
["Nghệ thuật quân sự tiêu biểu của kháng chiến chống Nam Hán (938)?",["Hành quân thần tốc","Vườn không nhà trống","Lợi dụng thủy triều","Tiên phát chế nhân"],2],
["Bối cảnh bùng nổ khởi nghĩa Hai Bà Trưng (40-43)?",["Một số vùng đã được giải phóng","Nhà Đông Hán suy yếu","Nhà Đông Hán đặt ách cai trị nặng nề","Nhiều cuộc khởi nghĩa trước đó thất bại"],2],
["Thắng lợi của ba nước Đông Dương trong kháng chiến chống Mĩ (1954-1975) đã",["Giải trừ chủ nghĩa thực dân trên thế giới","Đánh dấu thất bại hoàn toàn của chủ nghĩa thực dân mới","Xóa bỏ trật tự hai cực","Bảo vệ thành quả CMT8"],1],
["Điểm chung của phong trào giải phóng dân tộc ở Việt Nam, Lào, Cam-pu-chia cuối thế kỉ XIX?",["Theo khuynh hướng tư sản","Theo khuynh hướng phong kiến","Theo khuynh hướng vô sản","Từng bước giành thắng lợi"],1],
["Điền vào khởi nghĩa Hai Bà Trưng: nhà Hán cử ... sang đàn áp; Hai Bà Trưng lui quân về ... và hi sinh.",["Tô Định - Mê Linh","Mã Viện - Hát Môn","Mã Viện - Giao Chỉ","Tô Định - Hát Môn"],1],
["Những năm 70 thế kỉ XX, 5 nước sáng lập ASEAN thực hiện",["Công nghiệp hóa XHCN","Công nghiệp hóa hướng tới xuất khẩu","Kinh tế kế hoạch hóa tập trung","Công nghiệp hóa thay thế nhập khẩu"],1],
["Chính sách kinh tế của VN, Lào, Cam-pu-chia từ những năm 80 thế kỉ XX?",["Đẩy mạnh kinh tế kế hoạch hóa tập trung, bao cấp","Đổi mới chính trị là trọng tâm","Chỉ theo hướng XHCN, không đổi mới","Công nghiệp hóa, từng bước chuyển sang kinh tế thị trường"],3],
["Chiến tranh bảo vệ Tổ quốc có vai trò quan trọng",["Đối với sự sinh tồn và phát triển của quốc gia, dân tộc","Hình thành truyền thống yêu nước","Khơi dậy tinh thần đoàn kết","Nâng cao lòng tự hào dân tộc"],0],
["Nghệ thuật quân sự tiêu biểu của kháng chiến chống Thanh (1789)?",["Đóng cọc trên sông, lợi dụng thủy triều","Tiên phát chế nhân","Vườn không nhà trống","Chớp thời cơ"],3],
["Chính sách nô dịch, áp đặt văn hóa ngoại lai của thực dân ở ĐNÁ đã",["Khiến văn hóa, giáo dục phát triển mạnh theo hướng Tây hóa","Làm giá trị văn hóa truyền thống biến mất hoàn toàn","Dẫn đến chia rẽ sắc tộc, tôn giáo","Ảnh hưởng tiêu cực đến việc bảo vệ, phát huy văn hóa truyền thống"],3],
["Năm 1407, sau khi nhà Hồ thất bại, nước ta rơi vào ách thống trị của",["Nhà Tống","Nhà Hán","Nhà Đường","Nhà Minh"],3],
["Một cuộc kháng chiến không thành công trước CMT8 1945?",["Chống Nam Hán thế kỉ X","Chống Tống thế kỉ XI","Chống Thanh thế kỉ XVIII","Chống thực dân Pháp thế kỉ XIX"],3],
["Một cuộc khởi nghĩa tiêu biểu của nhân dân Cam-pu-chia cuối thế kỉ XIX?",["Hô-xê Ri-đan","Hoàng tử Đi-pô-nê-gô-rô","Vua Nô-rô-đôm","Hoàng thân Xi-vô-tha"],3],
["Năm 544, Lý Bí tự xưng Lý Nam Đế, lập nhà nước",["Đại Việt","Đại Nam","Vạn Xuân","Vạn An"],2],
["Thời kì đầu sau độc lập, các nước sáng lập ASEAN thực hiện chính sách",["Công nghiệp hóa thay thế nhập khẩu","Công nghiệp hóa XHCN","Công nghiệp hóa hướng tới xuất khẩu","Ưu tiên công nghiệp nặng"],0],
["Nguyên nhân chủ quan thất bại của kháng chiến chống Minh (nhà Hồ) và chống Pháp (nhà Nguyễn)?",["Tương quan lực lượng chênh lệch","Triều đình không huy động được sức mạnh toàn dân","Triều đình lơ là, mất cảnh giác","Không có sự lãnh đạo của triều đình"],1],
["Câu đố: \"Đố ai trên Bạch Đằng giang, làm cho cọc nhọn dọc ngang sáng ngời, phá quân Nam Hán tơi bời\" nói về",["Trần Hưng Đạo","Dương Đình Nghệ","Ngô Quyền","Lê Hoàn"],2],
["Để áp đặt ách đô hộ trên toàn bộ Việt Nam, thực dân Pháp đã phải mất",["30 năm","28 năm","26 năm","24 năm"],2],
["Trận quyết chiến chiến lược chống quân Thanh năm 1789 diễn ra tại",["đồn Ngọc Hồi - Đống Đa","sông Như Nguyệt","sông Bạch Đằng","cửa ải Chi Lăng"],0],
["Từ giữa thế kỉ XVI đến cuối XIX, nhân dân Phi-líp-pin chống thực dân",["Tây Ban Nha","Bồ Đào Nha","Hà Lan","Mĩ"],0],
["\"Cuộc bại trận năm Giáp Thìn (1785)\" của quân Xiêm là trận",["Rạch Gầm – Xoài Mút","Chi Lăng – Xương Giang","Ngọc Hồi – Đống Đa","Chương Dương, Hàm Tử"],0],
["Một điểm độc đáo của khởi nghĩa Hai Bà Trưng (40-43)?",["Khi Đông Hán suy yếu","Thu hút đông đảo nhân dân","Nhiều nữ tướng tham gia chỉ huy","Thủy binh giữ vai trò tiên phong"],2],
["Nội dung KHÔNG đúng về ý nghĩa của chiến tranh bảo vệ Tổ quốc?",["Để lại nhiều bài học kinh nghiệm","Tô đậm truyền thống tốt đẹp","Tác động lớn đến chính sách của bộ máy lãnh đạo","Nâng cao lòng yêu nước, tự hào dân tộc"],2],
["Tận dụng thời cơ Nhật đầu hàng (8/1945), nước nào ở ĐNÁ nổi dậy giành chính quyền?",["Lào","Phi-líp-pin","Cam-pu-chia","Thái Lan"],0],
["Lãnh đạo kháng chiến chống Tống thế kỉ XI là",["Trần Hưng Đạo","Lý Thường Kiệt","Lê Lợi","Quang Trung"],1],
["Nguyên nhân chủ quan thắng lợi của các cuộc chiến tranh bảo vệ Tổ quốc?",["Chiến tranh xâm lược phi nghĩa","Tinh thần yêu nước, đoàn kết, ý chí bất khuất của người Việt","Quân giặc gặp nhiều khó khăn","Quân giặc không quen địa hình"],1],
["Mục tiêu chiến lược công nghiệp hóa thay thế nhập khẩu của nhóm sáng lập ASEAN?",["Phát triển công nghiệp nặng, hội nhập","Phát triển công nghiệp nhẹ, dựa vào thị trường ngoài","Hướng tới xuất khẩu, phát triển ngoại thương","Xóa nghèo nàn, lạc hậu, xây dựng kinh tế tự chủ"],3]
];
let done,score;
function init(){done=0;score=0;const l=document.getElementById('l');l.innerHTML='';
D.forEach((d,i)=>{const q=document.createElement('div');q.className='q';
q.innerHTML='<h3>Câu '+(i+1)+'. '+d[0]+'</h3>';
const m=document.createElement('div');m.className='m';
d[1].forEach((t,j)=>{const b=document.createElement('button');b.className='o';b.textContent='ABCD'[j]+'. '+t;
b.onclick=()=>{q.querySelectorAll('.o').forEach((x,k)=>{x.disabled=true;if(k==d[2])x.classList.add('ok')});
done++;if(j==d[2]){score++;m.textContent='✔ Chính xác!';m.className='m ok'}else{b.classList.add('no');m.textContent='✘ Sai rồi. Đáp án đúng: '+'ABCD'[d[2]];m.className='m no'}
up()};q.appendChild(b)});q.appendChild(m);l.appendChild(q)});up()}
function up(){document.getElementById('p').textContent='Đã làm: '+done+'/'+D.length;document.getElementById('s').textContent='Điểm: '+score}
init();
</script></body></html>
