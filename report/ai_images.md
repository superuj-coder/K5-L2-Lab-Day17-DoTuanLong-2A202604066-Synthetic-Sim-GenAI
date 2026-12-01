# Ảnh sinh bằng AI

- **Model / công cụ:** công cụ tạo ảnh tích hợp `image_gen` trong phiên làm việc Codex, dùng chế độ tạo ảnh mới từ mô tả văn bản. Không sử dụng Stable Diffusion/Colab trong lần tạo này.
- **Ngày thực hiện:** 01/12/2026.
- **Số ảnh được công cụ trả về:** 25. **Số ảnh giữ lại:** 25. **Số ảnh trả về bị loại sau rà:** 0.
- **Số lượt gọi công cụ:** 26; một lượt G1 đầu tiên bị bộ lọc đầu ra từ chối và không trả ảnh. Prompt G1 được đổi sang cảnh giao thông đã dừng tại vạch qua đường; prompt đầu tiên và trạng thái lỗi được lưu trong [ai_prompts.json](ai_prompts.json).
- **Định dạng:** 25 PNG, mỗi ảnh 1672×941 px, tỷ lệ gần 16:9; giữ nguyên file đầu ra, không crop, resize, ghép ảnh hoặc vẽ nhãn lên ảnh.
- **Prompt:** toàn văn prompt thực tế của từng ảnh ở cuối báo cáo và trong [ai_prompts.json](ai_prompts.json), kèm kích thước, SHA-256 và nhận xét rà ảnh.
- **Trạng thái gán nhãn:** đã hoàn thành [boxes.xml](../ai_images/boxes.xml) cho 25 ảnh, gồm **145 box: 84 person, 41 car, 20 bus**. Đã mở lại bằng bộ đọc XML của dự án, đối chiếu ảnh có box và sửa các lỗi rõ ràng sau lần gán đầu.

## Phân bố bộ ảnh

Đối chiếu [SCENARIO.md](../SCENARIO.md), bộ ảnh có đủ 5 nhóm, mỗi nhóm 5 ảnh, tổng 25 ảnh. Mỗi file là một cảnh riêng từ một lượt sinh ảnh thành công, không phải các mảnh cắt từ ảnh ghép.

| Nhóm | Kịch bản | Ảnh nhận | Ảnh loại | Ảnh giữ | Tên file |
|---|---|---:|---:|---:|---|
| G1 | Trẻ xuất hiện từ sau xe buýt đang đỗ | 5 | 0 | 5 | `g1_01.png` – `g1_05.png` |
| G2 | Đêm mưa, người băng qua đường | 5 | 0 | 5 | `g2_01.png` – `g2_05.png` |
| G3 | Ngõ hẹp ban ngày, người và xe đỗ | 5 | 0 | 5 | `g3_01.png` – `g3_05.png` |
| G4 | Sương mù hoặc ngược sáng | 5 | 0 | 5 | `g4_01.png` – `g4_05.png` |
| G5 | Giờ tan tầm đông đúc | 5 | 0 | 5 | `g5_01.png` – `g5_05.png` |
| **Tổng** | | **25** | **0** | **25** | |

Ảnh dùng các dấu hiệu bối cảnh như nhà ống, ngõ, cây ven đường, dây điện, cửa hàng và xe máy để gợi đường phố Việt Nam. Địa danh trong prompt là định hướng tạo cảnh; đây không phải ảnh chụp thật hoặc dữ liệu xác thực vị trí.

## Cách tạo và chọn ảnh

1. Đọc các thiếu hụt trong [báo cáo CARLA](carla_review.md): người chính gần như luôn hiện toàn thân, ít xe con đủ rõ, thiếu thời tiết và mật độ giao thông đa dạng.
2. Viết 25 prompt riêng. G1 thay vị trí đầu/đuôi bus và trang phục; G2 thay áo mưa/ô và mức tối; G3 thay cấu trúc ngõ, người và xe đỗ; G4 có 3 ảnh sương và 2 ảnh ngược sáng; G5 có cảnh giao thông đông ban ngày và chạng vạng.
3. Yêu cầu góc nhìn camera trong xe, ảnh ngang, hình thể hợp lý, tiếp xúc bánh–đường, không có box/mask/chữ chú thích chèn lên ảnh.
4. Tạo từng ảnh độc lập bằng công cụ tích hợp, sao chép file gốc vào `ai_images/`, đặt tên theo nhóm.
5. Xem ảnh trả về để rà đúng nhóm, góc nhìn, vật chính, che khuất và lỗi hình thể rõ ràng. Không thấy lỗi nặng ở vật chính khiến cần loại cả ảnh; vẫn ghi lại sai lệch prompt và hạn chế chi tiết ở bảng dưới.
6. Kiểm tra 25 file đều giải mã được, mỗi nhóm đủ 5 và không có file trùng SHA-256. Không trùng file không đồng nghĩa mọi bố cục đều khác hoàn toàn.

## Nhận xét từng ảnh

| Ảnh | Quan sát và lưu ý khi gán nhãn |
|---|---|
| [g1_01.png](../ai_images/g1_01.png) | Trẻ đeo ba lô đỏ ló ở góc sau bus bên phải; xe con phía xa. Giữ ca che một phần, chỉ vẽ phần cơ thể nhìn thấy. |
| [g1_02.png](../ai_images/g1_02.png) | Trẻ xuất hiện ở góc trước minibus vàng bên trái; có người lớn và ô tô phía phải. Bổ sung góc tiếp cận khác, không suy ra mức che chính xác từ prompt. |
| [g1_03.png](../ai_images/g1_03.png) | Trẻ áo mưa vàng ló sau bus xanh trên đường ẩm; xe con phía trước đủ rõ. Bổ sung trang phục và mặt đường sau mưa. |
| [g1_04.png](../ai_images/g1_04.png) | Trẻ ba lô xanh đã bước ra khá nhiều khỏi góc minibus, có người lớn trên vỉa hè. Mức che ít hơn yêu cầu 'halfway'; giữ làm thời điểm sau khi ló ra. |
| [g1_05.png](../ai_images/g1_05.png) | Trẻ ló ở đầu bus bên trái, phần lớn thân còn bị che; người lớn đứng gần cổng trường. Có ô tô bị cắt ở mép phải, cần phân biệt cắt mép với che khuất. |
| [g2_01.png](../ai_images/g2_01.png) | Người áo mưa vàng qua vạch, bus sát phải và ô tô phía trước; mưa và phản xạ rõ. Thân bus bị cắt mép ảnh, box bao phần còn trong khung. |
| [g2_02.png](../ai_images/g2_02.png) | Người cầm ô tối đi qua giao lộ đêm mưa; ô tô lớn bên trái và bus ở xa. Phản sáng mạnh, không gộp ô và bóng phản chiếu thành cơ thể người. |
| [g2_03.png](../ai_images/g2_03.png) | Hai người mặc áo mưa khác màu băng qua; trời xanh sẫm ở thời điểm chuyển tối. Hai người tách nhau, bus và ô tô rõ; không mô tả là đêm đen hoàn toàn. |
| [g2_04.png](../ai_images/g2_04.png) | Người cầm ô trong suốt ở sát bus xanh bên phải, xe van phía xa. Phần người gần mép bus và các phản xạ cần phóng to khi gán box. |
| [g2_05.png](../ai_images/g2_05.png) | Người áo mưa xanh trên vạch, ô tô đỏ và bus phía trước; mưa dày, phản xạ đỏ rõ. Chi tiết xa mềm nhưng vật chính còn nhận dạng được. |
| [g3_01.png](../ai_images/g3_01.png) | Ngõ có sedan trái và van phải; một người mang túi gần camera, một người chỉ lộ đầu sau xe, một người ở xa. Cần rà cả người bị che mạnh. |
| [g3_02.png](../ai_images/g3_02.png) | Hai người đi giữa ngõ, thêm người bị hatchback phải che; xe tải nhẹ/van phía xa trái. Nhóm car của bài bao gồm cả xe tải và van. |
| [g3_03.png](../ai_images/g3_03.png) | Ngõ nắng với ô tô đỗ hai phía và ba người ở các độ sâu. Bóng cây làm ánh sáng không đều; người xa nhỏ hơn nhưng còn nhìn thấy rõ. |
| [g3_04.png](../ai_images/g3_04.png) | Ngõ ướt sau mưa, hai người đi cùng nhau và người cạnh cửa bị ô tô che phần dưới. Cần tách từng người, không vẽ một khung chung. |
| [g3_05.png](../ai_images/g3_05.png) | Người đội nón lá ở giữa, người phía sau xe xanh chỉ lộ phần trên, người khác ở xa. Không gộp túi cầm tay hoặc phản chiếu vào box cơ thể. |
| [g4_01.png](../ai_images/g4_01.png) | Sương dày làm bus, xe con và người áo đỏ giảm tương phản. Các vật gần còn đường viền; sương không tự động được coi là occluded do vật khác. |
| [g4_02.png](../ai_images/g4_02.png) | Minibus vàng bên trái, sedan gần và hai người bên phải, một người bị xe che. Tách ảnh hưởng của sương với che khuất hình học thực sự. |
| [g4_03.png](../ai_images/g4_03.png) | Ngược sáng mạnh với người qua vạch, sedan và bus phía trước. Viền người vẫn đọc được; vùng mặt trời chói là chủ đích của nhóm G4. |
| [g4_04.png](../ai_images/g4_04.png) | Ngược sáng cuối chiều, người cạnh cửa minibus, xe đỏ bên trái. Tư thế gần bước xuống xe hơn 'ló ở góc xe'; giữ vì đạt nhóm ngược sáng, ghi nhận sai lệch prompt. |
| [g4_05.png](../ai_images/g4_05.png) | Sương với người áo vàng gần bên trái và người nền mờ hơn, sedan gần và bus xa. Người nền cần rà theo kích thước ảnh gốc trước khi bỏ qua. |
| [g5_01.png](../ai_images/g5_01.png) | Giao lộ đông xe, bus phải, ô tô giữa và trái, ba người qua vạch cùng nhiều người đi xe máy. Có người nhìn qua kính bus; rà phần nhìn thấy nếu đủ rõ. |
| [g5_02.png](../ai_images/g5_02.png) | Hàng xe đông với bus trái, van giữa, ô tô và người đi xe máy; người đi bộ nằm giữa bus và sedan. Cần gán từng người có thể phân biệt, kể cả bị che. |
| [g5_03.png](../ai_images/g5_03.png) | Giao lộ ban ngày, hai người qua vạch, hàng ô tô và xe máy, bus ngang ở xa. Đối tượng nền nhỏ/chồng lấp cần phóng to để quyết định. |
| [g5_04.png](../ai_images/g5_04.png) | Giờ tan tầm chạng vạng sau mưa, bus xanh, ô tô, xe máy và người qua đường/vỉa hè. Số người thực tế nhiều hơn con số mô tả; gán theo ảnh, không theo prompt. |
| [g5_05.png](../ai_images/g5_05.png) | Đường đông với xe vàng, nhiều ô tô và xe máy; người qua vạch và một người ló ở góc sau bus phải. Vùng người sát bus cần rà kỹ biên cơ thể, tránh gộp vào thân xe. |

## Lỗi và hạn chế quan sát được

- **Không bám hoàn toàn vào mức che yêu cầu.** `g1_04.png` cho trẻ bước ra gần hết dù prompt muốn còn bị che một phần đáng kể. Giữ ảnh làm ca sau khi xuất hiện; không ghi một tỷ lệ visibility chính xác vì ảnh AI không có mask/metadata mô phỏng để đo.
- **Quan hệ người–xe đôi khi đổi ý nghĩa.** `g4_04.png` giống người bước xuống cửa xe hơn là ló ra từ góc xe; ảnh vẫn phù hợp G4 nhờ ngược sáng, nhưng không dùng làm bằng chứng rằng prompt che khuất đã đạt đúng.
- **Số người, màu sắc và chi tiết nhỏ có thể khác mô tả.** Ví dụ `g5_04.png` có nhiều người hơn số dự kiến. Gán nhãn theo đối tượng thực sự nhìn thấy, không lấy số lượng trong prompt làm đáp án.
- **Chi tiết nền, chữ và biểu tượng không được kiểm soát hoàn toàn.** Dù yêu cầu xe không thương hiệu, một số ảnh vẫn có biểu tượng giống logo, chữ trên xe/biển hiệu hoặc biển số trống. Chúng không phải nhãn lớp và không dùng để suy ra hãng, địa điểm hay danh tính.
- **Ảnh đông người và ảnh mưa/sương khó gán hơn.** Người nền, người qua kính bus, tay/chân gần xe và phản xạ có thể mờ hoặc chồng lấp. Cần phóng to ảnh gốc, tránh gán nhãn bóng phản chiếu như một người/xe mới.
- **Một số bố cục còn lặp.** G1 thường là bus sát lề và trẻ ở góc xe; G3 thường có hai xe đỗ hai phía; ảnh nhiều nhóm có cờ/nhà ống lặp lại. Bộ ảnh đạt số lượng và nhóm kịch bản nhưng chưa đại diện đầy đủ mọi đường phố Việt Nam.
- **Đây là ảnh tĩnh.** Prompt có yêu cầu phương tiện dừng, nhưng không thể xác minh vận tốc hoặc diễn biến trước/sau chỉ bằng một ảnh.

## So với lô CARLA đã review

| Tiêu chí | Quan sát ở bộ ảnh AI này | Đối chiếu CARLA |
|---|---|---|
| Bối cảnh | Có ngõ, đường dân cư, giao lộ và cảnh đông xe gợi Việt Nam | CARLA có nhiều nền Town03 nhưng lặp bố cục bus ngang đường |
| Đa dạng người | Có trẻ, người lớn, người mang túi/ô/áo mưa và người đi xe máy | 30 ảnh CARLA đều có người chính cùng kiểu; chỉ 2 ảnh có thêm người nhìn thấy |
| Che khuất | Nhiều ca người ló ở góc bus hoặc sau ô tô, như G1 và G3 | 32 nhãn person nhìn thấy của CARLA có visibility 0,999–1,000 |
| Thời tiết/ánh sáng | G2 có mưa nhìn rõ; G4 có sương dày và ngược sáng | CARLA có đường phản sáng nhưng vệt mưa khó thấy, nhiều ảnh có mái che |
| Độ chân thực thị giác | Vật liệu, nhà phố và tiếp xúc bánh–đường nhìn tự nhiên hơn ở nhiều ảnh | Một số ảnh CARLA có cảm giác bus nhấc bánh hoặc giao cắt cây/cột |
| Kiểm soát và đo lường | Không kiểm soát chính xác mức che, vị trí, số lượng; không có camera calibration, depth hay mask chuẩn đi kèm | Mô phỏng có cấu hình kịch bản và metadata; bộ CARLA của bài có box/mask/visibility sẵn |
| Gán nhãn | Phải vẽ và rà thủ công; ảnh đông đúc có nhiều đối tượng nhỏ | Nhãn mô phỏng có thể kiểm tra nhất quán bằng dữ liệu pixel |
| Khả năng đánh giá | Chưa huấn luyện mô hình nên chưa biết ảnh AI có cải thiện độ chính xác hay không | Không kết luận ảnh AI tốt hơn cho huấn luyện chỉ vì nhìn giống ảnh thật hơn |

## Kết quả gán nhãn và kiểm tra

File nộp: [ai_images/boxes.xml](../ai_images/boxes.xml), định dạng CVAT for images 1.1, task `Day17-ai-images`. Thống kê tính theo số box trong từng ảnh; một đối tượng xuất hiện ở nhiều ảnh không được suy ra là cùng một cá thể.

| Nhóm | Số ảnh | person | car | bus | Tổng box |
|---|---:|---:|---:|---:|---:|
| G1 | 5 | 8 | 5 | 5 | 18 |
| G2 | 5 | 7 | 5 | 5 | 17 |
| G3 | 5 | 15 | 10 | 0 | 25 |
| G4 | 5 | 8 | 5 | 5 | 18 |
| G5 | 5 | 46 | 16 | 5 | 67 |
| **Tổng** | **25** | **84** | **41** | **20** | **145** |

**Quy tắc áp dụng:** box bao phần nhìn thấy, mỗi đối tượng một box; người đi xe máy vẫn thuộc `person`, bản thân xe máy/xe đạp không gán. Ô tô con, xe tải và van thuộc `car`; xe buýt/xe khách thuộc `bus`. Không gán bóng phản chiếu, không kéo box theo phần cơ thể suy đoán nằm sau xe. Vật quá nhỏ hoặc không thể phân biệt rõ trong nền mưa/sương không được suy đoán thêm. `occluded` dùng cho che khuất bởi vật khác; `truncated` dùng cho đối tượng bị cắt ở mép ảnh. Hai thuộc tính có thể cùng đúng.

**Rà sau lần gán đầu:** XML ban đầu có 116 box (57 person, 38 car, 21 bus). Đã sửa 33 box có sẵn và bổ sung 29 box (27 person, 2 car), giữ nguyên 25 ảnh gốc. Các sửa đổi chính:

- Đổi xe tải nhẹ ở `g3_02.png` từ `bus` thành `car`, đúng bảng lớp của bài.
- Thu box người bị ô tô che ở `g3_01.png`, `g3_02.png`, `g3_05.png` và `g4_02.png` về phần thực sự nhìn thấy; thêm người ở cửa nhà trong `g3_04.png`.
- Loại phần ô ra khỏi box người trong `g2_02.png`; bổ sung người nhìn rõ qua kính bus ở `g2_03.png`, `g5_01.png`, `g5_02.png`.
- Bổ sung người đi xe máy, người bị che và xe nền còn thiếu ở G5; chỉnh các box người đi xe máy để bao cả tay/chân còn nhìn thấy, không chỉ phần thân trên. Thêm người ló sau bus trong `g5_05.png`.
- Rà lại các cờ che khuất/cắt mép; sửa box bus trong `g1_05.png` để bao cả gương còn nằm trong ảnh.

**Kiểm tra cấu trúc:** bộ đọc `simkit.cvat.parse_xml` chấp nhận toàn bộ 25 ảnh; tên file và kích thước 1672×941 khớp ảnh gốc; không trùng/thiếu ảnh, không sai lớp, không có box rỗng hoặc vượt biên. Có 63 box bật `occluded` và 17 box bật `truncated`; đây là số cờ trong XML, không phải tỷ lệ visibility đo bằng mask. SHA-256 của ảnh được đối chiếu với [ai_prompts.json](ai_prompts.json) để xác nhận ảnh gốc không đổi.

**Giới hạn:** tọa độ được rà thủ công trên RGB, không có instance mask chuẩn để chứng minh độ chính xác từng pixel. G5 còn nhiều chi tiết nền nhỏ, chồng lấp; kiểm tra XML hợp lệ không đồng nghĩa chứng minh không còn bất kỳ sai sót thị giác nào. Chưa huấn luyện hoặc đánh giá mô hình trên bộ nhãn này.

Muốn xem hoặc sửa tiếp, dùng **Git Bash tại thư mục gốc dự án**:

```bash
python scripts/label_ai.py --resume ai_images/boxes.xml
```

Mở lại `out/label_ai.html` trong trình duyệt và tải lại trang để nhận dữ liệu mới. Sau khi sửa, bấm **Tải XML**; đổi tên `genai.xml` thành `boxes.xml`, thay file trong `ai_images/`, rồi chạy lại lệnh trên để kiểm tra. Không chạy lệnh thiếu `--resume` khi muốn nạp nhãn đã làm. Nếu thay đổi nhãn sau bước này, cần cập nhật lại các số liệu trong báo cáo.

## Prompt thực tế của 25 ảnh

Prompt dưới đây là nguyên văn đầu vào cho các lượt sinh ảnh thành công. Các tỷ lệ, vị trí và số lượng trong prompt là yêu cầu tạo ảnh, không phải số liệu đo được từ kết quả.

<details>
<summary>g1_01.png — G1</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A calm residential street in Hanoi in overcast daylight. A white-and-blue bus is parked parallel to the right curb just before a zebra crossing. A school-age child with a red backpack is walking onto the crossing from behind the rear corner of the stationary bus; part of the torso remains occluded by the bus while the head and one leg are visible. All traffic is stopped. A silver sedan is visible in the distance. Vietnamese tube houses, potted plants and utility wires. Show the bus corner physically hiding part of the child, not a child simply standing in front of its side.
```

</details>

<details>
<summary>g1_02.png — G1</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A quiet leafy residential road in Da Nang, bright morning. A yellow minibus is parked along the left curb, its front angled slightly toward the camera. A child in a white school shirt and navy shorts is emerging from behind its front corner toward a marked crossing, with part of the body hidden. An accompanying adult is visible farther along the sidewalk. A white hatchback waits on the right. All vehicles stationary. Low houses with gates and flowering trees; ordinary school-day scene.
```

</details>

<details>
<summary>g1_03.png — G1</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A residential street in Ho Chi Minh City after light rain in daylight. A green city bus is parked at the right curb. At the zebra crossing behind it, a child in a yellow raincoat is stepping out from behind the parked bus, just becoming visible around the rear corner, partial body occlusion. A grey sedan waits beyond the crossing. All traffic stopped. Damp road with small puddles, narrow shop houses, no heavy rain. Make physical occlusion and realistic child anatomy clear.
```

</details>

<details>
<summary>g1_04.png — G1</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A small-town Vietnamese neighborhood in soft late-afternoon light. A cream-colored school minibus is stationary beside the right sidewalk. A child wearing a blue backpack is halfway emerging at the rear corner at a zebra crossing; the minibus hides one side of the body. A parent waits on the sidewalk, and a red compact car is stopped on the far side. Tiled-roof houses and boundary walls. Calm supervised crossing, all vehicles stopped, no dramatic action.
```

</details>

<details>
<summary>g1_05.png — G1</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese residential school street in diffuse cloudy morning light. A parked blue-and-white city bus sits along the left curb, front facing the camera. A school-age child wearing a green backpack is just becoming visible from behind its front corner, with head and upper torso visible and part of the legs hidden by the bus. An adult on the nearby pavement supervises the marked crossing. A beige sedan waits on the right. All traffic stopped. Tube houses and small street trees, straightforward realistic dashcam composition.
```

</details>

<details>
<summary>g2_01.png — G2</summary>

```text
Generate one photorealistic landscape 16:9 dashcam photograph for a road-scene dataset. A stationary car looks forward along a Hanoi street at night in heavy rain. An adult pedestrian in a yellow raincoat walks across a marked zebra crossing, clearly visible in the headlights. A city bus is stopped at the right curb, a dark sedan waits beyond the crossing, and several Vietnamese tube houses and small shops form the background. Visible falling rain, wet asphalt reflections, realistic anatomy and vehicle geometry, tires touching the ground, natural low-light camera texture. Camera about 1.6 metres above the road, only a slim dashboard edge at the bottom. All vehicles are stopped safely. No image labels, bounding boxes, captions, timestamps, watermarks or panels; one continuous scene. Fictional unbranded vehicles.
```

</details>

<details>
<summary>g2_02.png — G2</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Hanoi intersection at night in heavy rain. An adult carrying a dark blue umbrella crosses a marked pedestrian crossing from right to left, their legs and silhouette clearly visible. A white sedan is stopped to the left and a green city bus waits beyond the intersection. Orange street lamps, blurred shopfront light reflections on wet asphalt, visible rain streaks and a few windshield droplets away from the main subject. All vehicles stopped.
```

</details>

<details>
<summary>g2_03.png — G2</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A narrow Vietnamese urban avenue at blue-hour night in sustained rain. Two adults in separate dark-red and pale-grey raincoats walk across the street at a crossing, a few metres apart. A city bus waits on the left and a compact silver car is stopped to the right. Low-rise shops, warm street lights, puddles and visible falling rain. Keep both pedestrians anatomically distinct, readable full-body silhouettes despite the rain; no umbrella hiding the entire head.
```

</details>

<details>
<summary>g2_04.png — G2</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese city street late at night in heavy rain, seen from a stopped car. An adult in dark trousers and a light shirt under a transparent umbrella is crossing ahead of a stationary blue bus; part of the pedestrian is occluded by the bus corner. A white van waits farther away. Wet asphalt, bright but controlled headlight reflections, unmistakable rain streaks, closed shop fronts and utility cables. Pedestrian remains identifiable, not swallowed by darkness.
```

</details>

<details>
<summary>g2_05.png — G2</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A rain-soaked Hanoi residential boulevard at night. One adult wearing a blue hooded raincoat walks across a zebra crossing left to right. A maroon sedan and a white city bus wait in distinct lanes behind the crossing. Broad wet-road reflections of red brake lights and white streetlights, visible heavy rain, apartment balconies and roadside trees. Slight natural low-light grain, no excessive motion blur; all vehicles stationary.
```

</details>

<details>
<summary>g3_01.png — G3</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A narrow Vietnamese residential alley in clear daytime. One silver sedan parked tightly against the left wall and a white van parked on the right leave a small passage. Three adults walk at different depths: one nearby carrying groceries, another partly hidden behind the sedan, one farther down. Tube houses, gates, potted plants and overhead cables. Physically plausible alley width and vehicles; no bus needed. Clear human boundaries and natural daylight.
```

</details>

<details>
<summary>g3_02.png — G3</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A narrow Hanoi alley in overcast midday light. A dark hatchback is parked at the right curb, a small delivery van farther left. Two adults walk toward the camera, one person is half hidden by the parked hatchback. Weathered yellow walls, balconies, a few parked scooters, small doorway shops. No busy crowd or bus. Maintain usable walkway space and distinct human anatomy.
```

</details>

<details>
<summary>g3_03.png — G3</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A sunlit narrow residential lane in Da Nang at midday. A white sedan parked on the left, a compact red car on the right farther away, and three pedestrians spaced along the alley. An older adult carries a shopping bag near a gate, a second adult walks past the white car, a third is farther away. Tiled roofs, low walls, shaded porches, potted plants. Realistic harsh sunlight and shadow boundaries, daytime dashcam.
```

</details>

<details>
<summary>g3_04.png — G3</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese neighborhood alley during daylight after rain. Parked beige sedan on the right and small grey van on the left, damp concrete pavement with puddles. Two adults walking side by side in the center and one person partially occluded by a car at a doorway. Narrow multistory houses, metal gates, utility cables. Preserve separate bodies and realistic distances, no bus, no dramatic scene.
```

</details>

<details>
<summary>g3_05.png — G3</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A narrow Ho Chi Minh City lane in bright diffused daytime light. A blue compact car parked left, a white sedan parked right beyond it. One adult in a conical hat walks carrying a small bag; another adult is visible from waist upward behind the parked car; a third walks in the background. Small storefronts, balconies and leafy planters. Moderate perspective depth, visible foreground car wheels, believable everyday traffic layout.
```

</details>

<details>
<summary>g4_01.png — G4</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese suburban road at dawn in dense white fog. A white bus is ahead in the right lane, a dark sedan slightly closer in the left lane, and an adult pedestrian in a red jacket on the right roadside. Subjects partly faded by atmospheric fog but their silhouettes remain identifiable. Low houses, roadside trees disappear into fog, moist asphalt, neutral cool light. Distinguish reduced contrast from geometric occlusion.
```

</details>

<details>
<summary>g4_02.png — G4</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese mountain-town street in thick morning fog. A yellow minibus parked to the left, a grey sedan ahead, and two adults on the right roadside wearing different coats. One adult partially hidden by the sedan while the other is fully visible. Low tiled-roof homes, faint tree silhouettes, wet pavement. Genuine fog depth with clear nearer objects and fading distance, no cinematic fantasy.
```

</details>

<details>
<summary>g4_03.png — G4</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese urban boulevard in strong low sunrise backlight. A city bus and a silver sedan are stopped ahead, with an adult walking across a marked crossing between the camera and the bus. Sun near the horizon creates controlled glare and rim light, but human and vehicle outlines remain visible and not completely clipped. Apartment buildings, roadside trees, dry pavement. Natural dashcam exposure, no artificial lens-flare graphics.
```

</details>

<details>
<summary>g4_04.png — G4</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese residential main road at sunset with strong backlighting through light haze. A white minibus is stationary at the right curb, a red compact car waits ahead left, and one adult in a pale shirt steps out from the minibus corner, partly occluded. Long shadows, recognizable low-rise houses and electric poles. Keep the pedestrian and tire-road contacts legible despite glare; realistic camera contrast.
```

</details>

<details>
<summary>g4_05.png — G4</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A straight Vietnamese peri-urban road in dense morning fog. A green-and-white city bus farther ahead and a black sedan closer to the camera; an adult wearing a yellow jacket walks on the left roadside. A second pedestrian is faint but still anatomically coherent farther back. Moist road with subdued reflections, utility poles and modest houses fading with distance. A natural low-contrast photograph with clear nearer silhouettes.
```

</details>

<details>
<summary>g5_01.png — G5</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A crowded Hanoi avenue at evening rush hour in daylight. Traffic is stopped at an intersection: one city bus in the right lane, several cars at distinct distances, a moderate cluster of motorbike riders, and three pedestrians crossing at a zebra crossing. Vietnamese tube houses, sidewalks and trees. Dense yet readable composition, separate people and vehicles without fused anatomy, realistic lane organization.
```

</details>

<details>
<summary>g5_02.png — G5</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A busy Ho Chi Minh City boulevard at late-afternoon rush hour. Stationary traffic includes a blue city bus left, a white van and two sedans center and right, several helmeted motorbike riders, and adults walking along the sidewalks. A pedestrian partly hidden between a stopped sedan and bus. High-rise and shop-house mix, natural urban haze. Keep foreground objects large enough for bounding-box annotation, no chaotic pileup.
```

</details>

<details>
<summary>g5_03.png — G5</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A crowded Vietnamese city intersection during overcast daytime rush hour. A cream city bus waits across the far side, three cars queue ahead of the dashcam, several motorbike riders wait in the adjacent lane. Two adult pedestrians cross a zebra crossing in the foreground with a gap between them. Dense shopfronts and utility cables, ordinary grey light. Coherent perspective, distinct limbs and vehicle structures, stationary traffic.
```

</details>

<details>
<summary>g5_04.png — G5</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A busy Vietnamese urban street at twilight rush hour after rain has stopped. A green bus and several sedans queue with brake lights, helmeted motorbike riders wait beside them, and three adults walk along a sidewalk and at a crossing. Damp-road reflections and mixed warm streetlights, blue dusk sky, Vietnamese shop houses. Crowded but with identifiable people and vehicle boundaries. Natural documentary dashcam appearance.
```

</details>

<details>
<summary>g5_05.png — G5</summary>

```text
Use case: photorealistic-natural. Generate ONE independent landscape 16:9 documentary dashcam photograph for a synthetic Vietnamese road-scene object-detection dataset. Forward-facing camera inside a stationary passenger car, height about 1.6 m, realistic wide-angle perspective and a thin dashboard edge at the bottom. Vietnamese architecture and right-hand traffic. Coherent human anatomy, plausible vehicle structure, grounded tires, clear separate silhouettes for annotation of person, car and bus. Natural camera texture. No collisions or injuries. No bounding boxes, masks, captions, watermarks, timestamps, collage or multiple panels. Fictional people and unbranded vehicles. Scene: A Vietnamese city avenue during late-afternoon school-and-work rush hour. One white city bus at the right curb, a taxi-like unbranded yellow sedan and two dark cars queued ahead, several motorbike riders, and adults crossing at a marked crossing. One pedestrian partly hidden by the bus rear corner and another fully visible. Apartment blocks, small shops and roadside trees. Traffic stationary, believable road width, readable dense scene without merged bodies.
```

</details>
