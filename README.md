# Bánh Mì Xôi Mặn Bà Tuyền

Game web mô phỏng quản lý quán Bánh Mì & Xôi, chơi trên điện thoại (mobile-first), lấy cảm hứng từ lối chơi của Tiệm Mì Cay.

## Tính năng
- Hai quầy Bánh Mì và Xôi, mỗi quầy có nguyên liệu và công thức riêng.
- Khách gọi món, có thanh kiên nhẫn; chạm chọn nguyên liệu để làm đúng đơn.
- Nhập hàng, quản lý kho, giá chợ đổi mỗi ngày; báo cáo doanh thu và lợi nhuận cuối ngày.
- Mở món mới, nâng cấp quầy, thuê nhân viên, trang trí quán.
- Nhiệm vụ và cấp quán (1 đến 10). Tiến trình tự lưu trong trình duyệt.

## Chạy
Mở `index.html` bằng trình duyệt, hoặc bật GitHub Pages cho repo này. Không cần cài đặt hay build.

## Cập nhật mới
- Hình bánh mì và hộp xôi vẽ ghép theo nguyên liệu, hiệu ứng chế biến và giao món.
- Chạm nhầm khách không còn bị phạt.
- Khách có biểu cảm, bong bóng thoại và 8 khách quen với độ thân thiết.
- Âm thanh tổng hợp mới, nhạc nền tùy chọn, chuyển động mượt hơn.

## Quản lý kinh doanh (mới)
- **Chợ biến động**: giá đổi theo cung cầu và sự kiện (mưa lớn, khan trứng, heo về nhiều, lễ hội, gà vào mùa, nếp mới). Xem giá hôm nay, hôm qua, xu hướng và lịch sử giá 7 ngày.
- **Thương lái quen**: Chú Bảy, Cô Hoa, Bà Năm, Anh Tài. Trả giá có tỷ lệ thành công, có thể bị từ chối hoặc ra giá lại, mua nhiều được chiết khấu.
- **Độ thân thiết** mở giá sỉ, ưu tiên hàng và hợp đồng giữ giá 3 đến 5 ngày (thiếu số lượng tối thiểu sẽ bị phạt).
- **Dự báo** khách, tỷ lệ bánh mì/xôi và món bán chạy từ lịch sử 3 đến 5 ngày, khách quen và cấp quán. Chỉ hiện khoảng ước tính.
- **Chuẩn bị nhập hàng**: tồn kho, số món làm được, nguyên liệu thiếu và số lượng gợi ý theo dự báo.

## Hạn dùng và kho lạnh (mới)
- Mỗi lần nhập là một **lô** riêng (số lượng, giá vốn, ngày nhập, hạn). Món làm ra dùng lô cũ trước (FIFO).
- Mỗi nguyên liệu có hạn riêng. Hàng hết hạn bị loại sau khi đóng cửa, không hỏng giữa lúc bán, và được tính vào chi phí và lợi nhuận cuối ngày.
- **Kho lạnh**: mỗi cấp thêm sức chứa và kéo dài hạn dùng 15% (tối đa 60%).
- **Nhập khẩn cấp**: đang bán chịu thêm 15% phí, trước giờ mở cửa và sau khi đóng cửa mua giá thường. Hiển thị giá gốc, phí và tổng.
- Save cũ tự chuyển thành các lô hàng, không mất tiền hay tiến trình.

## Chế biến có kỹ năng (mới)
- Ghép đúng công thức rồi bấm GIAO (hoặc chạm khách) để vào bước nướng/xới: chạm khi vạch trắng vào vùng vàng.
- Hoàn hảo bán giá cao hơn kèm boa thêm, ngon là giá thường, tạm được giảm giá. Trượt ngoài vùng thì món cháy hoặc sống, mất nguyên liệu.
- Liên tiếp hoàn hảo hoặc ngon tạo combo tăng giá bán. Vùng vàng thu hẹp và vạch chạy nhanh dần theo ngày và độ phức tạp món.
- Bấm GIAO với đĩa sai công thức từ 3 nguyên liệu sẽ mất nguyên liệu. Chạm nhầm khách làm khách chờ mất thêm 3 giây.
- Khách đông hơn và kiên nhẫn ngắn hơn một chút. Nhân viên vẫn tự làm món như cũ.

## Nâng cấp hình ảnh (mới)
- 21 nguyên liệu và 8 món trang trí đổi từ emoji sang icon SVG vẽ riêng, đồng bộ trên mọi máy.
- Món ăn có bóng, vân vỏ bánh, hạt mè, rau mùi, hành lá và hơi nóng khi hoàn thành.
- Quầy có nồi hấp xôi, bảng thực đơn, chai tương ớt, rổ rau cùng đồ trang trí đã mua.
- Khách đa dạng: trẻ em, học sinh, người lớn, cụ già; nhiều kiểu tóc, nón lá, khăn rằn, mũ bảo hiểm, râu, khẩu trang, kính, áo bà ba, áo đồng phục, áo shipper. Biểu cảm: vui, đói, sốt ruột, lo, giận, ngạc nhiên khi nhận món, yêu thích.
- Hiệu ứng: lửa nướng và hơi xới, màu bánh đổi từ sống đến cháy, tia sáng khi hoàn hảo, khói khi cháy, món bay theo cung, combo có ngọn lửa.

## Sửa lỗi theo review
- Mục **Chuẩn bị**: nút Mua / Mua tất cả giờ mua đúng nguồn rẻ nhất đang hiển thị (thương lái hoặc chợ lẻ), tính đúng giá và phí.
- **Lợi nhuận cuối ngày** đã trừ phạt hợp đồng thương lái trước khi ghi vào lịch sử, khớp với tiền thực còn lại.
- Mini-game nấu: nới độ khó ở ngày cao (vùng chạm không nhỏ quá, tốc độ có trần thấp hơn) cho màn hình cảm ứng.

## Cân bằng kinh doanh
- Nguyên liệu đắt hơn ~1,7 lần (biên lãi còn ~45%), nên giá chợ/thương lái thực sự quan trọng.
- Thêm chi phí cố định mỗi ngày: thuê mặt bằng + điện nước (tăng theo cấp); lương nhân viên cao hơn.
- Giảm thưởng lên cấp, khách quen, nhiệm vụ; giá nâng cấp quầy giảm một nửa cho khớp thu nhập mới.
- Hết vốn: gia đình cho vay 40.000đ nhưng ghi nợ 44.000đ, tự trừ 30% lợi nhuận mỗi ngày.

## Gọn lại và bổ sung
- Gộp tab Dự báo vào "Dự báo & chuẩn bị" (Kho còn 3 tab), nút ngoài màn chính cũng gộp.
- Thêm "Sổ sách quán": tiền, chi phí cố định mỗi ngày, lãi trung bình, nợ (hiện ở tab trên và menu tạm dừng).
- Thêm sao lưu/khôi phục tiến trình bằng mã (menu tạm dừng); hướng dẫn thêm phần chi phí và nợ.

## Gộp nguồn mua và trả giá chợ lẻ
- Kho còn 2 tab: **Nhập hàng** (chợ lẻ + thương lái cùng một chỗ, mỗi nguyên liệu hiện cả giá thương lái rẻ nhất) và **Dự báo & chuẩn bị**.
- Đổi tên "Cửa hàng" thành **Đầu tư** (mở món, nâng cấp, nhân viên, trang trí) để khỏi nhầm là nơi mua nguyên liệu.
- Thêm **Trả giá ở chợ lẻ**: chọn số lượng và mức bớt 5/10/15%, có thể bị từ chối, bị phản giá hoặc được bớt; 3 lượt mỗi ngày; phí khẩn cấp vẫn tính khi đang bán.

## Nâng cấp cách bán hàng
- **Đơn dặn riêng** (từ cấp 2): khách dặn bỏ hoặc thêm một nguyên liệu; làm đúng được +10% giá, làm công thức thường thì khách không nhận. Nhân viên cũng làm đúng đơn dặn.
- Đã bỏ bước nướng bánh và múc xôi: GIAO rồi chạm đúng lúc ở thanh hoàn thiện.

## Hướng dẫn thực hành
- Lần đầu chơi: lời chào ngắn rồi **hướng dẫn thực hành** 3 bước (ghép món, GIAO, hoàn thiện) với một khách thật; thời gian dừng trong lúc hướng dẫn, nút cần bấm được làm nổi, có nút Bỏ qua. Làm lại từ menu Tạm dừng.

## Nâng cấp giao diện
- Tia nắng + bụi sáng trong quán, nút bóng có vệt sáng, xu bay vào ví khi giao món, pháo giấy khi lãi cuối ngày.
- Dọn gọn thẻ chuẩn bị (gom cảnh báo, bỏ nút trùng), thanh trên không cắt số tiền, bong bóng thoại nhỏ hơn.
- Order to và rõ hơn, khu khách tự giãn theo màn hình nên đơn thứ 2 không bị che; bỏ đơn "bỏ nguyên liệu" (chỉ còn đơn thêm topping).
- Đơn dặn "KHÔNG X": thẻ hiện công thức gốc có icon gạch + nhãn đỏ; nếu lỡ cho X vẫn giao được nhưng -45% giá, mất tip, -0,15 sao (sai dặn). Đúng dặn vẫn vào mini-game. Ẩn bảng hiệu trên màn hình thấp để hiện đủ nguyên liệu 2 đơn.
- Thẻ khách xếp lại (mặt + thanh kiên nhẫn cùng hàng), nhãn dặn 1 dòng, ô nguyên liệu thấp hơn trên màn hình thấp: 2 đơn luôn hiện đủ.
- Bỏ đơn dặn riêng. Thay bằng khách đặc biệt (cấp 3+, ~10%): 📸 Blogger (chỉ giao HOÀN HẢO mới được +0,3 sao và giá x1,5; không thì -0,1 sao) và 💎 Khách sộp (trả gấp đôi nhưng kiên nhẫn ngắn).
- Khách trả giá (cấp 2+, ~14%, icon 💬): xin bớt 10-20%; chọn bớt thì khách vui, giữ giá thì 50% bị chê keo kiệt. Hệ thống đánh giá: mỗi khách để lại 1-5 sao + bình luận, tổng kết cuối ngày và mục "Đánh giá gần đây" trong Nhiệm vụ; điểm trung bình kéo uy tín quán (tối đa ±0,15 sao/ngày).
- Trả giá mua hàng: quen mặt người bán (mỗi lần mặc cả thành công tăng cơ hội), tâm trạng 3 kiên nhẫn/món/ngày (ép giá quá thì giận, mất quen mặt), khen hàng, dùng giá thương lái rẻ hơn làm đòn bẩy.
- Đánh giá thực tế: khách chỉ đăng một phần (chê đăng nhiều hơn khen), bình luận theo trải nghiệm (món, tốc độ, chất lượng, giá), điểm quán = trung bình các đánh giá gần nhất, biểu đồ 5→1 sao, trả lời hoặc tặng phiếu 20.000đ để khách sửa đánh giá (tối đa 3 lượt/ngày). Bấm chip ★ để mở.
- Đã bỏ tính năng khách trả giá khi bán (giữ trả giá khi mua nguyên liệu).

- Bánh mì có 3 bước phụ: tách bánh, quét mỡ hành, rót nước tương (tắt được trong menu Tạm dừng).
- Mini game ở Kho: chọn bánh mì ngon, nấu xôi giữ lửa (3 lượt/ngày).
- Công cụ nâng cấp (dao bén, nồi hấp lớn, chổi và bình rót), bảng Tay nghề, 14 thành tựu, quán đổi diện mạo theo cấp.
- Làm bánh mì: tách bánh + quét mỡ hành trước, rồi mới bỏ nhân; Nước tương là nguyên liệu riêng.
- Bánh mì: cắt bánh trước khi bỏ nhân; xôi: múc xôi trước. Mỡ hành và xịt nước tương (ít/nhiều/không) theo khách dặn, đúng ý được thưởng, sai ý bị trừ tiền và sao.
- Khách dặn mỡ hành/nước tương ảnh hưởng việc nhận món; thêm Trứng cút, Chả lụa, Thịt kho, Muối mè và 3 món xôi (lạc muối mè, thịt kho, thập cẩm); múc xôi là giữ-thả xúc 2 muỗng; hiệu ứng cắt bánh và múc xôi mới.
- Sửa lỗi giá NaN ở nguyên liệu mới; trứng cút vào Xôi mặn; múc xôi đổi thành chạm nồi 3 lần.
- Nước tương 3 mức: Ít / Nhiều / bỏ. Thêm 7 nâng cấp (biển hiệu, ghế đệm, bảng giá, nụ cười, bếp than, sổ đi chợ, kệ kho) mở dần theo cấp quán.
- Điểm bán: Cổng trường (cấp 5), Chợ sáng (cấp 7), Bến xe (cấp 9). Mỗi ngày chọn một nơi, có sự kiện riêng, danh tiếng riêng, tiền xe 30.000đ.
- Chiếu bạc: bầu cua tôm cá và tài xỉu (nút 🎲 ở thẻ chuẩn bị và cuối ngày), tối đa 12 ván/ngày, cược tối đa nửa số tiền đang có
- Chiếu bạc nâng cấp: chén úp lắc rồi nhấc, xúc xắc phát sáng, xu rơi, chồng chip trên ô cược; bỏ giới hạn số ván
- Bầu cua: vẽ lại 6 biểu tượng bằng SVG (quả bầu hồ lô thay cho quả bí)
- Chiếu bạc thành tab riêng trên thanh dưới (cạnh Kho, Đầu tư, Nhiệm vụ, Thực đơn)
- Thiết kế lại màn hình chính: thanh trên phẳng gọn, thanh giờ mảnh, tab và thanh dưới sạch hơn, bảng chuẩn bị gọn hơn trên máy nhỏ
- Nút 🎮 Mini game ngay ở màn chuẩn bị (chọn chơi hoặc bỏ qua); ngày đầu có sẵn nước tương và mỡ hành
