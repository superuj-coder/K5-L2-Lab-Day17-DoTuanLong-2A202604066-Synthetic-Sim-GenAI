# Report review lô ảnh CARLA

Đối chiếu 30 ảnh được chọn với [kịch bản S-01](../SCENARIO.md): người băng qua trước xe buýt, chập tối và có mưa. Mỗi mục gồm ảnh RGB gốc, ảnh overlay và nhận xét riêng. Số liệu box, visibility lấy từ [objects.json](../labels_carla/objects.json); cách đọc nhãn xem [labels_carla/README.md](../labels_carla/README.md).

Box được đánh giá theo **phần nhìn thấy**, không phải toàn bộ vật thể bị che. Visibility là tỷ lệ pixel nhìn thấy, không phải độ tin cậy nhận diện hay độ sáng. Các đề xuất lọc dưới đây dành cho bước chuẩn bị dữ liệu huấn luyện; báo cáo không sửa nhãn gốc. Các giá trị thay đổi kịch bản là phương án thử nghiệm, chưa phải kết quả đã chạy.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt trắng xanh nằm gần như ngang đường, trước nền nhà nhiều tầng màu đỏ bên trái. Người mặc đồ nâu hiện rõ toàn thân ở gần giữa ảnh, phía trước thân xe; cảnh thể hiện được bố cục chính của S-01. Bầu trời tối và đường phản sáng nhưng vệt mưa khó thấy; chưa thể hiện tình huống người vừa ló ra khỏi vật che.
- Nhận xét nhãn: Box và mask `person #3` bao sát đầu, tay và chân; box 42×128 px, visibility 1,000 nên giữ. `bus #1` có visibility 0,986, box bao cả gương và bánh; khoảng nền trong hình chữ nhật không đồng nghĩa box sai. Các `car` của ảnh có box `null`, không được coi là xe nhìn thấy bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh làm ca người hiện rõ, bổ sung các thời điểm người còn sau mép xe buýt với visibility khoảng 0,25/0,50/0,75. Thử mưa 60–70 thay vì 42 và kiểm tra lại vệt mưa, phản xạ mặt đường trên ảnh RGB.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt chắn đường sát tường đá bên phải; thân cây ở dải phân cách bên trái chồng lên vùng cửa sổ và bánh sau, khiến vị trí đặt xe trông thiếu tự nhiên. Người nằm gần bánh trước phía phải và vẫn lộ toàn thân. Mặt đường có phản chiếu đèn, phù hợp đường ướt lúc tối nhưng chưa thấy mưa rõ.
- Nhận xét nhãn: Mask xe buýt loại phần cành cây che phía trên, visibility 0,938; box 659×271 px vẫn bao các phần xe còn thấy. Người có box 48×145 px và visibility 1,000, nên giữ. Trường hợp này là xe buýt bị cây che, không phải người bị che; cần phân biệt lỗi bố trí cảnh với lỗi nhãn.
- Cần cải thiện kịch bản: Dịch điểm đặt xe khỏi gốc cây và bó vỉa, kiểm tra va chạm và độ cao bánh so với mặt đường trước khi chụp. Nếu cần ca che khuất bởi cây, bố trí cây nằm trước xe với khoảng cách hợp lý, rồi cho người ló ra từ mép xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh là đoạn giao lộ rộng, có đèn đường hai bên và tòa nhà trắng phía sau. Người ở bên trái tâm ảnh, trước phần giữa xe buýt, tương phản với nền đường khá thấp nhưng vẫn thấy toàn thân. Cảnh đáp ứng người trước xe buýt lúc tối; giao thông nhìn thấy còn thưa và dấu hiệu mưa nhẹ.
- Nhận xét nhãn: `person #3` có box 40×120 px, visibility 0,999; đây là gần như hiện toàn bộ, không phải ca che khuất đáng kể dù chưa đúng 1,000. Mask tách người khỏi thân xe, box xe buýt 569×240 px khớp phần nhìn thấy. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Thêm xe ở nhánh giao lộ và điều chỉnh thời điểm chụp để xe thật sự xuất hiện trong camera. Bổ sung chuỗi vị trí người từ sau xe đến trước xe, đồng thời thay trang phục để tránh lặp một kiểu người trên nền thân xe sáng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây lớn bên trái che một phần đuôi xe buýt; người đi sát mép dải phân cách, trước bánh sau. Có xe con màu đỏ ở nhánh đường bên phải nên ảnh thể hiện giao thông nền rõ hơn các ảnh chỉ có người và xe buýt. Trời tối, đường phản sáng; vị trí người trên mép vỉa chưa thể hiện rõ bước băng vào làn xe theo S-01.
- Nhận xét nhãn: Có đủ ba lớp nhìn thấy: bus visibility 0,926, person 1,000 và `car #16` 1,000. Box xe con 129×39 px bao được thân xe ở bên phải, không chỉ vùng sáng đèn; nên giữ. Mask cây không bị gộp vào xe buýt; người 44×123 px đủ lớn để nhận xét hình dạng.
- Cần cải thiện kịch bản: Giữ xe nền ở nhánh phải, chuyển đường đi của người từ mép vỉa sang phần làn xe và lấy thêm frame khi chân vừa bước xuống. Dời xe buýt khỏi cây/dải phân cách để giảm cảm giác xe xuyên vào cảnh tĩnh.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn, gần chạm mép trái và chiếm phần lớn chiều ngang; bên phải là vỉa hè có chậu hoa. Người giữa ảnh hiện toàn thân. Cảnh có nền đường phản sáng nhưng mưa chưa nổi bật; bánh xe và bóng tiếp xúc tạo cảm giác xe bị nâng khỏi mặt đường, cần kiểm tra vị trí đặt xe của S-01.
- Nhận xét nhãn: Giữ bus 713×316 px, visibility 0,987 và person 46×156 px, visibility 0,999. `car #4` chỉ còn box 77×5 px, 55 pixel nhìn thấy, visibility 0,012 dưới gầm xe buýt. Box này khớp phần mask còn lộ nhưng quá mỏng để nhận dạng ổn định; đề xuất loại khỏi tập box huấn luyện thông thường hoặc đưa vào nhóm kiểm tra riêng.
- Cần cải thiện kịch bản: Kiểm tra tọa độ cao và tiếp xúc bánh xe; lấy thêm khoảng cách camera–xe buýt khoảng 15–18 m để bớt lấp khung hình. Dịch xe con sang bên để phần thân xe nhìn thấy tăng lên, thay vì chỉ lộ một dải dưới gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt nằm ngang đoạn đường cong, phía phải là nhà trắng mái đỏ và hàng rào kim loại. Người ở nửa phải ảnh, bước trước bánh trước và không bị che. Đường có vùng phản sáng, trời tối; bố cục đúng phần người trước xe buýt của S-01 nhưng chưa cho thấy xe con phía trước hay người xuất hiện bất ngờ.
- Nhận xét nhãn: Hai vật nổi bật đều có nhãn: bus visibility 0,985, person 1,000. Box người 44×138 px bao cả cánh tay đưa ra và bàn chân; mask người tách khỏi dải màu tối của thân xe. Chưa thấy thiếu nhãn rõ ràng ở vùng đường xung quanh; giữ hai box.
- Cần cải thiện kịch bản: Dịch đường đi của người về mép đầu xe, chụp cả lúc bị đầu xe che và lúc ra khỏi xe. Cho một xe nền xuất hiện ở đoạn cong bên trái và thay góc xe buýt sang chéo đường để tăng biến thiên bố cục.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang cạnh dải phân cách, phía sau là tòa nhà đỏ. Người ở giữa, một xe con bên trái bị cắt bởi mép ảnh và một phần xe khác lộ dưới gầm xe buýt. Cảnh bổ sung tương tác nhiều xe cho S-01, nhưng người vẫn hiện toàn thân; mặt đường phản sáng trong ánh đèn tối.
- Nhận xét nhãn: Giữ bus, person 38×119 px và `car #12` bên trái: box 207×71 px bắt đầu tại x=0, visibility 0,935. Xe này bị cắt ở mép ảnh, không nên tự mở rộng box ra ngoài ảnh. `car #7` dưới gầm chỉ 82×18 px, visibility 0,183; cần rà riêng hoặc lọc do chiều cao nhỏ và che khuất nhiều.
- Cần cải thiện kịch bản: Giữ một phần ca xe bị cắt mép, đồng thời dịch camera hoặc xe trái vào trong khung để có bản đầy đủ. Đổi vị trí xe sau bus để nhìn thấy đầu/thân thay vì chỉ một dải thấp; bổ sung người bị bus che một phần.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh ở dưới mái hầm, có cột lớn bên trái và tường gạch sáng bên phải. Người đứng trước bánh sau, lộ rõ toàn thân; xe buýt gần như chắn toàn bộ lối đi. Đường ướt phản chiếu đèn rõ, nhưng cảnh có mái che nên chưa đủ bằng chứng để đánh giá mưa ngoài trời của S-01.
- Nhận xét nhãn: Box person 49×138 px, visibility 1,000 bao sát phần người; bus visibility 0,986 được giữ. `car #2` chỉ lộ 38×9 px, 185 pixel, visibility 0,031 gần phía dưới đuôi xe; nên lọc hoặc đánh dấu rà soát vì chỉ còn mảnh rất nhỏ. Không nhầm cột bên trái với phần người bị che.
- Cần cải thiện kịch bản: Giữ ảnh làm ca ánh sáng trong hầm, bổ sung ảnh cùng bố cục ở cửa hầm và ngoài trời để kiểm tra mưa. Giảm vùng sáng gắt trên tường bằng cách thử điều chỉnh phơi sáng/đèn, đồng thời đặt xe buýt cách cột và tường đủ để không có dấu hiệu giao cắt.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phía phải là dãy nhà trắng với nhiều cửa sổ và điều hòa; người đang ở gần mép làn sát vỉa hè, trước nửa đầu xe buýt. Trời tối nhưng thân xe và nhà khá sáng; có phản xạ trên đường, chưa thấy mưa rõ. Góc nhìn phù hợp S-01, còn xe buýt có cảm giác bánh chưa tiếp đất chắc chắn.
- Nhận xét nhãn: Người có box 43×133 px, visibility 1,000; mask giữ được tay và hai chân, không lẫn vào bánh xe phía sau. Bus 614×275 px, visibility 0,988 bao cả gương phải. Hai nhãn đủ lớn để giữ; việc nền sáng nằm trong box bus là hệ quả của khung chữ nhật, không phải mask tràn.
- Cần cải thiện kịch bản: Kiểm tra độ cao xe buýt và bóng tiếp xúc với mặt đường. Thêm thời điểm người từ vỉa hè bước vào làn xe và đổi độ sáng nền nhà để có cả ca người dễ thấy lẫn ca tương phản thấp.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt chắn đoạn đường cong trong khu nhà thấp, phía phải có bãi cỏ và cây. Người ở bên trái tâm ảnh, ngay trước bánh sau; thân người tối hơn thân xe nhưng vẫn thấy toàn bộ. Ảnh giữ tình huống người trước bus của S-01; giao thông nền vắng và mưa khó nhận ra, phần đường còn có những mảng phản xạ khá phẳng.
- Nhận xét nhãn: Person 45×129 px, visibility 1,000 được tách khỏi bánh sau dù hai box chồng nhau. Bus có visibility 0,980; box/mask khớp phần nhìn thấy. Giữ cả hai, không loại người chỉ vì box người giao với box xe buýt: chồng box không đồng nghĩa bị che.
- Cần cải thiện kịch bản: Bổ sung góc camera theo hướng cong của làn đường, đặt bus chéo thay vì luôn ngang. Thử đổi trang phục sáng/tối của người trên cùng nền và tăng biểu hiện đường ướt để tránh chỉ thay nền nhà mà độ khó không thay đổi.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chắn đường trước nền tường gạch và cây có tán vàng bên phải. Người ở giữa ảnh, nhỏ hơn các ca chụp gần nhưng vẫn hiện toàn thân. Đèn đường và nền trời tối phù hợp chập tối; mưa không nổi bật, đường có các mảng phản sáng dạng ô và xe buýt tạo cảm giác nhấc bánh khỏi đường.
- Nhận xét nhãn: Person 38×115 px, visibility 1,000 vẫn đủ rõ để giữ, không thuộc nhóm vật quá nhỏ. Bus 544×239 px, visibility 0,989; mask người tách khỏi thân bus và box không mất đầu/chân. Không thấy thêm xe con rõ ràng ngoài hai vật đã có nhãn.
- Cần cải thiện kịch bản: Giữ ảnh làm mức kích thước người trung bình, thêm người ở xa hơn và trang phục khác. Kiểm tra độ cao bus, bóng bánh và vật liệu mặt đường; đối chiếu các mức mưa 42/70 để tránh ảnh chỉ có những vùng phản sáng phẳng.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chiếm gần toàn bộ phần trên của đường, mái nghiêng nhẹ trên ảnh; nền phải là dãy nhà cao tầng với cửa cuốn. Người nằm trước bánh sau bên trái, lộ toàn thân. Có đường phản sáng nhưng chưa thấy mưa rõ; cấu trúc S-01 có mặt, song nền giao thông bị bus che gần hết.
- Nhận xét nhãn: Bus có box 680×302 px, visibility 0,978; person 52×146 px, visibility 1,000. Mask người và bánh xe phân tách được dù chồng hình; khung người bao sát dáng bước và đủ lớn để giữ. Không kéo box người theo toàn bộ bánh xe nằm phía sau.
- Cần cải thiện kịch bản: Thêm khoảng cách bus–camera 15–18 m bên cạnh mức 10–12 m yêu cầu để giảm tỷ lệ bus trong ảnh. Cho người bắt đầu phía sau đuôi xe rồi đi ra, lấy nhiều mức lộ thân thay vì chỉ thời điểm đã hiện đầy đủ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt gần tường đá bên phải, có vùng đèn chiếu rất sáng trên tường; người ở phía phải tâm ảnh và hơi chìm trong nền tối. Phía trái bus có một phần xe nền, dưới gầm còn một dải xe khác. Cảnh phù hợp tối và đường ướt của S-01 nhưng chủ thể người chưa bị che.
- Nhận xét nhãn: Giữ person 36×113 px, visibility 1,000 và bus 0,989. `car #17` ở mép trái bus có box 23×29 px, visibility 0,265: có thể giữ làm ca nhỏ bị che sau khi rà kỹ. `car #2` chỉ 80×6 px, visibility 0,028, nên lọc khỏi tập thông thường. Hai xe có mức hữu ích khác nhau, không nên quyết định chỉ dựa vào tên lớp.
- Cần cải thiện kịch bản: Dịch xe nền sang trái thêm để có các mức lộ khoảng 25%, 50% và toàn thân xe. Bổ sung người ló khỏi đầu bus, đồng thời điều chỉnh góc đèn để so sánh ca chói tường với ca chiếu sáng đều hơn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh gần tường đá và dải phân cách giống nhóm ảnh 04/15, nhưng người ở gần giữa làn hơn. Xe con đỏ phía phải bị cắt bởi mép ảnh. Xe buýt chắn ngang và người trước xe phù hợp S-01; dấu hiệu mưa vẫn yếu, mật độ nhìn thấy chỉ gồm vài vật.
- Nhận xét nhãn: Bus visibility 0,987, person 48×140 px với visibility 1,000 nên giữ. `car #14` có box 181×59 px kết thúc ở mép phải ảnh, visibility 0,968; nhãn bám phần xe còn trong khung. Đây là ca cắt mép ảnh, cần phân biệt với xe bị vật khác che và không tự suy diễn phần ngoài ảnh.
- Cần cải thiện kịch bản: Giữ ca xe đỏ cắt mép và thêm bản xe nằm trọn khung bằng cách đổi thời điểm chụp. Thay quỹ đạo người để có thời điểm bị đầu xe buýt che; thay đổi góc bus/đèn để nhóm cảnh tường đá không chỉ khác vị trí người.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt chắn ngang từ dải phân cách trái đến gần tường phải, người ở sát vùng bánh trước bên phải. Dù gần mép đầu xe, người đã hiện toàn thân; ảnh chưa có khoảnh khắc xuất hiện từ sau bus mà S-01 muốn bổ sung. Trời tối và đường phản sáng, chưa thấy xe con rõ hoặc mưa nổi bật.
- Nhận xét nhãn: Person 38×122 px, visibility 0,999, gần như không bị che; không gán mức che khuất cao chỉ vì người nằm cạnh bánh xe. Bus visibility 0,981; box bao phần gương và bánh còn thấy. Giữ hai nhãn này làm ca người ở gần mép xe nhưng đã lộ rõ.
- Cần cải thiện kịch bản: Cho người đi từ phía sau đầu bus sang vùng hiện tại và chụp sớm hơn, khi chỉ lộ đầu/thân một phần. Kiểm tra bánh sau có đặt đúng mặt đường gần bó vỉa, thêm xe con ở vị trí không bị bus chắn hoàn toàn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ngoài người mặc đồ nâu trước bus, ảnh có thêm người mặc áo xanh trên vỉa hè phải, cạnh ghế và thùng rác. Cả hai hiện toàn thân; đây là một ca có thêm người nền, giúp S-01 đa dạng hơn nhưng chưa có người khuất sau xe. Đường sáng và phản chiếu đèn, mưa chưa rõ.
- Nhận xét nhãn: Hai người được tách thành `person #3` 48×145 px, visibility 0,999 và `person #7` 53×187 px, visibility 1,000; box không gộp người với ghế hoặc thùng rác. Bus visibility 0,978. Nên giữ cả ba nhãn, đặc biệt người bên phải vì bổ sung kích thước và trang phục khác người chính.
- Cần cải thiện kịch bản: Giữ biến thể hai người, cho một người đứng chờ trên vỉa hè và người còn lại xuất hiện từ sau bus. Lấy các thời điểm hai người tách nhau/chồng nhau trên ảnh, đồng thời thay vị trí để người nền không luôn ở mép phải.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt lớn và nghiêng nhẹ trong khung, phía sau là tường gạch dài và nhà mái ngói. Người ở nửa trái, bước trước bánh sau. Bầu trời tối, mặt đường có các mảng sáng và đường nối khá rõ; tình huống người trước bus đạt về bố cục nhưng xe có cảm giác thiếu tiếp xúc chắc với nền đường.
- Nhận xét nhãn: Person 53×148 px, visibility 1,000 có box bao cả hai chân đang tách. Bus 656×298 px, visibility 0,984; phần người không bị nhập vào mask bus. Giữ hai nhãn, đồng thời ghi riêng nghi vấn về độ chân thực của cảnh thay vì coi đó là lỗi tọa độ box.
- Cần cải thiện kịch bản: Kiểm tra độ nghiêng/độ cao bus theo mặt đường và chất lượng phản xạ nền. Thêm frame người bước ra từ đuôi xe, cùng các biến thể trang phục khác để giảm lặp người mặc đồ nâu trên nền thân bus trắng.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus chiếm phần lớn chiều ngang, giữa dải phân cách trái và hàng rào trắng/cây bên phải. Người lớn, rõ toàn thân ở giữa-phải; phía phải mặt đường có mũi tên rẽ. Ánh sáng tối và phản xạ đường phù hợp một phần S-01, nhưng nền phía trước bị bus che mạnh nên thiếu tình huống giao thông khác.
- Nhận xét nhãn: Box bus 726×292 px rộng nhất trong 30 ảnh, visibility 0,986; vẫn nằm trong biên ảnh. Person 52×163 px, visibility 1,000 đủ lớn, mask bám đầu/tay/chân. Giữ hai nhãn, nhưng không để những ca bus quá lớn chiếm tỷ trọng quá cao trong tập huấn luyện.
- Cần cải thiện kịch bản: Thêm mức khoảng cách 15 và 20 m để bus bớt chiếm ảnh, đồng thời giữ một phần ca gần làm tình huống khó. Tạo người bị che ở cả hai mép bus và xe nền tại nhánh rẽ để tăng nội dung ngoài cặp bus–person.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh tại giao lộ có đèn tín hiệu đỏ và nhà phố hai bên. Bus chắn ngang khu vực giao lộ, người đứng gần giữa ảnh với dáng hẹp theo góc nhìn. Bối cảnh tối hợp S-01 nhưng giao lộ gần như trống, dấu hiệu mưa không mạnh và người không bị che.
- Nhận xét nhãn: Person có box 27×126 px, visibility 1,000; chiều rộng nhỏ do dáng/góc nhìn chứ không phải mất phần thân. Box vẫn bao sát người và nên giữ. Bus visibility 0,988, mask/box khớp phần nhìn thấy; đèn tín hiệu không thuộc ba lớp cần đánh giá.
- Cần cải thiện kịch bản: Bổ sung các hướng thân người khác nhau và xe dừng/chạy ở các nhánh giao lộ. Gắn vị trí bus với một tình huống có lý do rõ ràng, như xe đang quay đầu hoặc chắn đường do sự cố, rồi thêm frame người ló khỏi xe.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt nằm ngang dưới kết cấu đường trên cao; đầu xe ở gần cột trụ bên phải. Người hiện toàn thân trước bánh trước. Đường có phản xạ và vùng đèn vàng dưới dầm; ảnh thể hiện người trước bus nhưng mái che làm việc đánh giá mưa của S-01 bị hạn chế.
- Nhận xét nhãn: Person 41×128 px, visibility 1,000, không bị cột bên phải che. Bus visibility 0,986; box bao gương cạnh cột và mask tách khỏi nền kết cấu cầu. Giữ hai vật; vị trí bus gần cột là vấn đề cần rà bố trí cảnh, chưa phải bằng chứng nhãn sai.
- Cần cải thiện kịch bản: Dịch bus cách cột và kiểm tra va chạm, sau đó chụp ở cả dưới cầu và vùng đường hở. Bổ sung người ở phía bên kia bus để có che khuất thật, thay vì chỉ thay nền cầu mà người luôn hiện đầy đủ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ, phía sau có kết cấu đường trên cao; người đi trước nửa đuôi xe bên trái. Một xe con tối màu ló ra phía trái bus, đèn chiếu xuống mặt đường. Ảnh có tương tác nhiều xe và người theo S-01, nhưng người chính vẫn lộ toàn thân; trời tối và đường phản sáng, chưa thấy vệt mưa rõ.
- Nhận xét nhãn: Giữ bus 687×271 px, visibility 0,985 và person 54×154 px, visibility 1,000; mask người tách khỏi bánh sau xe buýt. `car #4` bên trái có box 129×77 px, visibility 0,580, còn đủ phần đầu/thân để giữ làm ca xe bị che. Ngược lại, `car #2` chỉ có box 6×2 px, 9 pixel nhìn thấy và visibility 0,001; không thể nhận dạng tin cậy bằng mắt, nên lọc khỏi tập box thông thường.
- Cần cải thiện kịch bản: Giữ tương tác xe con ló ra bên trái, lấy thêm các mức che khác nhau bằng cách đổi vị trí xe. Chuyển người từ trước thân bus sang đường đi bắt đầu sau đuôi bus để tạo khoảnh khắc xuất hiện bất ngờ. Kiểm tra độ cao và khoảng cách giữa các xe trước khi chụp.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột bê tông lớn ở tiền cảnh bên trái che một phần đuôi xe buýt trong hầm; người trước bánh trước vẫn hiện toàn thân. Đèn trên tường phải tạo vùng sáng mạnh, còn phần trái đường tối hơn. Ảnh có vật che cố định và chênh lệch sáng đáng chú ý, nhưng chưa thể hiện người bị che; mái hầm cũng hạn chế đánh giá mưa ngoài trời của S-01.
- Nhận xét nhãn: Bus có visibility 0,862, box 552×249 px bao các phần xe còn nhìn thấy. Mask không tô lên phần cột che xe; vùng nền/cột nằm trong hình chữ nhật không tự động là lỗi box. Person 44×137 px, visibility 1,000 có khung sát đầu và chân; nên giữ cả hai nhãn, phân biệt bus bị cột che với người hiện rõ phía trước.
- Cần cải thiện kịch bản: Thử dịch ngang camera để thu được các mức cột che xe khác nhau, đồng thời kiểm tra bus không giao cắt cột hoặc tường. Bổ sung đường đi người từ sau cột/xe ra làn đường và một bộ ảnh ở cửa hầm để quan sát được điều kiện mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bus lớn nằm ngang dưới đường trên cao, giữa ghế và bụi cây bên trái với dãy cửa màu xanh nhạt bên phải. Người ở gần giữa đường, hiện rõ trước thân xe; mặt đường sáng và có phản xạ. Bố cục người trước xe buýt phù hợp S-01, nhưng nền giao thông bị che nhiều; bánh xe có cảm giác chưa tiếp xúc tự nhiên với mặt đường.
- Nhận xét nhãn: Giữ bus 683×282 px, visibility 0,984 và person 49×153 px, visibility 1,000. Box người bao đủ tay, chân; mask tách người khỏi dải xanh trên thân bus. Ghế và bụi cây không thuộc ba lớp của bài, không được tính là thiếu nhãn. Với các vật chính nhìn thấy, chưa phát hiện nhầm lớp rõ ràng.
- Cần cải thiện kịch bản: Kiểm tra độ cao xe, bánh và bóng tiếp xúc; thử chụp sau khi xe đã ổn định trên mặt đường. Thêm góc bus chéo đường và mức khoảng cách 15–18 m để lộ thêm nền; đặt xe con ở nhánh có thể nhìn thấy, bổ sung người bước ra từ sau bus.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột trụ lớn giữa ảnh che phần giữa xe buýt, trong khi người đứng ngay trước vùng chân cột rất tối. Người khó phân biệt trên RGB do tương phản thấp, không phải chỉ còn đầu hay bị cột che phần thân. Đường hầm cong sang phải, có phản xạ đèn trên nền; ảnh hữu ích cho ca thiếu sáng nhưng chưa đủ để chứng minh điều kiện mưa ngoài trời của S-01.
- Nhận xét nhãn: Bus có visibility 0,660, thấp nhất trong 30 ảnh; mask chia thành các phần hai bên cột và box 628×274 px bao chung các phần nhìn thấy là hợp lý. Person 53×150 px có visibility 1,000; overlay thể hiện đủ dáng người phía trước cột. Giữ hai nhãn, đánh dấu ảnh cần rà kỹ độ tương phản; không dùng visibility để đo độ sáng hoặc kết luận người bị che.
- Cần cải thiện kịch bản: Giữ ảnh làm ca người hiện toàn thân nhưng thiếu sáng. Tạo thêm một biến thể có ánh sáng vừa đủ thấy đường viền người và một biến thể người thực sự ở sau cột rồi bước ra. Dịch bus khỏi vùng có khả năng giao cắt chân trụ, kiểm tra va chạm và tiếp xúc mặt đường.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt chắn ngay khu vực vạch qua đường; người ở gần đầu xe bên phải và tối hơn rõ so với nhiều ảnh trước. Có một phần xe đỏ ló sau đầu bus, ánh đèn quét sáng mặt đường bên phải. Vạch qua đường giúp tình huống S-01 có ngữ cảnh rõ hơn, nhưng người đã lộ toàn thân; dấu hiệu mưa vẫn chưa rõ dù mặt đường phản sáng.
- Nhận xét nhãn: Giữ bus visibility 0,987 và person 33×117 px, visibility 1,000; người tối nhưng box vẫn bao đủ phần nhìn thấy. `car #6` bên phải có box 57×36 px, visibility 0,457, có thể giữ làm ca nhỏ bị che. `car #2` chỉ 3×3 px, 7 pixel nhìn thấy, visibility 0,002; nên loại khỏi tập box thông thường vì RGB không cung cấp đủ hình dạng để nhận dạng.
- Cần cải thiện kịch bản: Giữ vị trí vạch qua đường, tạo chuỗi thời điểm người từ sau bus bước ra và đi qua vạch. Điều chỉnh xe đỏ để có các mức lộ thân khác nhau; thử thay ánh sáng/đèn chiếu nhằm có cả ca tương phản thấp và ca nhìn rõ mà vẫn giữ bối cảnh chập tối.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường uốn dưới kết cấu trên cao có ánh đèn vàng; bus chắn ngang gần nhà và tường gạch bên phải. Người ở giữa đường, lộ toàn thân; mặt đường có những vùng phản xạ dạng mảng. S-01 đạt ở cặp người–bus trong ánh sáng tối, nhưng giao thông phía xa rất khó thấy và cảnh có mái che không thể hiện rõ mưa.
- Nhận xét nhãn: Giữ bus 654×279 px, visibility 0,987 và person 48×146 px, visibility 1,000. Metadata có thêm `car #4` rất xa bên trái với box 9×4 px, chỉ 27 pixel nhìn thấy dù visibility 1,000. Đây là ví dụ vật không bị che nhưng vẫn quá nhỏ; đề xuất lọc nhãn xe này khỏi tập thông thường, không quyết định giữ chỉ vì visibility cao.
- Cần cải thiện kịch bản: Đưa xe nền lại gần hoặc chọn thời điểm xe vào vùng đủ lớn trong camera. Bổ sung người từ sau đầu/đuôi bus, kiểm tra độ cao bus so với mặt đường và chất lượng phản xạ. Chụp thêm đoạn không có mái che với cùng thiết lập thời tiết để so sánh biểu hiện mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Một mảng tường lớn bên trái che đuôi bus và thu hẹp góc nhìn xuống đường; bên phải là tường đá với vùng đèn sáng. Người gần bánh sau, sát vùng tối bên trái nên khó nhận ra trên RGB, nhưng vẫn thấy dáng đứng/đi khi quan sát kỹ. Ảnh thể hiện hạn chế tầm nhìn trong S-01, song vật bị che rõ là bus, còn người chủ yếu khó thấy do thiếu sáng.
- Nhận xét nhãn: Bus visibility 0,797, box 492×243 px bắt đầu tại phần xe ló khỏi tường; không nên mở rộng box để đoán phần đuôi khuất. Person 29×131 px, visibility 1,000 có mask riêng, không bị nhập vào tường hoặc bánh xe. Giữ ảnh như ca tương phản thấp và bus bị che; nhãn người không phải ví dụ che khuất mạnh theo metadata.
- Cần cải thiện kịch bản: Dịch camera sang phải để tạo cặp ảnh trước/sau khi phần đuôi bus lộ ra, kiểm tra khoảng cách an toàn với tường. Cho người bắt đầu thật sự sau góc tường hoặc sau bus rồi xuất hiện, bổ sung một mức chiếu sáng vừa đủ để phân biệt tác động của che khuất và bóng tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt chiếm phần lớn đường trước dãy nhà cao tầng có cửa cuốn. Người chính mặc đồ nâu ở gần đầu xe; thêm một người mặc áo tối và quần xanh ở xa hơn, gần mép phải. Cảnh có hai người ở hai độ sâu khác nhau, đa dạng hơn các ảnh chỉ có người chính, nhưng cả hai gần như hiện toàn thân; đường phản sáng còn mưa chưa nổi bật.
- Nhận xét nhãn: Giữ bus visibility 0,980, `person #3` 53×152 px với visibility 1,000 và `person #29` 40×92 px với visibility 0,999. Hai người có box riêng, người nền vẫn đủ lớn để giữ. Box người nền kết thúc tại x=944 trong ảnh rộng 960 px, nên gần mép nhưng chưa bị cắt biên; không gán cắt mép chỉ vì đứng sát bên phải.
- Cần cải thiện kịch bản: Giữ biến thể hai người, thêm hướng đi và trang phục khác nhau. Điều chỉnh thời điểm để một người còn sau bus, người kia đã ra vùng nhìn thấy; bổ sung vị trí người nền ở bên trái/giữa để tránh luôn nằm sát mép phải.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bus nằm ngang khu vực giao lộ có đèn tín hiệu và cột đèn trắng phía phải; người ở trước bánh sau, bên trái tâm ảnh. Nền trời tối, mặt đường sáng và phản chiếu; đường viền người/bánh xe hơi mềm khi xem RGB. Bố cục chính của S-01 có mặt, nhưng người không bị che và không thấy xe con rõ trong khung.
- Nhận xét nhãn: Person 40×131 px, visibility 1,000 có box bao đủ dáng người; mask tách người khỏi bánh sau dù hình chiếu chồng nhau. Bus 598×245 px, visibility 0,982 bám phần xe nhìn thấy. Giữ cả hai; chưa có căn cứ coi đường viền RGB hơi mềm là box lệch, cũng chưa đủ thông tin để quy nguyên nhân cho chuyển động.
- Cần cải thiện kịch bản: Bổ sung xe tại các nhánh giao lộ và lấy thời điểm chúng lọt vào khung. Thử các góc bus chéo hơn, thêm người vừa ló khỏi đuôi bus; kiểm tra thiết lập chụp nếu cần ảnh đường viền rõ hơn, rồi giữ riêng một phần ảnh mềm để đánh giá độ khó.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm ngang sát tường đá bên phải; đèn tạo vùng chói trên tường và phản xạ trên đường. Người ở nửa phải, trước thân xe gần bánh trước, vẫn hiện toàn thân. Một phần xe con lộ thành dải thấp dưới đuôi bus; ảnh phù hợp cảnh tối và đường ướt của S-01 nhưng chưa cho thấy người xuất hiện từ sau xe hoặc mưa rõ rệt.
- Nhận xét nhãn: Giữ bus 539×226 px, visibility 0,985 và person 38×117 px, visibility 1,000; box/mask của hai vật chính bám phần nhìn thấy. `car #2` chỉ còn box 81×11 px, 428 pixel nhìn thấy và visibility 0,094. Nhãn xe con có dữ liệu mask tương ứng nhưng thiếu hình dạng nhận biết; đề xuất lọc khỏi tập thông thường hoặc giữ riêng để rà ca che khuất cực mạnh.
- Cần cải thiện kịch bản: Dịch xe con để lộ thêm đầu/thân thay vì chỉ dải dưới gầm. Đặt bus cách tường hợp lý và kiểm tra độ cao bánh; thử đổi góc đèn để giảm chói tường. Chụp thêm các thời điểm người còn bị đầu bus che một phần.

## Tổng kết cả lô

**Đánh giá chung:** Lô ảnh thể hiện được bố cục cốt lõi của S-01: xe buýt gần như ngang đường, người ở phía trước xe và ánh sáng tối. Tuy nhiên, phần người xuất hiện từ sau vật che chưa được thể hiện tốt trong 30 ảnh được chọn. Đường thường có phản xạ, nhưng vệt mưa khó nhận ra; những ảnh trong hầm hoặc dưới cầu còn hạn chế việc đánh giá mưa ngoài trời. Chỉ từ ảnh RGB không thể xác nhận chính xác khoảng cách 10–12 m, góc mặt trời −8° hoặc giá trị mưa 42; các giá trị đó là cấu hình yêu cầu, không phải số đo suy ra từ ảnh.

**Số liệu đối chiếu:** Thống kê dưới đây lấy từ `labels_carla/objects.json`, chỉ tính đối tượng có `bbox_xywh` khác `null`. Một đối tượng xuất hiện ở nhiều ảnh được tính theo từng ảnh, không phải số đối tượng duy nhất trong thế giới mô phỏng.

| Chỉ tiêu | Kết quả | Ý nghĩa |
|---|---:|---|
| Ảnh đã xem | 30, đều 960×540 px | Đủ danh sách review; mỗi ảnh có RGB và overlay |
| Box nhìn thấy | 76: 30 bus, 32 person, 14 car | Đây là số trước mọi đề xuất lọc |
| Người chính `person #3` | Có ở 30/30 ảnh | Bố cục và kiểu người chính lặp lại nhiều |
| Ảnh có thêm người nhìn thấy | 2/30: ảnh 16 và 28 | Độ đa dạng số người còn thấp |
| Visibility của 32 nhãn person nhìn thấy | 0,999–1,000 | Không có ca người nhìn thấy một phần với mức che khuất đáng kể trong bộ chọn này |
| Ảnh có ít nhất một box car | 10/30 | 20 ảnh còn lại không có car nhìn thấy theo nhãn; không suy ra số xe toàn bản đồ |
| Box car có ít nhất một cạnh dưới 20 px | 8/14 | Nhiều nhãn đúng theo mask nhưng quá nhỏ/mỏng để nhận dạng |
| Visibility của bus | 0,660–0,989 | Có ca bus bị cây, cột hoặc tường che, rõ ở ảnh 02, 04, 22, 24, 27 |

Đã đối chiếu bằng dữ liệu pixel: box và `visible_pixels` khớp instance mask ở cả 30 ảnh; class mask cũng khớp ánh xạ 1=`person`, 2=`car`, 3=`bus`. Đây là kiểm tra **nhất quán giữa các file nhãn**, không chứng minh tuyệt đối mọi nhãn đều đúng với nội dung RGB. Quan sát overlay chưa cho thấy lỗi nhầm lớp rõ ràng ở các vật chính; các mảnh xe chỉ vài pixel cần được xử lý riêng.

**3 vấn đề lặp lại nhiều nhất:**

1. **Người gần như luôn hiện đầy đủ, bố cục và ngoại hình lặp lại.** Cả 30 ảnh đều có người chính mặc đồ nâu trước cùng kiểu xe buýt; toàn bộ 32 box người nhìn thấy có visibility ít nhất 0,999. Ảnh 24 và 27 khó thấy người vì nền tối, không phải ca người bị che mạnh. Nền cảnh thay đổi nhưng tình huống người vừa ló ra sau xe, vốn quan trọng với mục tiêu dữ liệu nguy hiểm/hiếm, còn thiếu.
2. **Giao thông nhìn thấy ít, nhãn car thường chỉ là mảnh nhỏ.** Chỉ 10/30 ảnh có car với box khác `null`; 8/14 box car có chiều rộng hoặc chiều cao dưới 20 px. Ví dụ ảnh 21 chỉ còn một xe 6×2 px, ảnh 25 có xe 3×3 px. Ảnh 26 có xe 9×4 px dù visibility bằng 1, cho thấy cần xem đồng thời kích thước và mức che. Các xe rõ hơn ở ảnh 04, 07, 14, 21 có giá trị bổ sung nhưng chưa đủ cân bằng với bus/person.
3. **Độ chân thực và biểu hiện thời tiết còn hạn chế.** Nhiều ảnh có cảm giác bánh bus nhấc khỏi đường, đặt sát hoặc giao cắt cảnh tĩnh: ví dụ 02/04 gần cây và bó vỉa, 05/11/17/23 có tiếp xúc bánh–đường thiếu tự nhiên, 20/24 gần trụ cầu. Đây là dấu hiệu cần kiểm tra trong mô phỏng, chưa khẳng định nguyên nhân chỉ từ ảnh. Đường phản sáng nhưng vệt mưa khó thấy; nhóm 08/22/24 nằm trong hầm, nhóm 20/23/26 dưới đường trên cao không đủ đại diện cho đêm mưa ngoài trời.

**Tình huống còn thiếu:**

- Người vừa ló đầu/thân khỏi đầu hoặc đuôi bus, người còn bị che khoảng 25–75%, và các thời điểm tiếp theo khi đã ra hết. Đối tượng có box `null` không thay thế được ca nhìn thấy một phần để học nhận dạng.
- Người khác chiều cao, trang phục và hướng đi; trẻ em, nhóm nhiều người; người ở các khoảng cách khác nhau. Hai người nền trong ảnh 16/28 mới bổ sung được một phần đa dạng này.
- Xe con nhìn thấy đủ lớn ở trước, cạnh và sau bus; xe cắt mép, bị che vừa và hiện toàn bộ với tỷ lệ hợp lý. Giữ cả ca khó, nhưng tránh để phần lớn nhãn car chỉ còn dải dưới gầm.
- Mưa thể hiện rõ ngoài trời, các mức sáng tối khác nhau, sương/ngược sáng và ánh đèn gây chói có kiểm soát; cần phân biệt ảnh tối với ảnh bị che khuất.
- Bus ở nhiều góc và khoảng cách, tình huống dừng đón khách có ngữ cảnh, đường hẹp và giao thông đông. Nhu cầu này liên hệ với các nhóm ảnh AI G1–G5; bối cảnh Việt Nam là yêu cầu của phần ảnh AI, không dùng để kết luận Town03 sai yêu cầu S-01.

**Đề xuất kịch bản cho lần chạy sau:**

| Hạng mục | Thay đổi thử nghiệm | Cách kiểm tra đầu ra |
|---|---|---|
| Mốc đối chiếu | Giữ một lượt đúng cấu hình S-01: Town03, seed 1729, khoảng cách 10–12 m, mưa 42, mặt trời −8° | Dùng làm mẫu so sánh; ghi riêng cấu hình thực tế của mọi lượt biến thể |
| Vị trí bus | Kiểm tra điểm đặt xe, va chạm với cây/cột/tường, độ cao bánh; chụp sau khi trạng thái xe ổn định | Rà tiếp xúc bánh–đường và cảnh tĩnh trên RGB; đối chiếu trạng thái mô phỏng nếu có |
| Người xuất hiện | Đặt quỹ đạo bắt đầu sau đầu/đuôi bus; lấy các mức visibility mục tiêu khoảng 0,25, 0,50, 0,75 và gần 1 | Kiểm tra visibility thu được sau khi render, không coi mục tiêu là giá trị đã đạt |
| Đa dạng người | Thay nhiều kiểu nhân vật/trang phục, hướng đi; thêm ca hai người ở vị trí khác nhau | Kiểm tra số người nhìn thấy, kích thước box và mức che; tránh chỉ lặp người chính hiện đầy đủ |
| Xe nền | Đổi điểm xuất hiện và thời điểm chụp để xe lọt vào camera; có xe hiện toàn bộ và xe bị che vừa | Thống kê số ảnh có car đủ kích thước, thay vì chỉ dựa vào số xe tối đa trên bản đồ |
| Góc và khoảng cách | Bổ sung khoảng cách 15 và 20 m cùng góc bus chéo khoảng 45°/60° so với hướng xe camera, bên cạnh bố cục gần ngang ban đầu | Đây là lượt mở rộng ngoài S-01 gốc; so sánh tỷ lệ bus chiếm ảnh và độ rõ của người |
| Mưa và ánh sáng | So sánh mưa 42 với 60–70; chụp ngoài trời, cửa hầm và trong hầm thành các nhóm riêng; thử mặt trời −8° và −12° | Xem trực tiếp vệt mưa, phản xạ, độ tương phản của người và vùng chói; chọn cấu hình theo chất lượng ảnh thực tế |

Các giá trị trên là phương án thử nghiệm, chưa được chạy hoặc chứng minh cải thiện chất lượng. Với lượt sau, cần lấy mẫu cả trước, trong và sau lúc người xuất hiện; tránh chỉ chọn frame đã nhìn thấy trọn người. Nếu chia train/validation sau này, nên tách theo lượt chạy hoặc cảnh để các frame quá giống nhau không nằm ở cả hai tập.

**Đề xuất xử lý nhãn hiện có:** Giữ các box bus/person và các xe đủ rõ; đưa 8 box car quá nhỏ/mỏng vào diện lọc hoặc rà soát riêng: ảnh 05 `#4`, 07 `#7`, 08 `#2`, 13 `#2`, 21 `#2`, 25 `#2`, 26 `#4`, 30 `#2`. Ngưỡng một cạnh dưới 20 px là đề xuất sàng lọc cho lô này, không phải bằng chứng nhãn sai. Nếu áp dụng đúng danh sách đó thì còn 68 box (30 bus, 32 person, 6 car); đây chỉ là số lượng dự kiến, báo cáo chưa sửa hay xóa nhãn gốc. Các ca car nhỏ nhưng còn hình dạng như ảnh 13 `#17` và 25 `#6` nên được rà bằng RGB trước khi quyết định giữ. Ảnh 07 và 14 có xe cắt mép; giữ box theo phần nằm trong ảnh, không suy đoán phần ngoài khung.
