# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trương Thị Thu Hà · MSSV: 2A202603780 · Mã học viên (`--team`): hv2A202603780

Máy đo: CPU Apple M2, số lõi 8, RAM 8 GB, hệ điều hành macOS Tahoe 26.2 (Docker chạy bằng OrbStack, giới hạn 6 GiB RAM, CPU không giới hạn), compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml` (Postgres ghim lõi 0–3, Qdrant ghim lõi 4–7). Lượt `fraud --index none` và `ramp` đầu tiên lỡ chạy với `compose.small.yaml` (2 lõi mỗi engine); tôi đã chạy lại với `compose.yaml` và mọi số dưới đây lấy từ các lượt sau.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng vào/ra (POS → cổng thanh toán → dịch vụ phê duyệt) | 15 | Hai chặng mạng nội bộ, TLS, cân bằng tải |
| Kiểm tra định dạng, lấy hồ sơ thẻ và feature | 10 | Đọc cache/khoá theo số thẻ |
| Rule engine (hạn mức, danh sách chặn, velocity) | 15 | Nhiều luật chạy tuần tự |
| Model chấm điểm gian lận | 20 | Tính điểm trên feature + điểm hàng xóm |
| Tra vector | ≤ 25 (p99) | Phần còn lại sau các bước bắt buộc; tra hàng xóm là đầu vào của model nên nằm trên đường găng |
| Quyết định, ghi log/audit (ghi bất đồng bộ phần nặng) | 5 | Chỉ ghi bản tối thiểu trên đường găng |
| Dự phòng (GC, retry, giật mạng) | 10 | Để đuôi các bước cộng lại không vượt 100 ms |

Vì sao SLO đặt trên p99 chứ không phải trung bình: trung bình che các lần chậm. Ở 2 000 giao dịch/giây, 1% chậm là 20 khách mỗi giây bị treo ở quầy thanh toán. Luồng phê duyệt gồm nhiều bước nối tiếp, đuôi chậm của từng bước cộng dồn thành đuôi của cả luồng, nên phải khống chế đuôi của từng thành phần. Ví dụ ngay trong lab: lượt `ramp` đầu tiên (cache lạnh) có p99 ở 1 client là 55,13 ms trong khi p50 chỉ 2,24 ms; trung bình không lộ ra vấn đề này.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): bộ nhớ 70 119 dòng × 10 chiều, 9 526 truy vấn (4 526 gian lận); lượt chạy với `compose.yaml` cho p50 = 8,714 ms, p99 = 10,775 ms (lượt đầu với 2 lõi: p50 8,871 ms, p99 9,416 ms); fill = 1, recall = 1, catch@1% = 0,8915. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: ở 70 119 dòng thì chưa cần, vì p99 10,8 ms nằm trong ngân sách 25 ms. Exact quét toàn bộ nên thời gian tăng xấp xỉ tuyến tính theo số dòng: p99 chạm 25 ms ở khoảng 70 119 × 25 / 10,775 ≈ 160 000 dòng. Đó là khi chỉ có 1 client; dưới tải đồng thời ngưỡng còn thấp hơn. Vậy từ vài trăm nghìn dòng trở lên (mức ngân hàng thật là hàng chục triệu đến hàng trăm triệu dòng) thì bắt buộc dùng ANN.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (lượt `pg-hnsw ef_search=40` lúc 17:08, `compose.yaml`, cache đã nóng):

| conc | QPS | p50 (ms) | p99 (ms) | L=X*R | srvCPU |
|---:|---:|---:|---:|---:|---:|
| 1 | 497,7 | 1,98 | 3,58 | 1,00 | 0,78 |
| 2 | 1 344,2 | 1,45 | 2,72 | 2,00 | 1,48 |
| 4 | 2 133,7 | 1,66 | 3,74 | 3,99 | 2,51 |
| 8 | 3 199,5 | 2,39 | 4,66 | 8,00 | 3,86 |
| 16 | 2 836,8 | 4,68 | 15,28 | 16,00 | 3,94 |
| 32 | 2 694,2 | 8,41 | 32,66 | 32,01 | 3,94 |
| 64 | 2 606,7 | 15,17 | 77,23 | 63,99 | 3,96 |

Đầu gối ở **8 client**: QPS đạt đỉnh 3 199,5 và `srvCPU` = 3,86, tức 4 lõi của Postgres đã gần bão hoà; từ 16 client QPS không tăng mà còn giảm, còn p99 tăng từ 4,66 lên 15,28 rồi 32,66 ms. Kiểm `L=X*R` so với `conc`: khớp ở mọi dòng (ví dụ 3 199,5 × 0,00250 s = 8,00). Đây là tải closed loop nên Little luôn đúng; sau đầu gối, phần `L` tăng thêm là yêu cầu đang xếp hàng chứ không phải đang được xử lý, nên latency tăng tỉ lệ với số client. Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: QPS cao nhất mà p99 vẫn ≤ 25 ms là 3 199,5 (8 client). 2 000 / 3 199,5 = 0,63, tức 1 máy chạy ở khoảng 63% công suất đỉnh. Tôi đề xuất **2 replica** (N+1): một máy hỏng thì máy còn lại vẫn gánh được 2 000 TPS, và khi cả hai cùng chạy mỗi máy chỉ ở khoảng 31% công suất, xa đầu gối. Lưu ý số này đo trên Cohere 100K (proxy độ khó, 768 chiều) và chỉ có tải đọc; dưới tải đọc + ghi của Phần D, cấu hình chọn đạt 2 486 QPS ở p99 17,46 ms (2 000 / 2 486 = 0,80), vẫn ra 2 replica theo N+1.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định (m=16, ef_construction=64) | 98,0 | 371,1 (index) | 829,5 | ef_search=20 | 0,9066 | 4 332,4 |
| pg-vchordrq | mặc định | 19,9 | 394,4 (index) | 858,6 | probes=10 | 0,9030 | 2 496,0 |
| qd-int8 | mặc định | 9,1 | 755,0 (disk) | 282,6 | ef=32 | 0,9015 | 4 607,6 |

Nguồn: `results/sweep.csv` (QPS đo với 8 client, 8 s mỗi điểm), `results/state.json`. Ở vùng recall 0,90–0,95, đường của qd-int8 nằm cao nhất trên `pareto.png`; ví dụ ở recall ≈ 0,95: qd-int8 ef=64 (0,9475) đạt 4 190,8 QPS, pg-hnsw ef_search=40 (0,9545) đạt 3 085,4, pg-vchordrq probes=20 (0,9522) chỉ 1 746,1.

VectorChord so với HNSW (thời gian build và cái giá phải trả): build nhanh hơn 98,0 / 19,9 ≈ **4,9 lần** vì IVF chỉ cần phân cụm (k-means) rồi gán vector vào 300 cụm, không phải dựng đồ thị. Cái giá là QPS thấp hơn ở cùng recall: ở recall ≈ 0,90 là 2 496,0 so với 4 332,4 (thấp hơn ~42%), ở recall ≈ 0,95 là 1 746,1 so với 3 085,4; muốn recall cao phải mở nhiều cụm (`probes`) nên chi phí mỗi truy vấn tăng nhanh. Dung lượng index gần như nhau (394,4 so với 371,1 MB). `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: tôi không đo `pg-halfvec` (không bắt buộc). Về lý thuyết, float16 dùng 2 byte thay 4 byte mỗi chiều nên phần vector giảm khoảng một nửa; QPS có thể tăng vì mỗi lần đọc trang và tính khoảng cách xử lý ít byte hơn, nhiều vector nằm vừa bộ nhớ đệm hơn. Đây là suy luận, không có số đo trong `results/`.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, ef_search=40, 8 client, `results/sweep.csv` dòng 6–8, cộng dòng 2 của lượt sweep đầu): QPS 2 177,6 / 3 206,0 / 3 210,2 (lượt sweep đầu: 3 085,4), recall 0,9545 ở cả bốn lần. Recall không đổi vì cùng một index và cùng bộ truy vấn thì đường duyệt đồ thị giống hệt. QPS dao động: bỏ lần đầu (chạy ngay sau lệnh khác, máy chưa ổn định) thì chênh 3 085–3 210, khoảng 4%; tính cả lần đầu thì chênh tới ~32%. Khác biệt tối thiểu đáng tin giữa hai cấu hình: chỉ coi hai cấu hình khác nhau khi QPS chênh **trên ~5%** và lặp lại được ở ít nhất 3 lần chạy liên tiếp đã làm nóng (so trung vị, không so một lần chạy). Một lần chạy đơn lẻ có thể lệch tới ~30% trên máy này (MacBook Air 8 GB, máy phát tải chạy chung máy).

**B3.** Bảng PaySim (`results/fraud.csv`, k = 10; mỗi cấu hình HNSW build 2 lần, ghi lần 1 / lần 2):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | — | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 10,775 |
| hnsw m=16, efc=64 | ef_search=5 | 0,4775 / 0,4841 | 0,5006 / 0,5005 | 0,8836 / 0,8862 | 0,9675 / 0,9673 | 0,536 / 0,482 |
| hnsw m=16, efc=64 | ef_search=10 | 0,9387 / 0,9627 | 1,0000 | 0,8820 / 0,8871 | 0,9787 / 0,9781 | 0,542 / 0,500 |
| hnsw m=16, efc=64 | ef_search=40 | 0,9517 / 0,9749 | 1,0000 | 0,8867 / 0,8909 | 0,9793 / 0,9792 | 0,618 / 0,623 |
| hnsw m=16, efc=64 | ef_search=100 | 0,9582 / 0,9806 | 1,0000 | 0,8902 / 0,8915 | 0,9795 / 0,9795 | 0,830 / 0,822 |
| hnsw m=4, efc=16 | ef_search=5 | 0,4497 / 0,4301 | 0,5007 / 0,5006 | 0,8489 / 0,8707 | 0,9531 / 0,9614 | 0,389 / 0,351 |
| hnsw m=4, efc=16 | ef_search=10 | 0,8313 / 0,7997 | 1,0000 | 0,8559 / 0,8776 | 0,9680 / 0,9735 | 0,346 / 0,435 |
| hnsw m=4, efc=16 | ef_search=40 | 0,8564 / 0,8341 | 1,0000 | 0,8743 / 0,8860 | 0,9734 / 0,9751 | 0,461 / 0,514 |
| ivfflat lists=265 | probes=1 | 0,8817 | 1,0000 | 0,8904 | 0,9783 | 0,606 |
| ivfflat lists=265 | probes=2 | 0,9795 | 1,0000 | 0,8920 | 0,9793 | 0,779 |
| ivfflat lists=265 | probes=32 | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 4,833 |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: HNSW `ef_search=5` (cả m=16 và m=4) có fill ≈ 0,50. Index chỉ giữ tối đa `ef_search` = 5 ứng viên nên với k = 10 chỉ trả được 5 dòng. Truy vấn **không báo lỗi**, chỉ âm thầm trả ít hàng xóm hơn; điểm gian lận khi đó tính trên 5 hàng xóm thay vì 10. Trong production phải theo dõi metric **tỉ lệ fill = số dòng trả về / k** (trung bình và phân vị thấp, cùng số truy vấn có ít hơn k kết quả), cảnh báo ngay khi dưới 1; kèm một ràng buộc cấu hình `ef_search ≥ k` kiểm trong CI.
- **B3b.** Mức giảm recall so với mức giảm catch@1% (so với exact: recall 1,0, catch 0,8915): (i) HNSW m=16 với `ef_search` nhỏ nhất (5): recall giảm ~0,52 (còn 0,48) nhưng catch chỉ giảm 0,005–0,008 (0,8836 / 0,8862); với ef_search=10 recall giảm 0,04–0,06, catch giảm 0,004–0,010. (ii) HNSW m=4: recall giảm 0,14–0,20 (0,80–0,86) và catch giảm 0,005–0,036 (0,8559–0,8860). Hai lần build của cùng cấu hình m=4 ef_search=10 cho catch 0,8559 và 0,8776, chênh 0,022, ngang với chênh lệch giữa hai cấu hình, nên tôi chỉ kết luận được xu hướng chứ không phân hạng chính xác. Hai cách làm recall giảm **không** làm catch giảm như nhau: ef_search nhỏ (m=16) vẫn giữ đúng những hàng xóm gần nhất, chỉ cắt bớt số lượng, nên điểm gian lận ít đổi; m=4 làm đồ thị thưa, việc duyệt bị kẹt ở vùng cục bộ và bỏ sót hàng xóm không đều giữa các vùng, nên catch giảm nhiều hơn và dao động theo lần build. Catch bền với recall vì gian lận PaySim tập trung thành cụm rõ trong không gian feature: theo `bank-prepare`, 97,55% giao dịch gian lận rút cạn số dư (so với 42,65% giao dịch hợp lệ), nên hàng xóm gần của một ca gian lận gần như đều là gian lận, kể cả khi không phải đúng 10 hàng xóm chính xác. Recall đo "khớp danh sách exact", còn catch đo "nhãn của hàng xóm có đủ để quyết định", hai thứ khác nhau.
  - Kết luận cho hội đồng: đặt SLO trên **cả hai**. Recall@10 (và fill) là SLO kỹ thuật: rẻ, đo liên tục được, phát hiện index xuống cấp ngay. catch@1% FPR là SLO nghiệp vụ: đo định kỳ trên dữ liệu đã gán nhãn, là thứ hội đồng thật sự quan tâm. Chỉ dùng recall thì có thể tối ưu nhầm; chỉ dùng catch thì phát hiện lỗi chậm vì cần nhãn.
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: ở 70 119 dòng exact có p99 10,775 ms, đã nằm trong ngân sách; ANN cho p99 0,4–0,8 ms (nhanh hơn 13–25 lần) với catch gần như bằng exact. ANN mua được biên độ trễ (còn ~24 ms cho đuôi dưới tải), ít replica hơn và chỗ cho tải ghi. Ở 100 triệu giao dịch, ngoại suy tuyến tính exact cho 10,775 × 100 000 000 / 70 119 ≈ 15 000 ms ≈ 15 giây mỗi truy vấn, không thể đứng trong luồng phê duyệt; HNSW tăng chi phí chậm hơn nhiều theo số dòng (xấp xỉ logarit) nên vẫn ở mức mili giây, đổi lại phải trả RAM cho đồ thị và vector (10 chiều × 4 byte × 10^8 ≈ 4 GB chỉ riêng vector float32, chưa tính đồ thị), nên ở quy mô đó cần thêm nén hoặc chia shard.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: bộ nhớ chỉ chứa giao dịch tới bước giờ 327 (phân vị 70), còn truy vấn là các giao dịch sau đó. Nếu thủ đoạn gian lận đổi theo thời gian và tỉ lệ gian lận tăng ở các tuần sau, hồ sơ gian lận trong bộ nhớ "già" đi: các ca mới không có hàng xóm gian lận giống mình nên catch giảm. Tôi không đo catch theo từng tuần, nên đây là lập luận, không phải số đo. Cách chống là đưa ca gian lận vừa xác nhận vào bộ nhớ thật nhanh, đúng luật độ tươi `insert_lag_p99_s` ≤ 2 s của Phần D (cấu hình chọn đạt 0,166 s), đồng thời theo dõi catch theo cửa sổ thời gian để phát hiện trôi.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`; 180 000 giao dịch, 300 truy vấn, k = 10, ef_search = 40):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 9,78% (17 605 dòng) | post-filter | 0,390 | 0,3843 | 1,468 | 0 | HNSW index scan |
| 9,78% | rls | 0,390 | 0,3843 | 1,787 | 0 | HNSW index scan |
| 9,78% | iterative-strict | 1,000 | 0,9573 | 1,258 | 0 | HNSW index scan |
| 9,78% | iterative-relaxed | 1,000 | 0,9593 | 1,386 | 0 | HNSW index scan |
| 9,78% | rls-iterative | 1,000 | 0,9573 | 2,373 | 0 | HNSW index scan |
| 9,78% | exact-btree | 1,000 | 1,0000 | 9,422 | 0 | btree bitmap + sort |
| 9,78% | qdrant | 1,000 | 0,9967 | 1,459 | 0 | filtered HNSW (17 605 điểm) |
| 1,04% (1 864 dòng) | post-filter | 0,047 | 0,0460 | 0,531 | 0 | HNSW index scan |
| 1,04% | rls | 0,047 | 0,0460 | 1,487 | 0 | HNSW index scan |
| 1,04% | iterative-strict | 1,000 | 0,9493 | 7,657 | 0 | HNSW index scan |
| 1,04% | iterative-relaxed | 1,000 | 0,9723 | 7,820 | 0 | HNSW index scan |
| 1,04% | rls-iterative | 1,000 | 0,9493 | 8,660 | 0 | HNSW index scan |
| 1,04% | exact-btree | 1,000 | 1,0000 | 1,631 | 0 | btree bitmap + sort |
| 1,04% | qdrant | 1,000 | 1,0000 | 1,067 | 0 | payload-index scan, exact (1 864 điểm) |
| 0,20% (358 dòng) | mọi chế độ pg | 1,000 | 1,0000 | 0,54–1,82 | 0 | btree bitmap + sort |
| 0,20% | qdrant | 1,000 | 1,0000 | 0,854 | 0 | payload-index scan, exact (358 điểm) |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: HNSW trả khoảng `ef_search` = 40 ứng viên của cả ngân hàng rồi mới lọc chi nhánh, nên số dòng còn lại ≈ 40 × tỉ lệ. Chi nhánh 9,78%: 40 × 0,0978 ≈ 3,9 dòng → fill kỳ vọng ≈ 0,39, đo được 0,390. Chi nhánh 1,04%: 40 × 0,0104 ≈ 0,42 dòng → fill ≈ 0,04, đo được 0,047. Chi nhánh 0,20%: kỳ vọng ≈ 0,008 nhưng đo được 1,000 vì planner bỏ HNSW, chuyển sang btree (xem C2). Giao dịch viên ở chi nhánh 1% trung bình chỉ thấy chưa tới 1 giao dịch tương tự thay vì 10, đa số truy vấn trả về màn hình trống, và điểm gian lận tính trên gần như không có hàng xóm. Kiểm thử chỉ đếm "không có dòng của chi nhánh khác" vẫn báo đạt (`foreign_rows` = 0 ở mọi dòng) vì không có dòng nào thì cũng không có dòng lạ; nó chứng minh **cô lập** nhưng không chứng minh **đầy đủ**. Kiểm thử đúng phải kiểm cả fill = 1 (đủ k dòng) và recall so với exact trong phạm vi chi nhánh.
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: ở chi nhánh 0,20% (358 dòng) planner tự chọn `btree bitmap + sort`: lấy mọi dòng của chi nhánh qua index `branch_id` rồi tính khoảng cách chính xác. Vì đó là exact trên đúng tập của chi nhánh nên fill = 1 và recall = 1 ở mọi chế độ. Ở chi nhánh 10% (17 605 dòng), exact-btree có p99 9,42 ms, chậm hơn iterative-strict (1,26 ms) khoảng 7,5 lần vì phải tính khoảng cách cho mọi dòng; ở chi nhánh 1% thì ngược lại, exact-btree 1,63 ms nhanh hơn iterative (7,66 ms) vì HNSW phải quét rất xa mới gom đủ 10 dòng thuộc chi nhánh. Luật đề xuất: chi nhánh có **dưới khoảng vài nghìn dòng** (cỡ 2 000–3 000, ở đây gồm nhóm 1% và 0,2%) → exact-btree; chi nhánh lớn hơn → HNSW + iterative scan; không bao giờ dùng post-filter/RLS thuần với HNSW. Ngưỡng chính xác phải đo lại trên dữ liệu thật và theo số chiều vector.
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: strict giữ đúng thứ tự khoảng cách khi quét tiếp; relaxed cho phép thứ tự lệch nhẹ để quét linh hoạt hơn. Trên số đo, relaxed cho recall cao hơn ở chi nhánh 1% (0,9723 so với 0,9493) và gần như bằng ở chi nhánh 10% (0,9593 so với 0,9573), với p99 chỉ cao hơn chút (7,82 so với 7,66 ms; 1,39 so với 1,26 ms). Đổi lại, kết quả của relaxed không còn đúng thứ tự gần → xa, nên bắt buộc phải sắp xếp lại bằng khoảng cách ở ngoài một CTE `MATERIALIZED` (CTE này ngăn planner gộp `ORDER BY` ngược vào lần quét index). Nếu quên, `LIMIT k` có thể cắt mất hàng xóm gần thật và trả về thứ tự sai, nên điểm gian lận tính trên tập hàng xóm sai mà không có lỗi nào báo ra.
- **C4.** Kết quả `leak` (`results/leak-20261207-173613.json`), chi nhánh được phép là chi nhánh 1% (1 864 dòng):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1 864 | 0 | Đường an toàn: biến chi nhánh chỉ sống trong giao dịch |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không có ngữ cảnh thì thấy 0 dòng, không phải cả bảng |
| pool: request trước SET (session), request sau quên | 17 605 | 17 605 | Rò: biến chi nhánh của request trước còn bám trên connection mượn lại |
| view của superuser (security_invoker=false) | 180 000 | 178 136 | Rò: view chạy bằng quyền owner nên bỏ qua RLS |
| view security_invoker=true | 1 864 | 0 | Cách sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | Rò: hàm chạy bằng quyền owner, trả top-k của toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | Cách sửa, nhưng chỉ trả 2/10 dòng: lại là vấn đề fill của C1 |
| role BYPASSRLS (etl_job) | 180 000 | 178 136 | Đúng thiết kế cho ETL, phải nằm trong danh sách audit |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4:
  1. **Connection pool.** Sửa: chỉ dùng `set_config('app.branch_id', b, true)` / `SET LOCAL` bên trong giao dịch; cấu hình pool chạy `DISCARD ALL` khi trả connection. Kiểm thử CI: mượn connection, đặt chi nhánh B ở mức session, trả về pool, mượn lại, truy vấn không đặt chi nhánh → khẳng định 0 dòng.
  2. **View thường.** Sửa: mọi view trên `tx_branch` tạo với `WITH (security_invoker = true)`, owner không phải superuser và không có BYPASSRLS. Kiểm thử CI: `SELECT relname FROM pg_class WHERE relkind = 'v' AND NOT coalesce(reloptions::text LIKE '%security_invoker=true%', false)` trên các view đọc `tx_branch` phải rỗng; chạy lại phép thử view với role analyst → `foreign_rows` = 0.
  3. **Hàm SECURITY DEFINER.** Sửa: dùng `SECURITY INVOKER` (mặc định) cho mọi hàm truy vấn bảng có RLS. Kiểm thử CI: `SELECT proname FROM pg_proc WHERE prosecdef AND prosrc ILIKE '%tx_branch%'` phải rỗng (hoặc chỉ gồm danh sách được duyệt); gọi hàm top-k với role analyst → `foreign_rows` = 0 và đủ k dòng.
  4. **Role BYPASSRLS.** Sửa: chỉ `etl_job` có BYPASSRLS, không đăng nhập được từ ứng dụng, có người chịu trách nhiệm và được audit; bảng bật `FORCE ROW LEVEL SECURITY`; ứng dụng chạy bằng role thường, không phải owner bảng. Kiểm thử CI: `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` phải trùng danh sách cho phép; `SELECT relforcerowsecurity FROM pg_class WHERE relname = 'tx_branch'` phải là true.
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: theo cột `plan`, Qdrant tính exact ở chi nhánh 1% (1 864 điểm) và 0,2% (358 điểm) vì số điểm khớp filter nằm dưới `full_scan_threshold` (~2 560 vector, `QD_FULL_SCAN_KB` = 100 KB trong `vlab/txstore.py`): quét payload index rồi tính khoảng cách chính xác; ở chi nhánh 10% (17 605 điểm) nó duyệt HNSW có lọc nên chỉ xấp xỉ (recall 0,9967). Đây chính là luật tôi đề xuất ở C2 (nhỏ thì exact, lớn thì ANN có lọc), chỉ khác là Qdrant tự áp ngưỡng theo dung lượng. Qdrant không có RLS nên phải đặt cơ chế ở tầng ứng dụng: một **API gateway/dịch vụ tra cứu** duy nhất được nói chuyện với Qdrant, lấy `branch_id` từ claim của JWT đã xác thực (không nhận filter từ client) và luôn chèn filter bắt buộc; Qdrant chỉ mở mạng nội bộ cho gateway. Cái giá: thêm một thành phần phải vận hành, phải audit, và một lỗi trong gateway là rò toàn bộ, nên cần kiểm thử CI gửi truy vấn thiếu/giả `branch_id` và khẳng định bị từ chối. Phương án mạnh hơn là mỗi chi nhánh một collection: cô lập vật lý, nhưng tốn bộ nhớ và vận hành hàng trăm collection, khó tra cứu liên chi nhánh khi cần.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: `hv2A202603780`, engine `qd-int8`, build mặc định (`opt` = `""`), `ef=48`, QPS 2 486,0, p99 17,46 ms, recall 0,9344, ghosts 0, `slo_met` = True, `failed` rỗng, score 2 486,0 (lượt race lúc 2026-12-07 20:41:18, `results/race-hv2A202603780-qd-int8-*.json`). Đã dùng 1/3 lượt race.

`insert_lag_p99_s`: 0,166 · `erasure_lag_p99_s`: 0,185 · `write_ratio`: 0,996

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Ở Phần A3, máy tôi đạt đầu gối ở 8 client (pg-hnsw 3 199,5 QPS) và 16 client đã nằm sau đầu gối (p99 15,28 ms dù chưa có tải ghi), nên lượt đua 16 client cộng ghi/xoá đồng thời cần một cấu hình có chi phí mỗi truy vấn thấp để giữ p99 ≤ 25 ms.
2. Trên đường Pareto (B1, `pareto.png`), ở recall 0,90–0,95 qd-int8 cho QPS cao nhất (4 607,6 ở ef=32, 4 190,8 ở ef=64) với RAM thấp nhất (282,6 MB) và build nhanh nhất (9,1 s), nên tôi chọn họ engine này.
3. Khi dượt bằng `churn` (16 client, ghi 50/s, xoá 4 khách/s), các engine Postgres không đạt: pg-hnsw ef_search=40 có p99 23,26 ms nhưng insert lag p99 28,97 s và write_ratio 0,929 (chèn vào đồ thị HNSW quá tốn nên ghi không kịp), còn pg-vchordrq probes=20 có p99 53,39 ms (`results/churn-*.json`).
4. qd-int8 ef=32 đạt cả 6 điều kiện ở 2/2 lần dượt (p99 22,7 và 16,88 ms) nhưng recall chỉ 0,9074 và 0,9062, cao hơn ngưỡng 0,006; B2 và B3b cho thấy số đo dao động giữa các lần chạy và giữa các lần build HNSW (catch m=4 chênh 0,022 giữa hai lần build), và giảng viên sẽ build lại, nên biên recall đó quá mỏng.
5. qd-int8 ef=64 có recall dư (0,9499 / 0,9458) nhưng trượt p99 ở cả 2 lần dượt (53,73 và 31,38 ms) do các cửa sổ 5 giây vọt lên 136–288 ms lúc Qdrant gộp segment (một lần còn trượt độ tươi, lag 2,093 s); ef=48 nằm giữa: dượt cho recall 0,9313, lượt race cho recall 0,9344 (dư 0,034) và p99 17,46 ms (dư 7,5 ms) nên tôi chọn ef=48 để có biên an toàn ở cả hai điều kiện.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **kết hợp**. Qdrant (qd-int8, ef=48) phục vụ bước tra cứu trong luồng phê duyệt; Postgres sẵn có giữ bản gốc giao dịch, bảng lineage `customer_id` → id vector, RLS cho các truy vấn phân tích, backup và audit.

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): lượt race (16 client, ghi + xoá đồng thời) đạt p99 17,46 ms, 2 486 QPS ở recall 0,9344; không tải ghi, qd-int8 đạt 4 607,6 QPS ở recall 0,9015 (`sweep.csv`). catch@1% chỉ đo trên Postgres (`fraud.csv`): HNSW m=16 ef_search=40 cho 0,8867–0,8909 so với exact 0,8915; **chưa đo catch trên Qdrant**, phải đo trước khi lên production. Fill ở chi nhánh 1%: post-filter/RLS chỉ 0,047; iterative scan và Qdrant (payload index, exact) đạt 1,000.
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): Qdrant chỉ truy cập qua gateway chèn filter `branch_id` lấy từ JWT; Postgres dùng RLS + `FORCE` + role `analyst` không BYPASSRLS. Đã kiểm 8 phép thử (C4), gồm 4 đường lách pool, view, SECURITY DEFINER, BYPASSRLS, kèm 4 kiểm thử CI. Rủi ro còn lại: Qdrant không có RLS nên một lỗi ở gateway là rò toàn bộ; tài khoản `etl_job` BYPASSRLS; và fill thiếu không báo lỗi, nên SLO phải có fill.
3. **Dữ liệu nhạy cảm và quyền xoá**: lịch sử giao dịch của khách tại tổ chức tín dụng là dữ liệu nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k), phải phân quyền hạn chế và có biện pháp bảo mật (Điều 4 khoản 2). Khách có quyền yêu cầu xoá (Luật 91/2025, Điều 4 khoản 1 điểm d; Điều 14 khoản 1); phải phản hồi trong 02 ngày làm việc và thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4). Xoá theo `customer_id` qua bảng lineage: xoá mọi vector của khách trong Qdrant và các dòng trong Postgres. Đo được `erasure_lag_p99_s` = 0,185 s, so với 20 ngày thì nút thắt nằm ở **quy trình** (xác minh yêu cầu, xét ngoại lệ lưu giữ, lan tới bản sao lưu), không ở kỹ thuật. Lệnh DELETE chỉ đánh dấu: Postgres giữ dòng chết trên đĩa tới khi VACUUM, Qdrant giữ điểm đã xoá tới khi optimizer gộp segment, bản sao lưu vẫn còn bản cũ; để đạt yêu cầu xoá "bằng biện pháp an toàn, chặn khôi phục trái phép" (Luật 91, Điều 14 khoản 3) cần VACUUM/gộp segment định kỳ, mã hoá bản sao lưu và hết hạn bản sao lưu theo lịch. Ngân hàng được giữ lại khi thuộc trường hợp Điều 14 khoản 2 dẫn tới Điều 19 (ví dụ phòng, chống tội phạm, Điều 19 khoản 1 điểm b, như hồ sơ gian lận đã xác nhận) hoặc luật khác yêu cầu lưu trữ; khi đó vector được chuyển sang kho lưu giữ pháp lý tách riêng, không nằm trong bộ nhớ tra cứu, và phải thông báo cho khách (Điều 14 khoản 5). Thời hạn lưu cụ thể do luật chuyên ngành quy định, lab không xác định.
4. **Vận hành theo TT 09/2020**: bước tra cứu nằm trong luồng phê duyệt thẻ chạy 24/7, không chấp nhận ngừng ngoài kế hoạch → tôi xếp **cấp độ 3** (Điều 5 khoản 4 điểm c); nếu ngân hàng có từ 10 triệu khách thì lên cấp độ 4 (khoản 5 điểm b), và cả hệ thống lấy cấp cao nhất (khoản 7). Vector tính từ giao dịch là "thông tin cá nhân" (Điều 4 khoản 3); tôi đề xuất xếp thêm vào "thông tin bí mật" theo quy định nội bộ (khoản 4), do đó **mã hoá khi lưu** (Điều 8 khoản 3) cho volume Qdrant, Postgres và bản sao lưu. Sao lưu tự động trong 24 giờ, đưa bản sao ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục mỗi năm (Điều 22). Log 3 tháng trực tuyến tập trung và 1 năm sao lưu, quản trị viên không xoá được log của chính mình (Điều 26). Mỗi tài khoản dịch vụ (gateway, `etl_job`) gán một người chịu trách nhiệm; tài khoản quản trị truy cập qua máy trung gian (Điều 28). Thêm Qdrant là thêm một hệ thống: phải có tài liệu thiết kế an toàn và báo cáo kiểm thử được duyệt (Điều 37), quy trình thay đổi có phương án khôi phục (Điều 41), kiểm tra an toàn trước khi lên production (Điều 42) và hệ thống dự phòng thay được trong 4 giờ (Điều 49–52). Tôi chưa kiểm tra các thông tư sửa đổi TT 09/2020 sau năm 2020.
5. **Rollback** (cách quay lại và thời gian): build index mới vào collection mới, chạy song song (shadow) và đo catch@1% trên dữ liệu có nhãn; ứng dụng gọi qua alias collection. Nếu catch giảm sau triển khai, chuyển alias về collection cũ, mất vài giây và không phải build lại, vì collection cũ được giữ nóng cho tới khi bản mới được xác nhận. Không giữ bản cũ thì phải build lại: 9,1 s cho 95 000 vector qd-int8 (98,0 s với pg-hnsw), ở quy mô thật có thể mất hàng giờ.
6. **Giới hạn của bằng chứng**: PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy độ khó (768 chiều, không phải giao dịch); closed loop đánh giá thấp đuôi độ trễ (khi server chậm thì client tự gửi chậm lại), còn luồng thẻ thật là open loop; 100K vector nằm gọn trong RAM, khác quy mô thật. Thêm: đo trên MacBook Air M2 8 GB với máy phát tải chạy chung máy, dao động giữa các lần chạy tới ~30% (B2), lượt đầu sau khởi động có cache lạnh (p99 55 ms ở 1 client); catch chưa đo trên Qdrant.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Tôi dùng Claude (Anthropic) để giải thích đề và khái niệm (HNSW, IVF, RLS, định luật Little), hướng dẫn từng lệnh chạy và đọc lỗi (ví dụ phát hiện Docker đang chạy `compose.small.yaml` qua cột `srvCPU`), gợi ý cấu hình dượt bằng `churn`, và soạn văn bản báo cáo này từ các số đo do tôi tự chạy (tôi bị đau tay nên nhờ soạn câu chữ). Việc chọn cấu hình đua ef=48 là của tôi sau khi so các lần dượt. Tôi đã tự đối chiếu từng con số trong báo cáo với các tệp `results/fraud.csv`, `ramp.csv`, `sweep.csv`, `branch.csv`, `leak-*.json`, `churn-*.json`, `leaderboard.csv` bằng lệnh pandas trong Terminal, và đọc lại các điều khoản pháp lý trong `docs/LEGAL_NOTES.md`.
