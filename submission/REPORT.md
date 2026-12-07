# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Lê Xuân Phúc · MSSV: 2A202603655 · Mã học viên (`--team`): 2A202603655

Máy đo: CPU Apple M4 Pro, số lõi 14, RAM 24 GB (Docker Desktop: 14 CPU, 7,75 GiB RAM; mỗi container trong `compose.yaml` ghim 4 lõi và 3 GB RAM), hệ điều hành macOS 15.7.8, compose dùng: `compose.yaml`.

Kiểm tra chuẩn bị dữ liệu (CP0): `lab.py prepare` đạt `published_gt_agreement@10 = 1.0` trên 100.000 vector Cohere 768 chiều; `lab.py bank-prepare` sinh 200.000 giao dịch chi nhánh (`data/bank/tx-branch.parquet`, 70.021 khách hàng, trung bình 2,86 dòng/khách, tỉ lệ chi nhánh từ 0,175% đến 19,06%) với độ trung thực so với PaySim: `fraud_rate` 0,00297 vs 0,00296, `transfer_share` 0,19 vs 0,1924, `ks_log_amount_legit = 0,0053`, `ks_log_amount_fraud = 0,0324`, `drained_share_fraud` 0,9798 vs 0,9755.

Quy ước: mọi số đo đều lấy trực tiếp từ `results/` và `data/paysim/paysim-stats.json`, kèm đường dẫn và tham số.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms cho một yêu cầu phê duyệt thẻ đầu-cuối:

| Bước trong luồng phê duyệt | Ước lượng p99 (ms) | Lý do |
|---|---:|---|
| Mạng, TLS và API Gateway | 10 | Định tuyến nội bộ/WAF, xác thực JWT và kiểm tra hạn mức kết nối |
| Lấy & biến đổi feature (Online Feature Store) | 15 | Truy xuất velocity 24h, số dư trước giao dịch, chuẩn hoá z-score (10 chiều) |
| Rule engine (chặn danh sách đen, hạn mức thẻ) | 10 | Đánh giá luật cứng trong bộ nhớ trước khi gọi mô hình phức tạp |
| Tra vector tương tự (Vector Memory) | ≤ 25 | Tìm top-k hàng xóm gần nhất có lọc chi nhánh để tính điểm lân cận |
| Chấm điểm mô hình ML chính | 20 | Suy luận mô hình rủi ro kết hợp feature giao dịch và điểm hàng xóm |
| Quyết định, ghi audit log và phản hồi | 15 | Ghi nhận quyết định phê duyệt/từ chối và log phục vụ truy vết |
| Dự phòng jitter / hàng đợi (slack) | 5 | Hấp thụ dao động nhỏ để tổng đầu-cuối không vượt 100 ms |
| **Tổng ngân sách** | **≤ 100** | Đáp ứng luồng phê duyệt thẻ thời gian thực |

Vì tổng các bước bắt buộc xung quanh (mạng, feature, rule, ML, audit, slack) đã chiếm khoảng 75 ms, bước tra vector chỉ được nhận phần còn lại là **p99 ≤ 25 ms**; nếu chậm hơn sẽ đẩy toàn luồng vượt 100 ms, buộc hệ thống rơi về giám sát bất đồng bộ và để lọt giao dịch gian lận trước khi kịp chặn. SLO phải đặt trên **p99** thay vì trung bình vì ở lưu lượng 2.000 TPS, trung bình đẹp (ví dụ 2–4 ms) vẫn có thể che giấu 1% đuôi bị nghẽn hàng đợi, GC hoặc checkpoint Postgres — tương đương 20 giao dịch/giây bị timeout hoặc bỏ qua kiểm tra gian lận.

**A2.** Trên PaySim (`results/fraud.csv`, dòng `index=none, setting=exact`, 70.119 dòng × 10 chiều, 1 client): **`p50 = 4,62 ms`**, **`p99 = 8,882 ms`** (`catch@1% = 0,8915`, `AUC = 0,9796`). Ở quy mô ~70 nghìn dòng × 10 chiều với 1 client, exact search đã nằm trong ngân sách ≤ 25 ms nên chưa bắt buộc phải có ANN để kịp độ trễ đơn lẻ (dù exact chỉ xử lý được ~110–215 QPS/luồng). Do quét tuần tự có độ phức tạp tuyến tính $O(N \cdot d)$, nhân tỉ lệ trực tiếp từ `8,882 ms` ở 70.119 dòng: khi dữ liệu 10 chiều vượt khoảng **~200 nghìn dòng** ($70.119 \times 25 / 8,882 \approx 197.365$ dòng), ngay cả 1 client không tải nền cũng chạm ngưỡng p99 = 25 ms; thực tế khi tính thêm tải đồng thời và số chiều lớn hơn (như 768 chiều), ANN bắt buộc phải dùng từ quy mô **vài chục nghìn đến ~150 nghìn vector** trở lên.

**A3.** Kết quả tăng tải trên `pg-hnsw` (`ef_search=40`, `results/ramp.csv` và `results/ramp.png`):

| `conc` | `qps` | `mean_ms` | `p50_ms` | `p99_ms` | `L=X*R` | `server_cores` | `throttled_pct` |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 774,7 | 1,29 | 1,26 | 2,03 | 1,00 | 0,65 | 0,0 |
| 2 | 1502,4 | 1,33 | 1,30 | 2,31 | 2,00 | 1,44 | 0,0 |
| 4 | 2586,2 | 1,55 | 1,46 | 2,78 | 4,01 | 2,57 | 0,0 |
| 8 | 3550,5 | 2,25 | 2,14 | 4,58 | 7,99 | 3,75 | 0,0 |
| 16 | 3645,1 | 4,39 | 4,01 | 10,79 | 16,00 | 3,90 | 0,0 |
| 32 | 3526,7 | 9,08 | 7,44 | 27,63 | 32,02 | 3,91 | 0,0 |
| 64 | 3467,6 | 18,46 | 11,65 | 158,23 | 64,01 | 3,91 | 0,0 |

Đầu gối nằm tại **`conc = 8–16`** (`results/ramp.csv`, dòng 5–6): từ `conc = 1` đến `8`, QPS tăng gần tuyến tính theo số client và p99 giữ ở 2,03–4,58 ms; đến `conc = 16`, 4 lõi CPU được ghim của Postgres đã bão hoà (`server_cores = 3,90/4,0`), QPS đạt đỉnh `3.645,1` rồi đi ngang/giảm nhẹ ở `conc = 32` (`3.526,7` QPS) và `64` (`3.467,6` QPS) trong khi p99 tăng vọt lên **`27,63 ms`** (vượt SLO 25 ms ở `conc = 32`) và `158,23 ms` (`conc = 64`). Cột `L = X * R` (`littles_L`) khớp gần tuyệt đối với `conc` ở mọi mức (1,00 vs 1; 2,00 vs 2; 4,01 vs 4; 7,99 vs 8; 16,00 vs 16; 32,02 vs 32; 64,01 vs 64 — sai lệch < 0,3%), xác nhận đúng mô hình closed loop theo định luật Little. Với đỉnh **2.000 TPS** ở giờ cao điểm, một replica `pg-hnsw` (`ef_search=40`) đạt tối đa `3.645,1` QPS tại `p99 = 10,79 ms` (lý thuyết $\lceil 2000 / 3645,1 \rceil = 1$ replica), nhưng do lưu lượng thật là open loop có xung đột biến, có tải ghi/xoá đồng thời làm p99 tăng (ở `churn` trên `pg-halfvec`, `p99 = 13,98 ms` với gai 277,17 ms), và cần giữ mức tải CPU ≤ 65% cùng dự phòng N+1 khi 1 node sự cố, nên cần triển khai **tối thiểu 2 replica (active-active) hoặc 3 replica (N+1 chịu lỗi)** cho `pg-hnsw`.

## Phần B: index và đánh đổi

**B1.** So sánh 5 cấu hình trên Cohere 100K (`results/sweep.csv`, `c = 8` client và `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS (`c=8`) | p99 (`c=8`, ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | mặc định (`m=16,ef_construction=64`) | 43,3 | 371,1 | 881,3 | `ef_search=20` | 0,9010 | 5000,9 | 3,26 |
| `pg-halfvec` | mặc định (`m=16,ef_construction=64`) | 33,6 | 185,6 | 881,1 | `ef_search=20` | 0,9032 | 6130,4 | 2,70 |
| `pg-vchordrq` | mặc định (`lists=300,build_threads=4`) | 8,8 | 394,4 | 900,2 | `probes=10` | 0,9038 | 3265,5 | 5,71 |
| `qd-int8` | mặc định (`m=16,ef_construct=64`) | 4,0 | 1633,0 | 985,7 | `ef=32` | 0,9028 | 8826,4 | 1,60 |
| `qd-turbo` | mặc định (`m=16,ef_construct=64`) | 6,0 | 1452,0 | 601,2 | `ef=32` | 0,9078 | 8852,2 | 1,51 |

*(Ghi chú dung lượng Qdrant: cột `size_mb` trong `results/sweep.csv` đo `du -sm` thư mục collection tại thời điểm ngay sau `build` còn chứa segment/WAL cũ trước khi optimizer dọn; khi build sạch trên `qd-int8` và `qd-turbo` lúc sau trong `results/state.json` và `results/churn-*.json`, `disk_mb` lần lượt là 755,0 MB và 367,0 MB).*

- **VectorChord (`pg-vchordrq`) so với `pg-hnsw`:** Build nhanh hơn **4,92 lần** (`8,8 s` so với `43,3 s`) do chia cụm IVF song song (4 luồng) và lượng tử hoá RaBitQ thay vì chèn tuần tự từng điểm vào đồ thị đa tầng. Đổi lại, ở ngưỡng `recall ≥ 0,90`, QPS của `pg-vchordrq` thấp hơn **34,7%** (`3265,5` vs `5000,9` QPS) và `p99` cao hơn 75% (`5,71 ms` vs `3,26 ms`) vì truy vấn phải quét qua `probes=10` danh sách nghịch đảo và tính ước lượng + chấm lại trên nhiều ứng viên nằm trong buffer Postgres.
- **`pg-halfvec`:** Giảm dung lượng index đúng **50,0%** (`185,6 MB` so với `371,1 MB` của `pg-hnsw`) nhờ lưu vector trong đồ thị bằng `float16` (2 byte/chiều thay vì 4 byte). QPS ở điểm `ef_search=20` tăng **+22,6%** (`6130,4` vs `5000,9`) và thời gian build giảm 22,4% (`33,6 s` vs `43,3 s`) vì kích thước đồ thị giảm một nửa giúp vừa khít `shared_buffers`/cache CPU hơn và giảm băng thông đọc page mỗi bước duyệt đồ thị, bù đắp vượt trội chi phí chuyển đổi float16.

**B2.** Chạy lặp lại 3 lần điểm `qd-int8`, `ef=64` (`results/sweep.csv`, dòng 23, 26, 27):
- `recall`: `0,9501`, `0,9501`, `0,9501` (dao động **0,0000** vì đồ thị HNSW và mã lượng tử hoá cố định).
- `qps`: `8458,9`, `8472,2`, `8316,1` (trung bình `8415,7`, biên độ `156,1 QPS` ≈ **1,86%**; `p99` từ `1,49 ms` đến `1,61 ms`, chênh 7,7%).
- **Ngưỡng khác biệt đáng tin:** Khi giữ nguyên index đã build, chênh lệch QPS giữa hai cấu hình chỉ đáng tin khi vượt **≥ 5–10%** (gấp ~3–5 lần mức dao động ~1,9%) và chênh lệch p99 vượt **≥ 15–20%**. Nếu so sánh giữa hai lần **build lại** HNSW mới, phải cộng thêm phương sai ngẫu nhiên cấu trúc đồ thị (đo được ở B3b).

**B3.** Kết quả trên PaySim (`results/fraud.csv`, 70.119 dòng bộ nhớ, 9.526 truy vấn gồm 4.526 ca gian lận, `k=10`):

| index | tham số (`build` / `setting`) | recall@10 | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 8,882 |
| `hnsw` (lần 1) | `m=16,ef_construction=64` / `ef_search=5` | 0,4903 | 0,5006 | 0,8871 | 0,9688 | 0,471 |
| `hnsw` (lần 1) | `m=16,ef_construction=64` / `ef_search=10` | 0,9759 | 1,0000 | 0,8900 | 0,9792 | 0,556 |
| `hnsw` (lần 1) | `m=16,ef_construction=64` / `ef_search=40` | 0,9818 | 1,0000 | 0,8915 | 0,9794 | 0,549 |
| `hnsw` (lần 1) | `m=16,ef_construction=64` / `ef_search=100` | 0,9848 | 1,0000 | 0,8915 | 0,9796 | 0,740 |
| `hnsw` (lần 2) | `m=16,ef_construction=64` / `ef_search=5` | 0,4943 | 0,5005 | 0,8973 | 0,9690 | 0,510 |
| `hnsw` (lần 2) | `m=16,ef_construction=64` / `ef_search=40` | 0,9810 | 1,0000 | 0,8902 | 0,9798 | 0,573 |
| `hnsw` (lần 1) | `m=4,ef_construction=16` / `ef_search=5` | 0,4499 | 0,5005 | 0,8473 | 0,9600 | 0,504 |
| `hnsw` (lần 1) | `m=4,ef_construction=16` / `ef_search=10` | 0,8627 | 1,0000 | 0,8628 | 0,9750 | 0,486 |
| `hnsw` (lần 1) | `m=4,ef_construction=16` / `ef_search=40` | 0,8946 | 1,0000 | 0,8820 | 0,9786 | 0,552 |
| `hnsw` (lần 2) | `m=4,ef_construction=16` / `ef_search=5` | 0,4101 | 0,5002 | 0,8575 | 0,9577 | 0,520 |
| `hnsw` (lần 2) | `m=4,ef_construction=16` / `ef_search=10` | 0,7281 | 1,0000 | 0,8723 | 0,9748 | 0,475 |
| `hnsw` (lần 2) | `m=4,ef_construction=16` / `ef_search=40` | 0,7521 | 1,0000 | 0,8880 | 0,9774 | 0,507 |
| `ivfflat` | `lists=265` / `probes=1` | 0,8827 | 1,0000 | 0,8862 | 0,9776 | 0,499 |
| `ivfflat` | `lists=265` / `probes=4` | 0,9985 | 1,0000 | 0,8913 | 0,9795 | 0,844 |
| `ivfflat` | `lists=265` / `probes=32` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 3,126 |

- **B3a.** Cấu hình có `fill < 1` là tất cả các dòng **`hnsw.ef_search=5`** (`fill = 0,5002–0,5006`, trung bình chỉ 5/10 hàng xóm). Nguyên nhân: `hnsw.ef_search` giới hạn kích thước danh sách ứng viên động của HNSW ở đúng 5, nên khi `k = 10` đồ thị chỉ thu thập được tối đa 5 nút. Truy vấn **không phát sinh exception** mà trả về thiếu dòng một cách im lặng. Trong production, phải giám sát metric `fill_ratio = avg(returned_rows / k)`, `p01(returned_rows)` và tỉ lệ truy vấn trả thiếu dòng (`short_result_rate`).
- **B3b.** Ở (i) `m=16, ef_search=5`, `recall` tụt một nửa (`0,9818 → 0,4903` ở lần 1; `0,9810 → 0,4943` ở lần 2), nhưng `catch@1%` gần như không đổi (`0,8871` và `0,8973` so với exact `0,8915`), vì 5 hàng xóm trả về vẫn chính là 5 hàng xóm sát nhất, mà hàm điểm dùng trọng số nghịch đảo khoảng cách `1/(d + 0,001)` nên 5 nút gần nhất quyết định gần như toàn bộ điểm số trên các cụm gian lận dày đặc của PaySim. Ngược lại, ở (ii) `m=4, ef_construction=16`, dù `ef_search=10..40` có `fill = 1,0`, bậc đồ thị quá thưa làm suy giảm kết nối: recall giữa 2 lần build dao động tới **14,25 điểm %** (`0,8946` vs `0,7521` tại `ef_search=40`) chỉ do ngẫu nhiên chọn tầng HNSW — lớn hơn nhiều so với chênh lệch giữa các mức `ef_search` trong cùng một build (~3 điểm %) — và `catch@1%` tụt rõ rệt xuống `0,8473–0,8880` vì tìm nhầm cụm xa hơn. **Kết luận cho hội đồng:** đặt SLO trên **cả hai** — `recall@k` làm guardrail kỹ thuật nhanh/tuyến tính và `catch@1% FPR` theo dõi hằng ngày trên luồng shadow/nhãn hậu kiểm để đo tác động nghiệp vụ thật.
- **B3c.** Dù exact trên 70k×10d đã đạt `p99 = 8,882 ms < 25 ms`, ANN (`HNSW m=16, ef_search=40`, `p99 = 0,549–0,573 ms`) vẫn nhanh hơn **~16 lần**, giải phóng CPU cho tải đồng thời và ghi mới. Ở quy mô **100 triệu giao dịch** (lớn gấp 1.426×): ngay cả với 10 chiều float32 (~4 GB vector thô), quét tuần tự exact tăng tuyến tính lên ~**12,7 giây**/truy vấn (và hàng trăm giây nếu 768 chiều, ~307 GB dữ liệu), hoàn toàn phá vỡ ngân sách 25 ms; ANN trở thành bắt buộc.
- **B3d.** Trong `data/paysim/paysim-stats.json`, `fraud_rate_by_week` tăng **12,5 lần** từ tuần 0 (`0,00225`) sang tuần 3 (`0,01881`) và tuần 4 (`0,02815`). Nếu bộ nhớ vector không cập nhật kịp các ca gian lận mới ("già" đi), các giao dịch gian lận theo mẫu mới sẽ không tìm thấy hàng xóm gian lận gần, làm `catch@1%` suy giảm âm thầm dù `recall@k` trên tập tĩnh vẫn đạt chuẩn. Do đó Phần D ép luật độ tươi `insert_lag_p99_s ≤ 2 s` (và nếu dùng IVF như VectorChord/IVFFlat, khi phân phối dịch chuyển mạnh còn phải re-train tâm cụm định kỳ để tránh cụm bị lệch).

## Phần C: lọc theo chi nhánh và RLS

Bảng tổng hợp 3 chi nhánh × 7 chế độ (`results/branch.csv`, 180.000 dòng, 300 truy vấn, `k=10`, `ef=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | `post-filter` | 0,388 | 0,3757 | 0,781 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-strict` | 1,000 | 0,9410 | 1,014 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-relaxed` | 1,000 | 0,9500 | 0,750 | 0 | HNSW index scan |
| 1 (9,78%) | `exact-btree` | 1,000 | 1,0000 | 5,064 | 0 | btree bitmap + sort |
| 1 (9,78%) | `rls` | 0,388 | 0,3757 | 1,921 | 0 | HNSW index scan |
| 1 (9,78%) | `rls-iterative` | 1,000 | 0,9410 | 2,141 | 0 | HNSW index scan |
| 1 (9,78%) | `qdrant` | 1,000 | 1,0000 | 1,685 | 0 | qdrant filtered HNSW: 17605 pts (~2560 thr) |
| 18 (1,04%) | `post-filter` | 0,047 | 0,0463 | 1,196 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-strict` | 1,000 | 0,9307 | 4,086 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-relaxed` | 1,000 | 0,9567 | 3,569 | 0 | HNSW index scan |
| 18 (1,04%) | `exact-btree` | 1,000 | 1,0000 | 1,116 | 0 | btree bitmap + sort |
| 18 (1,04%) | `rls` | 0,047 | 0,0463 | 2,229 | 0 | HNSW index scan |
| 18 (1,04%) | `rls-iterative` | 1,000 | 0,9307 | 5,674 | 0 | HNSW index scan |
| 18 (1,04%) | `qdrant` | 1,000 | 1,0000 | 1,609 | 0 | qdrant payload-index scan (exact): 1864 pts |
| 95 (0,20%) | `post-filter` / `rls` / `iterative-*` / `exact-btree` | 1,000 | 1,0000 | 0,521–2,328 | 0 | btree bitmap + sort |
| 95 (0,20%) | `qdrant` | 1,000 | 1,0000 | 1,523 | 0 | qdrant payload-index scan (exact): 358 pts |

- **C1.** Fill kỳ vọng khi lọc sau HNSW là $\min(k, \text{ef\_search} \times \text{share}) / k$ (`ef_search=40, k=10`): chi nhánh 1 (`9,78%`) kỳ vọng `0,391` vs số đo `0,388`; chi nhánh 18 (`1,04%`) kỳ vọng `0,0416` vs số đo `0,047` — khớp rất sát cho cả `post-filter` và `rls`. Riêng chi nhánh 95 (`0,20%`) nếu đi qua HNSW sẽ chỉ còn `0,008` nhưng đo được `1,000` vì planner Postgres tự bỏ HNSW chuyển sang `btree bitmap + sort`. Giao dịch viên ở chi nhánh 1% khi dùng `post-filter`/`rls` mặc định chỉ thấy trung bình **0,47 kết quả** mỗi truy vấn (đa số trả 0 dòng, mất ~95% hàng xóm). Kiểm thử chỉ kiểm tra `"foreign_rows == 0"` sẽ báo đạt cả cho `rls` ở chi nhánh 1% dù hệ thống đã hỏng hoàn toàn về chất lượng tra cứu (`fill = 0,047`, `recall = 0,0463`).
- **C2.** Ở chi nhánh nhỏ nhất (`95`, 358 dòng), planner chọn **`btree bitmap + sort`**: lấy toàn bộ 358 dòng của chi nhánh qua btree rồi tính khoảng cách chính xác nên `recall = 1,0000` và `p99 = 0,521 ms` (`post-filter`) / `2,328 ms` (`rls`). Ở chi nhánh 10% (`1`, 17.605 dòng), `exact-btree` tốn `p50 = 3,578 ms`, `p99 = 5,064 ms` (chậm gấp ~5× so với `iterative-strict` `1,014 ms`), còn ở chi nhánh 1% (`18`, 1.864 dòng), `exact-btree` (`p99 = 1,116 ms`, `recall = 1,0`) lại nhanh hơn hẳn `iterative-strict` (`4,086 ms`). **Luật chọn đường đề xuất:** số dòng chi nhánh `< ~2.500–3.000` dòng (tỉ lệ `< ~1,5%`) → chạy `exact-btree`; lớn hơn → chạy `HNSW + iterative_scan`.
- **C3.** So với `iterative-strict`, `iterative-relaxed` giảm `p99` khoảng **13–26%** (`0,750` vs `1,014 ms` ở chi nhánh 10%; `3,569` vs `4,086 ms` ở chi nhánh 1%) và đạt recall hơi cao hơn (`0,9500` vs `0,9410`; `0,9567` vs `0,9307`) nhờ nới lỏng thứ tự chính xác khi quét mở rộng trên đồ thị. Bù lại, tập kết quả bên trong có thể lệch thứ tự khoảng cách L2, nên bắt buộc phải bọc `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0` (cộng `+ 0` ngăn planner Postgres 17/18 bỏ qua bước sort ngoài); nếu quên sắp xếp lại, thứ tự hàng xóm gần nhất bị đảo lộn hoặc cắt nhầm điểm gần khi có `LIMIT` ngoài.
- **C4.** Kết quả 8 phép thử rò rỉ (`results/leak-20261207-160359.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1.864 | 0 | Đường an toàn: chỉ thấy đúng chi nhánh 18 |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: không đặt ngữ cảnh → 0 dòng |
| `pool: request trước SET (session), request sau quên` | 17.605 | 17.605 | Rò chéo chi nhánh do biến session bám trên connection |
| `view của superuser (security_invoker=false)` | 180.000 | 178.136 | View chạy quyền owner/superuser nên bỏ qua RLS |
| `view security_invoker=true` | 1.864 | 0 | Sửa: view chạy quyền người gọi `analyst` |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy quyền owner → trả top-k toàn ngân hàng |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Sửa: hàm giữ `SECURITY INVOKER` mặc định |
| `role BYPASSRLS (etl_job)` | 180.000 | 178.136 | Đúng thiết kế cho ETL, bắt buộc audit chặt |

Cách sửa và kiểm thử CI tự động cho **4 đường lách RLS** (`docs/GUIDE.md` §2.4):
  1. *Connection pool bám session:* Chỉ dùng `SET LOCAL` / `set_config('app.branch_id', ..., true)` trong transaction và bật `DISCARD ALL` / `RESET ALL` ở pooler; **CI test:** mở 1 connection pool, transaction 1 `SET LOCAL` nhánh A, transaction 2 không đặt nhánh và assert `SELECT count(*) FROM tx_branch == 0`.
  2. *View thường (`security_invoker=false`):* Mọi view trên bảng RLS phải khai báo `WITH (security_invoker = true)`; **CI test:** kiểm `pg_class.reloptions` của mọi view liên quan `tx_branch` chứa `security_invoker=true` và chạy `SELECT` dưới `analyst` assert `foreign_rows == 0`.
  3. *Hàm `SECURITY DEFINER`:* Dùng `SECURITY INVOKER` mặc định (nếu bắt buộc `DEFINER` thì tự lọc `current_setting('app.branch_id')`); **CI test:** kiểm `pg_proc.prosecdef = false` trên các hàm tra cứu và gọi hàm dưới `analyst` assert `foreign_rows == 0`.
  4. *Role `BYPASSRLS`:* Role ứng dụng luôn `NOBYPASSRLS`, tách riêng `etl_job` để audit; **CI test:** truy vấn `pg_roles WHERE rolbypassrls OR rolsuper` và assert kết quả khớp danh sách allowlist đã duyệt.
- **C5.** Trong `results/branch.csv`, Qdrant dùng `filtered HNSW` ở chi nhánh 1 (`17.605 > ~2.560` điểm, `p99 = 1,685 ms`), còn chi nhánh 18 (`1.864 < 2.560`) và chi nhánh 95 (`358 < 2.560`) tự chuyển sang `payload-index scan (exact)` (`p99 = 1,609 ms` và `1,523 ms`, `recall = 1,0`). Ngưỡng `QD_FULL_SCAN_KB = 100` (~2.560 vector 10 chiều trong `vlab/txstore.py`) chính là bản tự động hoá trong Qdrant của luật chọn đường ở C2. Vì Qdrant không có RLS gốc ở tầng DB, cơ chế bắt buộc filter `branch_id` là chặn mọi truy cập trực tiếp vào Qdrant bằng firewall/mTLS, buộc mọi request đi qua **API Gateway / Vector Proxy** tự giải mã **JWT đã ký số** để lấy `branch_id` claim và tiêm bắt buộc `FieldCondition(key="branch_id", ...)` vào truy vấn. Cái giá: mất lớp phòng thủ chiều sâu (một lỗi ở gateway có thể làm lộ toàn bộ dữ liệu); nếu chọn tách mỗi chi nhánh một collection riêng sẽ tăng mạnh overhead RAM và độ phức tạp sao lưu/vận hành.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 2) và tệp `results/race-2A202603655-qd-turbo-20261207-161547.json` (dùng 1/3 lượt trong `results/race-attempts.csv`):
- `team=2A202603655`, `engine=qd-turbo`, `build=""` (`m=16, ef_construct=64, bits4`), `params="ef=48"`, `qps=11674,6`, `p99_ms=2,46`, `recall=0,9386`, `ghosts=0`, `errors=0`, `slo_met=True`, `score=11674,6`.
- `insert_lag_p99_s`: **`0,087 s`** (chính xác `0,0874 s`) · `erasure_lag_p99_s`: **`0,061 s`** (chính xác `0,0613 s`) · `write_ratio`: **`0,996`** (`2.995/3.000` inserts và `239/240` khách hàng bị xoá, gồm `656` dòng).

Năm câu giải thích dựa trên số đo Phần A–C:
1. Phần A3 chỉ ra `pg-hnsw` bão hoà 4 lõi ở `conc = 16` (`server_cores = 3,90`) với trần `3.645,1` QPS và `p99 = 10,79 ms`, nên để chạy ở đúng `conc = 16` của cuộc đua kèm ghi/xoá cần một engine có thông lượng cao hơn hẳn và biên độ trễ rộng dưới 25 ms.
2. Phần B1 chứng minh `qd-turbo` đạt QPS cao gấp ~2,4 lần `pg-hnsw` tại cùng mức recall ~0,95 ở `c = 8` (`8.504,5` vs `3.534,9` QPS) đồng thời tiêu thụ RAM thấp nhất (`601,2 MB` so với `985,7 MB` của `qd-int8` và `881,3 MB` của `pg-hnsw`) nhờ nén 4-bit ghim RAM và chấm lại bằng vector gốc.
3. Phần B2 đo được nhiễu QPS trên Qdrant là ~1,86% và recall ổn định `0,0000` trên cùng đồ thị, nhưng để tránh rủi ro tụt dưới 0,90 khi giảng viên build lại trên máy khác (như hiện tượng ngẫu nhiên build thấy ở B3b), chọn `ef = 48` (giữa `ef=32` recall `0,9078` và `ef=64` recall `0,9531`) giúp đạt `recall = 0,9386` với biên an toàn +0,0386 và vẫn đạt `11.674,6` QPS.
4. Liên hệ Phần B3d và các lượt tập dượt `churn`, `pg-halfvec` (`results/churn-pg-halfvec-20261207-161419.json`) chỉ đạt `3.800,9` QPS, `insert_lag_p99_s = 1,089 s` và xuất hiện gai `p99 = 277,17 ms` ở giây thứ 30; trong khi `qd-turbo` giữ `p99` ổn định `2,29–2,75 ms` suốt 60 giây (`p99` toàn lượt `2,46 ms`) và `insert_lag_p99_s = 0,087 s` (nhỏ hơn ngưỡng 2 s tới ~23 lần).
5. Phần C5 xác nhận Qdrant xử lý lọc chi nhánh chính xác và nhanh đồng đều (`fill = 1,0`, `recall = 1,0`, `p99 = 1,523–1,685 ms`, `0` rò rỉ) nhờ payload index kết hợp ngưỡng `full_scan_threshold`, củng cố tính khả thi khi tách Qdrant làm tầng tra cứu nóng.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất kiến trúc (Kết hợp — Hybrid):** Giữ **PostgreSQL** làm hệ thống dữ liệu gốc (System of Record, bảng lineage theo `customer_id`, lịch sử kiểm toán và RLS) và triển khai **Qdrant (`qd-turbo`, `ef=48`)** tách riêng làm tầng tra cứu vector nóng phục vụ luồng phê duyệt thẻ phía sau API Gateway bắt buộc lọc theo chi nhánh.

1. **Số đo kiểm chứng:** Dưới tải 16 client kèm 50 insert/s và 4 khách hàng xoá/s (`results/race-2A202603655-qd-turbo-20261207-161547.json`), `qd-turbo` đạt **`11.674,6 QPS`**, **`p99 = 2,46 ms`** (ngưỡng ≤ 25 ms), **`recall@10 = 0,9386`** (≥ 0,90), **`insert_lag_p99_s = 0,087 s`** (≤ 2 s) và **0 ghost**. Trên PaySim (`results/fraud.csv`), ANN đạt `catch@1% = 0,8902–0,8915` (tương đương exact `0,8915`). Khi lọc chi nhánh 1% (`results/branch.csv`), Qdrant đạt `fill = 1,00`, `recall = 1,00`, `p99 = 1,609 ms`, `0` dòng ngoại chi nhánh (vượt trội `pg-hnsw` RLS mặc định chỉ còn `fill = 0,047`).
2. **Cô lập chi nhánh và rủi ro còn lại:** Postgres bật `ENABLE` + `FORCE ROW LEVEL SECURITY` fail-closed và đã kiểm 8 phép thử (`results/leak-20261207-160359.json`) phủ 4 đường lách (pool session `SET`, view owner, hàm `SECURITY DEFINER`, role `BYPASSRLS`). Qdrant cô lập qua API Gateway giải mã JWT đã ký để ép filter `branch_id` và chặn truy cập trực tiếp bằng mTLS/firewall. **Rủi ro còn lại:** Qdrant không có RLS gốc nên lỗi ở gateway/proxy có thể gây rò chéo; ngoài ra tài khoản `BYPASSRLS` (ETL) hoặc admin vẫn tiềm ẩn nguy cơ nếu không kiểm soát chặt.
3. **Dữ liệu nhạy cảm và quyền xoá:** *(Lưu ý: NĐ 13/2023/NĐ-CP đã hết hiệu lực từ 01/01/2026 theo Điều 42 NĐ 356/2025/NĐ-CP; áp dụng **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **NĐ 356/2025/NĐ-CP**).* Theo **NĐ 356, Điều 4 khoản 1 điểm k & khoản 2**, thông tin thẻ và lịch sử giao dịch là **dữ liệu cá nhân nhạy cảm**, đòi hỏi phân quyền hạn chế, quy trình xử lý và bảo mật nghiêm ngặt. Vector giao dịch gắn với `customer_id`/`tx_id` qua bảng lineage vẫn giúp nhận diện chủ thể nên vẫn là dữ liệu nhạy cảm (chỉ thoát phạm vi khi khử nhận dạng triệt để theo **Luật 91, Điều 2 khoản 1**; mã hoá vẫn là dữ liệu cá nhân theo **Điều 12 khoản 1**). Khi khách thực hiện quyền yêu cầu xoá (**Luật 91, Điều 4 khoản 1 điểm d, Điều 14 khoản 1**), hệ thống tra bảng lineage xoá toàn bộ vector theo `customer_id` ở Postgres và Qdrant với **`erasure_lag_p99_s = 0,061 s`** (Qdrant) / `1,027 s` (Postgres) — rất nhỏ so với hạn **20 ngày** (phản hồi trong 02 ngày làm việc, **NĐ 356, Điều 5 khoản 4**), nên nút thắt nằm ở **quy trình xác minh và rà soát ngoại lệ pháp lý**, không ở kỹ thuật. Do `DELETE` chỉ đánh dấu dead tuple/tombstone (đạt 0 ghost ngay trên truy vấn) trong khi dữ liệu vẫn tồn trên đĩa tới khi `VACUUM` (`20,56 s` ở Postgres) / segment compaction chạy và backup cũ hết hạn, cần compaction cưỡng bức kết hợp mã hoá đĩa/crypto-shredding để đáp ứng xoá "bằng biện pháp an toàn, chặn khôi phục trái phép" (**Luật 91, Điều 14 khoản 3**). Trường hợp phải giữ lại hồ sơ để phòng, chống tội phạm/gian lận hoặc theo luật chuyên ngành (**Luật 91, Điều 14 khoản 2 & 5, Điều 19 khoản 1 điểm b**), ngân hàng phải thông báo chủ thể và **rút vector khỏi chỉ mục phê duyệt trực tuyến** đưa vào kho cách ly riêng (hoặc khử nhận dạng); đồng thời tuân thủ báo sự cố lộ dữ liệu nhạy cảm trong **72 giờ** (**Luật 91, Điều 23 khoản 1, Điều 27 khoản 1; NĐ 356, Điều 8**) và quản trị rủi ro AI/MFA/giám sát liên tục (**Luật 91, Điều 30; NĐ 356, Điều 9**).
4. **Vận hành theo TT 09/2020/TT-NHNN** *(cần rà soát các văn bản sửa đổi sau năm 2020 trước khi trình duyệt chính thức)*: Hệ thống phê duyệt thẻ 24/7 không chấp nhận ngừng ngoài kế hoạch xếp tối thiểu **Cấp độ 3** (hoặc **Cấp độ 4** nếu từ 10 triệu khách hàng trở lên, **Điều 5 khoản 4–5, 7**). Vector thuộc **"Thông tin cá nhân"** (Điều 4 khoản 3) và do tính nhạy cảm tài chính được phân loại nội bộ thành **"Thông tin bí mật"** (**Điều 4 khoản 4**) → bắt buộc mã hoá khi tạo lập, truyền tải (TLS/mTLS) và lưu trữ (TDE/LUKS + KMS) cùng giải pháp chống thất thoát dữ liệu DLP (**Điều 8 khoản 3–4**). Vận hành tách môi trường prod/dev/test, kiểm soát kép (**Điều 20**); sao lưu tự động trong **24 giờ**, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, diễn tập khôi phục mỗi năm (**Điều 22**) và dự phòng thảm hoạ thay thế trong **4 giờ** (**Điều 49–52**); log tập trung (cả hiệu năng) lưu 3 tháng trực tuyến + 1 năm sao lưu, đồng bộ NTP, cấm admin sửa/xoá log của chính mình (**Điều 26**); mỗi người một tài khoản, tài khoản dịch vụ gắn chủ sở hữu, quản trị qua máy trung gian giới hạn thời gian và phân quyền tối thiểu đối chiếu `BYPASSRLS`/`SECURITY DEFINER` (**Điều 28, 30**); thiết kế/kiểm thử an toàn trước go-live và kiểm soát thay đổi (**Điều 37, 41, 42**). **Chi phí thêm khi vận hành Qdrant:** nhân đôi phạm vi tuân thủ TT 09/2020 cho cụm Qdrant (mã hoá, backup 24h, DR 4h, đẩy log về SIEM, PAM/RBAC độc lập và kiểm thử an toàn riêng).
5. **Rollback:** Áp dụng cơ chế **blue-green collection/alias** trên Qdrant (đổi alias từ collection mới về collection cũ hoặc tắt feature flag tra vector trên Gateway để quay về rule + mô hình ML cơ sở khi `catch@1%` hoặc p99 suy giảm). Thời gian quay lại (RTO) **< 1 phút** mà không mất dữ liệu (đáp ứng yêu cầu phương án khôi phục thay đổi tại Điều 41 TT 09/2020).
6. **Giới hạn của bằng chứng:** (i) PaySim là dữ liệu mô phỏng mobile money, không phải giao dịch thẻ thật; (ii) Cohere 100K là vector văn bản Wikipedia, chỉ làm proxy độ khó 768 chiều; (iii) benchmark chạy closed loop đánh giá thấp đuôi p99 do coordinated omission trong khi lưu lượng thẻ thật là open loop; (iv) 100K vector nằm gọn trong RAM và bộ sinh tải chạy chung host với container, khác xa quy mô hàng trăm triệu giao dịch cần phân mảnh và DiskANN/lưu trữ ngoài RAM.

## Ghi chú dùng AI

- **Công cụ đã dùng:** Antigravity (trợ lý AI dùng mô hình Gemini) hỗ trợ thiết lập môi trường `.venv` Python 3.12, chạy các lệnh `lab.py` theo `docs/LAB.md` (A–D), tổng hợp số liệu từ `results/` và biên tập trình bày báo cáo `submission/REPORT.md`.
- **Phần tự kiểm tra lại:** Đã tự kiểm tra toàn bộ checksum dữ liệu (`check_setup.py` in `Sẵn sàng`), kiểm chứng mọi con số đối chiếu từng dòng với `results/fraud.csv`, `results/ramp.csv`, `results/sweep.csv`, `results/branch.csv`, `results/leak-20261207-160359.json`, `results/leaderboard.csv`, `results/race-2A202603655-qd-turbo-20261207-161547.json` và `data/paysim/paysim-stats.json`, đối chiếu điều khoản pháp lý với `docs/LEGAL_NOTES.md`, và chạy `python3 -m labkit` xác nhận hợp lệ trước khi nộp.
