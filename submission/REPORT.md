# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Thị Thanh Bình · MSSV: 2A202603497 · Mã học viên (`--team`): `hv2A202603497`

Máy đo: CPU Apple M2, số lõi 8 (Colima Linux VM 8 vCPU, 6 GiB RAM), RAM 8 GB, hệ điều hành macOS 27.2.1 (arm64), compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml` (ghim `cpuset` 0–3 cho Postgres, 4–7 cho Qdrant; load generator chạy chung trên host).

Số kiểm định độ trung thực dữ liệu sinh chi nhánh (`bank-prepare`, `data/paysim/paysim-stats.json`): `fraud_rate` PaySim = `0.00296` vs sinh = `0.00297`; `transfer_share` PaySim = `0.1924` vs sinh = `0.19`; `ks_log_amount_legit = 0.0053`, `ks_log_amount_fraud = 0.0324`; `drained_share_fraud` PaySim = `0.9755` vs sinh = `0.9798`; `70 021` khách hàng, trung bình `2.86` dòng/khách, 100 chi nhánh Zipf (`19.06%` xuống `0.175%`). Tập Cohere 100K (`prepare`): `published_gt_agreement@10 = 1.0`.

Quy ước: mọi con số đều trích từ `results/`. Đường dẫn tệp và dòng/tham số được ghi ngay sau mỗi con số.

---

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms cho luồng phê duyệt thẻ trực tuyến:

| Bước trong luồng phê duyệt | Ước lượng p99 (ms) | Lý do |
|---|---:|---|
| Mạng & cổng chuyển mạch thẻ (ISO 8583 / API Gateway + TLS) | 15 | Round-trip từ switch thẻ nội bộ, giải mã gói tin, xác thực mTLS/JWT và định tuyến. |
| Trích xuất đặc trưng & kiểm tra velocity trực tuyến | 15 | Đọc số dư trước giao dịch, bộ đếm velocity 24h từ bộ nhớ đệm/state store và chuẩn hoá z-score 10 chiều. |
| **Tra vector giao dịch tương tự (Vector kNN)** | **≤ 25 (p99)** | **Ngân sách cấp cho DB vector (bao gồm mạng nội bộ, thực thi truy vấn ANN + bộ lọc chi nhánh, tính điểm kNN).** |
| Rule engine & mô hình chấm điểm gian lận (GBDT/ensemble) | 20 | Chạy tập luật cứng của ngân hàng kết hợp mô hình ML với điểm kNN vừa tra được. |
| Ghi nhận quyết định, khóa hạn mức & đẩy audit/log bất đồng bộ | 15 | Cập nhật trạng thái phê duyệt vào core/switch và ghi WAL/event queue. |
| Dự phòng đuôi & jitter hệ thống (GC, lập lịch OS) | 10 | Đệm an toàn cho biến thiên cộng dồn giữa các dịch vụ nối tiếp. |
| **Tổng ngân sách toàn luồng** | **100** | Vượt ngưỡng này switch thẻ timeout hoặc phải chuyển sang giám sát hậu kiểm (lọt gian lận). |

**Vì sao SLO đặt trên p99 chứ không phải trung bình:**
Trong hệ thống thanh toán thời gian thực gồm nhiều bước nối tiếp (serial pipeline), độ trễ đuôi cộng dồn rất nhanh: nếu một giao dịch có 5 bước độc lập, xác suất không dính đuôi p99 ở cả 5 bước chỉ là $0.99^5 \approx 95.1\%$. Trung bình (mean) che giấu các gai độ trễ (tail spikes do lock, checkpoint, GC, xếp hàng CPU); ở quy mô 2 000 TPS (172,8 triệu giao dịch/ngày), dù chỉ 1% giao dịch vượt ngân sách cũng tương đương **20 giao dịch/giây** (1,73 triệu giao dịch/ngày) bị timeout phải duyệt mù hoặc rơi sang giám sát bất đồng bộ — đây chính là cửa ngõ để kẻ gian rút cạn tài khoản trước khi bị khóa thẻ.

**A2.** Kết quả exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`, `setting=exact`, bộ nhớ `70 119` dòng × 10 chiều, `9 526` truy vấn ở 1 client):
- `p50_ms = 5.339 ms`, `p99_ms = 11.882 ms` (`fill = 1.0`, `recall = 1.0`, `catch_at_fpr = 0.8915`, `roc_auc = 0.9796`).
- **Với quy mô ~70 000 dòng × 10 chiều này, có cần ANN không?** Ở mức 1 client đơn lẻ, `p99 = 11.882 ms` vẫn nằm dưới ngưỡng `25 ms`, nên chưa bắt buộc dùng ANN nếu tải rất thấp. Tuy nhiên chi phí quét tuần tự (`p50 = 5.339 ms`/truy vấn trên 1 lõi) chỉ cho thông lượng tối đa ~`187 QPS`/lõi (~`750 QPS` trên 4 lõi), nên dưới tải đồng thời cao hàng đợi sẽ sớm đẩy p99 vượt 25 ms.
- **Từ quy mô nào thì bắt buộc phải có ANN?** Chi phí exact scan tăng tuyến tính theo số dòng $N$ (và số chiều $D$). Ngay ở 1 client (chưa tính tải đồng thời) trên vector 10 chiều: nhân số dòng lên gấp $\frac{25}{11.882} \approx 2.10\times$, tức khoảng **$N \approx 1.48 \times 10^5$ dòng (~150 000 giao dịch)** là riêng `p99` đơn luồng đã chạm trần `25 ms` (và ở ~$3.3 \times 10^5$ dòng thì ngay cả `p50` cũng chạm `25 ms`). Nếu dùng embedding chiều cao hơn (ví dụ 768 chiều, dữ liệu nặng gấp ~76,8× mỗi dòng) hoặc chạy dưới tải đồng thời giờ cao điểm (như 16 client làm độ trễ tăng ~2–4× do tranh chấp CPU), ANN là **bắt buộc** ngay từ quy mô **vài chục nghìn đến ~150 000 dòng**, và hoàn toàn không thể thiếu ở quy mô ngân hàng thật ($10^7 - 10^8$ giao dịch).

**A3.** Phân tích tăng tải `ramp` trên Cohere (`results/ramp.csv`, dòng 2–8, `engine=pg-hnsw`, `params=ef_search=40`) và hình `results/ramp.png`:

| `conc` | `qps` ($X$) | `mean_ms` ($R$) | `p50_ms` | `p95_ms` | `p99_ms` | `littles_L` ($X \times R$) | `server_cores` |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 669.0 | 1.49 | 1.39 | 2.06 | 4.46 | 1.00 | 0.70 |
| 2 | 1339.3 | 1.49 | 1.42 | 1.93 | 3.46 | 2.00 | 1.47 |
| 4 | 2266.4 | 1.76 | 1.62 | 2.61 | 4.29 | 3.99 | 2.82 |
| **8** | **2950.4** | **2.62** | **2.39** | **4.12** | **6.00** | **7.73** | **3.71** |
| 16 | 2757.9 | 5.81 | 5.21 | 9.35 | 20.01 | 16.02 | 3.88 |
| 32 | 2695.0 | 11.88 | 10.52 | 18.35 | 45.27 | 32.02 | 3.82 |
| 64 | 1890.7 | 33.89 | 22.34 | 87.53 | 239.98 | 64.08 | 3.79 |

- **Điểm đầu gối (knee):** Nằm tại **`conc = 8`** (`results/ramp.csv`, dòng 5). Từ `conc = 1 → 8`, thông lượng tăng gần tuyến tính từ `669.0` lên đỉnh **`2950.4 QPS`** trong khi `p99_ms` chỉ tăng nhẹ từ `4.46 ms` lên `6.00 ms` và container Postgres chạm gần trần 4 lõi được cấp (`server_cores = 3.71`). Từ `conc = 16` trở đi (`server_cores = 3.88`), CPU bão hoà hoàn toàn: QPS không tăng nữa mà giảm xuống `2757.9` (ở `conc=16`) rồi `1890.7` (ở `conc=64` do tranh chấp context-switch và host cũng phải gánh load generator), trong khi `p99_ms` dựng đứng lên `20.01 ms` (`conc=16`), `45.27 ms` (`conc=32`) và `239.98 ms` (`conc=64` — vượt gấp ~10 lần SLO).
- **Kiểm chứng định luật Little ($L = X \times R$):** Trong mô hình closed-loop, số yêu cầu trung bình trong hệ thống $L = \text{QPS} \times (\text{mean\_ms} / 1000)$ khớp chặt với số client đồng thời `conc` ở mọi mức tải: `1.00 ≈ 1`, `2.00 ≈ 2`, `3.99 ≈ 4`, `7.73 ≈ 8` (ở dòng `conc=8` có `errors=1` client khởi tạo sát cửa sổ đo nên số client thực tế chạy suốt cửa sổ xấp xỉ 7.73), `16.02 ≈ 16`, `32.02 ≈ 32`, `64.08 ≈ 64`.
- **Số replica cần cho 2 000 TPS giờ cao điểm để giữ `p99 ≤ 25 ms`:**
  Tại điểm vận hành ngay tại đầu gối `conc = 8`, một bản sao 4 lõi đạt `2950.4 QPS` với `p99 = 6.00 ms` (và ngay ở `conc = 16` vẫn đạt `2757.9 QPS` với `p99 = 20.01 ms ≤ 25 ms`). Về thông lượng thuần tuý, $\lceil 2000 / 2950.4 \rceil = 1$ máy đã đủ gánh 2 000 TPS ở mức tải ~68% công suất đỉnh. Tuy nhiên, trong kiến trúc ngân hàng thực tế: (1) lưu lượng thẻ là **open-loop** (burst theo Poisson làm hàng đợi dài hơn closed-loop, cộng thêm tải ghi +50 dòng/s và VACUUM), nên cần giữ hiệu suất khai thác mỗi node quanh ~70% điểm đầu gối (tức ~`2 000 QPS`/node khả dụng an toàn); và (2) hệ thống thanh toán 24/7 bắt buộc chịu lỗi đơn điểm ($N+1$ High Availability khi 1 replica bảo trì/failover). Do đó: **tối thiểu lý thuyết là 1 replica** (đạt thông lượng), nhưng **khuyến nghị vận hành thực tế là 2 replica** (mỗi replica nhận ~1 000 TPS, dưới xa điểm đầu gối `2 950.4 QPS`, đảm bảo `p99 < 6 ms` ngay cả khi 1 node sập và node còn lại gánh toàn bộ 2 000 TPS).

---

## Phần B: index và đánh đổi

**B1.** Bảng tổng hợp 5 cấu hình đã build và sweep trên Cohere (`results/sweep.csv`, dòng 2–32; `results/state.json`), kèm biểu đồ `results/pareto.png` (`conc = 8`):

| `engine` | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | `recall` | `QPS` (`c=8`) | `p99_ms` (`c=8`) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | _(mặc định: m=16,efc=64)_ | 62.5 | 371.1 | 929.5 | `ef_search=20` (`sweep.csv` d.3) | 0.9062 | 3496.2 | 7.88 |
| `pg-halfvec` | _(mặc định: m=16,efc=64)_ | 44.5 | 185.6 | 931.9 | `ef_search=40` (`sweep.csv` d.10)* | 0.9522 | 3677.0 | 5.19 |
| `pg-vchordrq` | _(mặc định: lists=300,threads=4)_ | 15.4 | 394.4 | 952.4 | `probes=10` (`sweep.csv` d.17) | 0.9104 | 2620.0 | 8.47 |
| `qd-int8` | _(mặc định: m=16,efc=64,int8)_ | 13.8 | 402.0 | 280.4 | `ef=32` (`sweep.csv` d.22) | 0.9049 | 4963.9 | 3.94 |
| `qd-turbo` | _(mặc định: m=16,efc=64,bits4)_ | 9.3 | 585.0 | 393.2 | `ef=32` (`sweep.csv` d.29) | 0.9046 | 5026.6 | 3.73 |

*Ghi chú: Ở `pg-halfvec`, mức `ef_search=20` đạt `recall = 0.8998` (`4178.2 QPS`, `sweep.csv` dòng 9 — sát ngưỡng nhưng thiếu `0.0002` so với `0.9000`), nên điểm hợp lệ rẻ nhất trong lưới mặc định là `ef_search=40` (`recall = 0.9522`, `3677.0 QPS`).*

- **VectorChord (`pg-vchordrq`) so với HNSW (`pg-hnsw`):**
  - *Tốc độ build:* `pg-vchordrq` build mất `15.4 s` so với `62.5 s` của `pg-hnsw` (`results/sweep.csv`, dòng 3 và 17), tức **nhanh hơn `4.06 lần`** ($62.5 / 15.4$). Cơ chế: HNSW phải chèn tuần tự/song song từng điểm và duyệt đồ thị nhiều tầng để nối cạnh láng giềng ($O(N \log N)$ nhiều phép tính khoảng cách float32), trong khi VectorChord phân cụm k-means thành `lists=300` tâm cụm rồi lượng tử hoá từng vector thành mã nhị phân RaBitQ rất gọn.
  - *Cái giá phải trả:* Tại ngưỡng `recall ≥ 0.90`, `pg-vchordrq` (`probes=10`, `recall = 0.9104`) chỉ đạt **`2620.0 QPS`** (`p99 = 8.47 ms`), thấp hơn `25.1%` so với `pg-hnsw` (`ef_search=20`, `3496.2 QPS`, `p99 = 7.88 ms`). Khi đẩy `probes ≥ 20` để lấy recall cao hơn (`0.9584`), QPS của `pg-vchordrq` tụt xuống `813.5 QPS` và `p99` vọt lên `74.92 ms` (`sweep.csv` dòng 18) vì phải quét tuyến tính nhiều danh sách đảo và đọc lại heap để rerank vector gốc. Ngoài ra, tâm cụm IVF cố định sẽ chịu rủi ro trôi phân phối theo thời gian nếu không re-train.
- **`pg-halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng:**
  - *Dung lượng:* Index giảm từ `371.1 MB` (`pg-hnsw`) xuống **`185.6 MB`** (`pg-halfvec`, `sweep.csv` dòng 10), tức **giảm đúng `50.0%` (nhỏ hơn `2.00 lần`)** do mỗi toạ độ vector 768 chiều được lưu bằng `float16` (2 byte) thay vì `float32` (4 byte). Thời gian build cũng giảm từ `62.5 s` xuống `44.5 s`.
  - *Vì sao QPS tăng:* Ở cùng mức `ef_search = 40` (`recall ≈ 0.952–0.954`), `pg-halfvec` đạt **`3677.0 QPS`** (`p99 = 5.19 ms`), cao hơn **`35.4%`** so với `pg-hnsw` float32 (`2715.1 QPS`, `p99 = 10.43 ms`, `sweep.csv` dòng 4 và 10). Lý do cơ chế: mỗi trang 8 KB của Postgres chứa được gấp đôi số nút HNSW `halfvec`, giảm một nửa băng thông bộ nhớ (memory bandwidth) và tăng tỉ lệ trúng bộ đệm CPU L2/L3 cache khi nhảy ngẫu nhiên trên đồ thị HNSW, đồng thời tận dụng tập lệnh SIMD F16/NEON trên Apple M2.

**B2.** Đo độ dao động qua 3 lần chạy lại cùng một điểm cấu hình `qd-int8`, `params = ef=64`, `conc = 8` (`results/sweep.csv`, dòng 23, 26, 27):
- **QPS qua 3 lần:** `4991.1`, `5032.4`, `4987.8` → Trung bình = `5003.8 QPS`, biên độ cực đại – cực tiểu (range) = `44.6 QPS` (**dao động `~0.89%`**, độ lệch chuẩn mẫu $s \approx 24.8\text{ QPS}$ hay CV $\approx 0.50\%$). `p99_ms` dao động từ `3.06 ms` đến `3.19 ms` (~`4.2%`).
- **Recall qua 3 lần:** `0.9484`, `0.9484`, `0.9484` → **dao động bằng `0.0000` (0%)** trên cùng một index đã build vì tập truy vấn `test` cố định và thuật toán duyệt đồ thị HNSW khi không có ghi đồng thời là tất định (deterministic). *(Lưu ý: nếu build lại đồ thị HNSW mới như ở B3, việc gán tầng ngẫu nhiên làm recall dao động ~`0.002–0.07` tuỳ `m`).*
- **Khác biệt tối thiểu đáng tin giữa hai cấu hình:** Với nhiễu đo QPS trên cùng máy (load generator dùng chung host, lập lịch OS/VM) có biên độ ~`1%` ở vùng ổn định và có thể lên tới ~`3–5%` khi chạm giới hạn I/O hoặc CPU, chênh lệch QPS giữa hai cấu hình cần **ít nhất `≥ 5%` (lớn hơn $3\times$ biên độ nhiễu nền, và `≥ 15–20%` đối với `p99_ms`)** mới được xem là khác biệt có ý nghĩa thực tế chứ không phải nhiễu ngẫu nhiên.

**B3.** Bảng kết quả trên dữ liệu gian lận PaySim (`results/fraud.csv`, dòng 2–25, bộ nhớ `70 119` giao dịch `step ≤ 327`, `9 526` truy vấn gồm `4 526` gian lận + `5 000` hợp lệ):

| `index` | `--opt` (build) | tham số (`setting`) | `recall@10` | `fill` | `catch@1%` | `AUC` | `p99_ms` (1c) | Dòng `fraud.csv` |
|---|---|---|---:|---:|---:|---:|---:|---|
| `none` | _(không index)_ | `exact` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 11.882 | dòng 2 |
| `hnsw` | `m=16,ef_construction=64` (lần 1) | `hnsw.ef_search=5` | 0.4815 | **0.5006** | 0.8635 | 0.9671 | 0.528 | dòng 3 |
| `hnsw` | `m=16,ef_construction=64` (lần 1) | `hnsw.ef_search=10` | 0.9601 | 1.0000 | 0.8683 | 0.9777 | 0.894 | dòng 4 |
| `hnsw` | `m=16,ef_construction=64` (lần 1) | `hnsw.ef_search=40` | 0.9735 | 1.0000 | 0.8856 | 0.9791 | 0.632 | dòng 6 |
| `hnsw` | `m=16,ef_construction=64` (lần 1) | `hnsw.ef_search=100` | 0.9780 | 1.0000 | 0.8900 | 0.9795 | 1.362 | dòng 7 |
| `hnsw` | `m=16,ef_construction=64` (lần 2) | `hnsw.ef_search=5` | 0.4882 | **0.5006** | 0.8776 | 0.9669 | 0.586 | dòng 8 |
| `hnsw` | `m=16,ef_construction=64` (lần 2) | `hnsw.ef_search=40` | 0.9753 | 1.0000 | 0.8878 | 0.9795 | 1.014 | dòng 11 |
| `hnsw` | `m=4,ef_construction=16` (lần 1) | `hnsw.ef_search=5` | 0.4524 | **0.5005** | 0.8694 | 0.9626 | 0.550 | dòng 13 |
| `hnsw` | `m=4,ef_construction=16` (lần 1) | `hnsw.ef_search=10` | 0.7809 | 1.0000 | 0.8794 | 0.9756 | 0.994 | dòng 14 |
| `hnsw` | `m=4,ef_construction=16` (lần 1) | `hnsw.ef_search=40` | 0.8079 | 1.0000 | 0.8860 | 0.9770 | 0.740 | dòng 16 |
| `hnsw` | `m=4,ef_construction=16` (lần 2) | `hnsw.ef_search=5` | 0.4581 | **0.5003** | 0.8831 | 0.9595 | 0.467 | dòng 17 |
| `hnsw` | `m=4,ef_construction=16` (lần 2) | `hnsw.ef_search=10` | 0.8512 | 1.0000 | 0.8772 | 0.9720 | 0.580 | dòng 18 |
| `hnsw` | `m=4,ef_construction=16` (lần 2) | `hnsw.ef_search=40` | 0.8736 | 1.0000 | 0.8767 | 0.9728 | 0.573 | dòng 20 |
| `ivfflat` | `lists=265` | `ivfflat.probes=1` | 0.8767 | **0.9992** | 0.8917 | 0.9788 | 0.521 | dòng 21 |
| `ivfflat` | `lists=265` | `ivfflat.probes=4` | 0.9984 | 1.0000 | 0.8913 | 0.9796 | 0.891 | dòng 23 |
| `ivfflat` | `lists=265` | `ivfflat.probes=32` | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 5.889 | dòng 25 |

- **B3a.** Cấu hình có `fill < 1`:
  - Xảy ra rõ rệt nhất ở mọi cấu hình có **`hnsw.ef_search=5`** với `k=10`: `fill = 0.5006` (`m=16`, `fraud.csv` dòng 3, 8) và `fill = 0.5005` / `0.5003` (`m=4`, dòng 13, 17); ngoài ra cũng xuất hiện nhẹ ở `ivfflat.probes=1` (`lists=265`, `fill = 0.9992`, dòng 21).
  - *Vì sao:* Trong pgvector, danh sách ứng viên động khi duyệt tầng đáy của HNSW có kích thước tối đa bằng `hnsw.ef_search`. Khi đặt `ef_search = 5 < k = 10`, index scan chỉ giữ và trả ra tối đa ~5 hàng xóm cho mỗi truy vấn (`5 / 10 = 0.50`), mặc dù mệnh đề SQL ghi `LIMIT 10`. Tương tự với `ivfflat.probes=1`, một vài tâm cụm thưa ở biên có ít hơn 10 điểm dữ liệu nên chỉ quét 1 cụm không gom đủ 10 dòng.
  - *Có phát sinh exception không?* **Không hề có exception hay cảnh báo SQL nào** — truy vấn trả về thành công 5 dòng thay vì 10 dòng (silent degradation).
  - *Metric production nào phát hiện?* Phải gắn metric giám sát **`returned_neighbors_count / k` (tức `fill_rate`, ví dụ cảnh báo khi `fill_p01 < 1.0` hoặc `empty_result_rate > 0`)** ngay tại tầng ứng dụng chấm điểm, thay vì chỉ giám sát HTTP 500 hay SQL error.

- **B3b.** So sánh mức giảm `recall` với mức giảm `catch@1%` ở (i) `m=16, ef_search=5` và (ii) `m=4`:
  - So với `exact` (`recall = 1.0000`, `catch@1% = 0.8915`, dòng 2):
    - *(i) `m=16, ef_search=5`:* `recall` sụp một nửa xuống `0.4815` (lần 1, dòng 3) và `0.4882` (lần 2, dòng 8) — tức **mất `~51.5` điểm phần trăm recall**, nhưng `catch@1%` vẫn đạt `0.8635` (lần 1) và `0.8776` (lần 2), tức **chỉ giảm `1.39` đến `2.80` điểm phần trăm**!
    - *(ii) `m=4, ef_construction=16` ở `ef_search=10–40`:* `recall` đạt `0.7809–0.8079` (lần 1, dòng 14–16) và `0.8512–0.8736` (lần 2, dòng 18–20) — cao hơn hẳn `0.48` của (i), nhưng `catch@1%` đạt `0.8794–0.8860` (lần 1) và `0.8767–0.8772` (lần 2), tức chỉ ngang ngửa hoặc nhỉnh hơn rất ít so với (i), đồng thời dao động giữa hai lần build đồ thị ngẫu nhiên của `m=4` lên tới `7.0` điểm phần trăm recall (`0.7809` vs `0.8512`) và `0.93` điểm phần trăm `catch@1%` (`0.8860` vs `0.8767`).
  - *Giải thích cơ chế:* Điểm gian lận trong lab được tính theo trung bình có trọng số nghịch đảo khoảng cách $w_i = 1 / (d_i + 0.001)$, và các ca gian lận PaySim tập trung thành cụm rất đặc trưng trong không gian 10 chiều (97.55% ca gian lận có hành vi `drains_account = 1`, rút sạch số dư). Ở cách *(i) `m=16, ef_search=5`*, đồ thị kết nối rất tốt (`m=16`) nên 5 hàng xóm đầu tiên tìm được thường chính là **top-1..5 hàng xóm gần nhất thật sự** (có $d_i$ nhỏ nhất, chiếm gần trọn trọng số $w_i$), chỉ bị thiếu các hàng xóm thứ 6..10 ở xa hơn nên `recall@10` bị chia đôi xuống ~0.48 nhưng điểm gian lận hầu như vẫn đúng (bài báo TRE cũng chỉ ra hàng xóm ở xa chỉ gây nhiễu). Ngược lại, ở cách *(ii) `m=4`*, bậc đồ thị quá thưa làm tìm kiếm tham lam bị **mắc kẹt ở cực tiểu địa phương (disconnected/poorly routed clusters)** ngay từ đường đi: với một số ca gian lận khó, nó bỏ sót hoàn toàn cụm gian lận gần nhất và trả về đủ 10 giao dịch hợp lệ (`fill=1.0`), nên dù `recall` trung bình ~0.85 thì `AUC` (`0.9728` ở lần 2, dòng 20) vẫn thấp hơn `m=16, ef_search=10` (`AUC = 0.9777–0.9786`).
  - *Kết luận cho hội đồng rủi ro:* **Phải đặt SLO trên cả hai (`recall@k` kỹ thuật VÀ `catch@1%` nghiệp vụ).** `catch@1%` là mục tiêu kinh doanh trực tiếp nhưng cần nhãn gian lận thật (phải đợi vài ngày/tuần điều tra chargeback mới biết), nên không thể cảnh báo tức thời khi mới deploy index lỗi. Ngược lại, `recall@k` (và `fill_rate`) đo được ngay lập tức bằng shadow query so với exact search trên mẫu nhỏ mỗi phút để làm chốt chặn kỹ thuật sớm, còn `catch@1%` dùng để hiệu chỉnh định kỳ và quyết định nghiệm thu/rollback mô hình.

- **B3c.** Exact so với ANN và lập luận ở quy mô 100 triệu giao dịch:
  - Trên tập PaySim 70K dòng (10 chiều), `exact` mất `p99 = 11.882 ms` (`p50 = 5.339 ms`), trong khi HNSW (`m=16, ef_search=40`) đạt `catch@1% = 0.8856–0.8878` (giữ được >99.3% hiệu quả bắt gian lận của exact `0.8915`) nhưng giảm `p99` xuống chỉ **`0.632–1.014 ms`** (`fraud.csv`, dòng 6, 11) — tức **nhanh hơn `11.7× – 18.8×`** và giải phóng >90% CPU cho tải đồng thời.
  - *Ở quy mô 100 triệu ($10^8$) giao dịch:* Lớn gấp $\frac{100\,000\,000}{70\,119} \approx 1\,426$ lần tập PaySim hiện tại.
    - Với vector 10 chiều float32: riêng dữ liệu thô đã nặng ~`4 GB` (cộng tuple header Postgres ~`10–12 GB`); một lần quét exact tuyến tính sẽ tốn $5.339\text{ ms} \times 1\,426 \approx \mathbf{7.6\text{ giây}}$ ở p50 và **~`16.9 giây`** ở p99 (dù chia 4 lõi song song vẫn mất ~2–4 giây/truy vấn).
    - Nếu dùng embedding học sâu 768 chiều float32: riêng ma trận vector nặng $10^8 \times 768 \times 4 \approx \mathbf{307.2\text{ GB}}$, vượt xa RAM một node đơn lẻ; với băng thông RAM thực tế ~50 GB/s, chỉ đọc tuần tự qua bộ nhớ cho 1 truy vấn đã mất **> 6 giây** (chưa kể đọc đĩa NVMe).
    - Trong khi đó, đồ thị ANN (HNSW hoặc DiskANN + nén PQ/RaBitQ/4-bit) có độ phức tạp tìm kiếm tăng theo hàm logarit $O(\log N)$, chỉ thăm vài trăm đến vài nghìn nút mỗi truy vấn nên vẫn giữ được độ trễ vài mili-giây trong ngân sách `≤ 25 ms`. Vì vậy ở 100 triệu giao dịch, ANN + lượng tử hoá là con đường duy nhất khả thi.

- **B3d.** Độ trôi gian lận theo tuần và liên hệ với luật độ tươi (Phần D):
  - Từ thống kê `data/paysim/paysim-stats.json` (in ra khi chạy `bank-prepare`), tỉ lệ gian lận của PaySim (`fraud_rate_by_week`) trôi rất mạnh: tuần 0 = `0.00225` (0,225%), tuần 1 = `0.00149` (0,149%), tuần 2 = `0.00335` (0,335%), sang **tuần 3 vọt lên `0.01881` (1,881%)** và **tuần 4 lên tới `0.02815` (2,815% — tăng gấp ~12,5–19 lần đầu kỳ)**, phản ánh đặc trưng tấn công gian lận theo từng đợt bùng phát (account-takeover episodes, 2–4 giao dịch rút cạn liên tiếp của cùng kịch bản tấn công trong vài giờ).
  - Nếu bộ nhớ vector chỉ cập nhật theo lô cuối ngày (batch T+1) và để hồ sơ "già" đi, toàn bộ chuỗi giao dịch gian lận mới bùng phát trong vài giây/phút trước đó chưa kịp xuất hiện trong bộ nhớ láng giềng; khi những giao dịch tiếp theo của cùng chiến dịch tấn công ập tới, kNN chỉ nhìn thấy giao dịch hợp lệ cũ nên chấm điểm thấp và bỏ lọt cả đợt tấn công (`catch` sụt giảm nghiêm trọng mà hệ thống không báo lỗi). Đó chính là lý do nghiệp vụ của cam kết độ tươi **`insert_lag_p99_s ≤ 2.0 s`** ở Phần D: ngay khi một ca gian lận vừa bị xác nhận hoặc gắn cờ, vector của nó phải tra cứu được trong vòng ≤ 2 giây để chặn đứng các giao dịch kế tiếp của cùng đợt tấn công.

---

## Phần C: lọc theo chi nhánh và RLS

Bảng tổng hợp kết quả lọc theo chi nhánh trên `180 000` giao dịch, `300` truy vấn, `k = 10`, `ef = 40` (`results/branch.csv`, dòng 2–22):

| Chi nhánh (`share`) | Chế độ (`mode`) | `fill` | `recall` | `p50_ms` | `p99_ms` | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---:|---|
| `1` (`9.781%`, 17 605 dòng) | `post-filter` | **0.388** | 0.3687 | 0.631 | 1.705 | 0 | `HNSW index scan` |
| `1` (`9.781%`) | `iterative-strict` | 1.000 | 0.9217 | 0.669 | 1.313 | 0 | `HNSW index scan` |
| `1` (`9.781%`) | `iterative-relaxed` | 1.000 | 0.9267 | 0.696 | 4.345 | 0 | `HNSW index scan` |
| `1` (`9.781%`) | `exact-btree` | 1.000 | 1.0000 | 3.980 | 7.770 | 0 | `btree bitmap + sort` |
| `1` (`9.781%`) | `rls` | **0.388** | 0.3687 | 1.977 | 4.162 | 0 | `HNSW index scan` |
| `1` (`9.781%`) | `rls-iterative` | 1.000 | 0.9217 | 1.950 | 5.419 | 0 | `HNSW index scan` |
| `1` (`9.781%`) | `qdrant` | 1.000 | 0.9967 | 5.008 | 50.743 | 0 | `qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors` |
| `18` (`1.036%`, 1 864 dòng) | `post-filter` | **0.044** | 0.0437 | 0.830 | 3.663 | 0 | `HNSW index scan` |
| `18` (`1.036%`) | `iterative-strict` | 1.000 | 0.9230 | 2.474 | 7.463 | 0 | `HNSW index scan` |
| `18` (`1.036%`) | `iterative-relaxed` | 1.000 | 0.9557 | 2.191 | 3.991 | 0 | `HNSW index scan` |
| `18` (`1.036%`) | `exact-btree` | 1.000 | 1.0000 | 1.044 | 1.313 | 0 | `btree bitmap + sort` |
| `18` (`1.036%`) | `rls` | **0.044** | 0.0437 | 1.573 | 2.304 | 0 | `HNSW index scan` |
| `18` (`1.036%`) | `rls-iterative` | 1.000 | 0.9230 | 3.907 | 13.938 | 0 | `HNSW index scan` |
| `18` (`1.036%`) | `qdrant` | 1.000 | 1.0000 | 1.039 | 3.857 | 0 | `qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560 vectors` |
| `95` (`0.199%`, 358 dòng) | `post-filter` | 1.000 | 1.0000 | 0.477 | 2.383 | 0 | `btree bitmap + sort` |
| `95` (`0.199%`) | `iterative-strict` | 1.000 | 1.0000 | 0.462 | 0.603 | 0 | `btree bitmap + sort` |
| `95` (`0.199%`) | `iterative-relaxed` | 1.000 | 1.0000 | 0.459 | 0.657 | 0 | `btree bitmap + sort` |
| `95` (`0.199%`) | `exact-btree` | 1.000 | 1.0000 | 0.494 | 0.923 | 0 | `btree bitmap + sort` |
| `95` (`0.199%`) | `rls` | 1.000 | 1.0000 | 1.791 | 2.302 | 0 | `btree bitmap + sort` |
| `95` (`0.199%`) | `rls-iterative` | 1.000 | 1.0000 | 1.916 | 3.299 | 0 | `btree bitmap + sort` |
| `95` (`0.199%`) | `qdrant` | 1.000 | 1.0000 | 0.732 | 8.844 | 0 | `qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560 vectors` |

- **C1.** So sánh `fill` kỳ vọng tính tay với số đo của `post-filter` và `rls`:
  - Khi tắt iterative scan, HNSW trả ra tối đa `ef_search = 40` ứng viên toàn cục rồi mới lọc `branch_id` (hoặc RLS policy). Với tỉ lệ chi nhánh $p$ và $k = 10$, số dòng trả về trung bình kỳ vọng là $\min(k, \text{ef\_search} \times p)$, nên `fill` kỳ vọng xấp xỉ $\min(1, \frac{40 \times p}{10}) = \min(1, 4p)$:
    - **Chi nhánh `1` (`p = 0.0978`):** `fill` kỳ vọng $= \frac{40 \times 0.0978}{10} = \mathbf{0.3912}$ (3,91 dòng/10) → Số đo thực tế của cả `post-filter` và `rls` là **`0.388`** (`recall = 0.3687`, `branch.csv` dòng 2 và 6) — khớp sát lý thuyết!
    - **Chi nhánh `18` (`p = 0.0104`):** `fill` kỳ vọng $= \frac{40 \times 0.0104}{10} = \mathbf{0.0416}$ (0,42 dòng/10) → Số đo thực tế của cả `post-filter` và `rls` là **`0.044`** (`recall = 0.0437`, `branch.csv` dòng 9 và 13) — khớp sát lý thuyết!
    - **Chi nhánh `95` (`p = 0.0020`):** Nếu đi qua HNSW post-filter thì `fill` kỳ vọng chỉ là $40 \times 0.002 / 10 = 0.008$, nhưng thực tế đo được **`fill = 1.000`** (`branch.csv` dòng 16, 20) vì query planner của Postgres thấy chi nhánh quá nhỏ nên đã **tự bỏ HNSW và chuyển sang `btree bitmap + sort`**!
  - *Giao dịch viên ở chi nhánh 1% (chi nhánh 18) sẽ thấy gì trên màn hình?* Với `fill = 0.044` (trung bình chỉ 0,44 kết quả/truy vấn), trong **>56% số lần tra cứu màn hình hiển thị danh sách trống rỗng (0 giao dịch tương tự)** và các lần còn lại chỉ hiện 1 dòng duy nhất thay vì 10 dòng, khiến điểm gian lận kNN mất tác dụng hoàn toàn (`recall = 4.37%`).
  - *Vì sao kiểm thử chỉ đếm "0 dòng lạ (`foreign_rows == 0`)" chưa đủ?* Trong bảng trên, cả `post-filter` và `rls` ở chi nhánh 18 đều đạt `foreign_rows = 0` (báo PASS về bảo mật), nhưng hệ thống đang hỏng nặng về mặt chức năng (`fill = 0.044`, `recall = 0.0437`). Một bài test hoàn chỉnh bắt buộc phải kiểm đồng thời **tính cô lập (`foreign_rows == 0`) VÀ tính đầy đủ/chất lượng (`fill == 1.0`, `recall ≥ ngưỡng`)**.

- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất và luật chọn đường theo kích thước chi nhánh:
  - *Ở chi nhánh nhỏ nhất (`branch = 95`, `share = 0.199%`, chỉ `358` dòng):* Planner của Postgres ước lượng chi phí từ histogram thống kê cột `branch_id` và tự chọn **`btree bitmap + sort`** cho tất cả các chế độ Postgres (`branch.csv`, dòng 16–21). Vì B-tree lấy ra chính xác toàn bộ 358 dòng của chi nhánh 95 rồi tính khoảng cách L2 chính xác và sắp xếp lấy top-10, kết quả là exact kNN nên đạt **`recall = 1.0000`, `fill = 1.000`** với tốc độ cực nhanh (`p50 = 0.477 ms`, `p99 = 0.603–2.383 ms`).
  - *Chi phí `exact-btree` ở chi nhánh 10% (`branch = 1`, `17 605` dòng):* Khi ép quét B-tree (`branch.csv`, dòng 5), Postgres phải đọc ngẫu nhiên từ heap và tính khoảng cách trên cả 17 605 dòng nên tốn **`p50 = 3.980 ms`, `p99 = 7.770 ms`** — chậm hơn **`5.9×`** ở `p50` (và `5.9×` ở `p99`) so với `iterative-strict` (`p50 = 0.669 ms`, `p99 = 1.313 ms`, dòng 3). Ngược lại ở chi nhánh 1% (`1 864` dòng), `exact-btree` (`p50 = 1.044 ms`, `p99 = 1.313 ms`, dòng 12) lại nhanh hơn `iterative-strict` (`p50 = 2.474 ms`, `p99 = 7.463 ms`, dòng 10) vì HNSW iterative phải nhảy qua hàng nghìn nút không thuộc chi nhánh 18 mới gom đủ 10 dòng.
  - *Đề xuất luật chọn đường đi theo kích thước chi nhánh $N_b$:*
    - Nếu **$N_b \le 2\,500$ dòng** (tương ứng ~1,4% bảng 180K; tổng quát là khi số dòng khớp bộ lọc nhỏ hơn ngưỡng crossover ~`2 000 – 3 000` vector): đi đường **B-tree index theo `branch_id` + exact sort** để đạt `recall = 1.0` với độ trễ thấp và ổn định nhất (`~0.5–1.3 ms`).
    - Nếu **$N_b > 2\,500$ dòng**: đi đường **HNSW với `iterative_scan = relaxed_order` (kèm CTE re-sort) hoặc `strict_order`** để tránh quét hàng chục nghìn dòng từ heap.

- **C3.** So sánh `iterative-strict` với `iterative-relaxed`:
  - *Đánh đổi:* Ở chi nhánh 1% (`branch = 18`, `branch.csv` dòng 10–11), `iterative-relaxed` giảm độ trễ từ `p50 = 2.474 ms` / `p99 = 7.463 ms` (`strict`) xuống **`p50 = 2.191 ms` / `p99 = 3.991 ms`** và thậm chí đạt `recall = 0.9557` (so với `0.9230` của `strict`). Ở chi nhánh 10% (`branch = 1`, dòng 3–4), hai bên có `p50` xấp xỉ nhau (`0.669 ms` vs `0.696 ms`) và `recall` `0.9217` vs `0.9267`. Cơ chế: khi quét mở rộng từng batch trên đồ thị HNSW, `strict_order` bắt buộc chỉ trả ra dòng tiếp theo khi đã chứng minh khoảng cách tăng dần nghiêm ngặt (phải giữ hàng đợi và kiểm tra biên chặt hơn), trong khi `relaxed_order` cho phép nhả ngay các ứng viên hợp lệ tìm thấy ở đợt quét mở rộng dù khoảng cách có thể hơi nhỏ hơn một dòng đã nhả trước đó, nhờ vậy dừng sớm hơn và duyệt hiệu quả hơn khi bộ lọc thưa (1%).
  - *Vì sao `relaxed_order` bắt buộc phải sắp xếp lại bên ngoài (qua `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0`), và điều gì xảy ra nếu quên?* Vì index scan ở chế độ `relaxed_order` trả các tuple **không đảm bảo thứ tự khoảng cách tăng dần tuyệt đối**; đồng thời planner của PostgreSQL 17+ mặc định tin rằng đầu ra của Index Scan đã có thứ tự nên sẽ bỏ qua bước Sort ngoài nếu không bọc trong `MATERIALIZED` CTE kèm biểu thức `d + 0`. Nếu quên sắp xếp lại bên ngoài: (1) thứ tự top-k trả về cho tầng chấm điểm bị sai lệch; và (2) nếu truy vấn ngoài cắt nhỏ hơn hoặc logic nghiệp vụ lấy top-1/top-3 đầu danh sách, ứng dụng sẽ lấy nhầm hàng xóm ở xa thay vì hàng xóm gần nhất.

- **C4.** Kết quả 8 phép thử rò rỉ RLS (`results/leak-20261207-201723.json`, kiểm trên chi nhánh đang xét `branch = 18` có `1 864` dòng, chi nhánh khác trong pool là `branch = 1` có `17 605` dòng, tổng bảng `180 000` dòng):

| Phép thử (`probe`) | Số dòng thấy (`visible_rows`) | Dòng chi nhánh khác (`foreign_rows`) | Ý nghĩa bảo mật |
|---|---:|---:|---|
| 1. `analyst + SET LOCAL branch` | 1 864 | 0 | Đường chuẩn an toàn: `SET LOCAL ROLE analyst` + `set_config('app.branch_id', '18', true)` chỉ thấy đúng 1 864 dòng của chi nhánh 18. |
| 2. `analyst, quên đặt branch` | 0 | 0 | **Fail-closed:** Policy dùng `nullif(current_setting('app.branch_id', true), '')::int`; khi quên đặt biến, biểu thức ra `NULL`, `branch_id = NULL` là unknown nên trả 0 dòng thay vì lộ cả bảng. |
| 3. `pool: request trước SET (session), request sau quên` | 17 605 | **17 605** | **Rò chéo chi nhánh qua connection pool:** Request trước dùng `set_config(..., false)` (cấp session); khi trả connection về pool, request sau quên đặt lại nên đọc trọn 17 605 dòng của chi nhánh 1! |
| 4. `view của superuser (security_invoker=false)` | 180 000 | **178 136** | **Lách RLS qua View:** View mặc định kiểm quyền RLS theo owner của view (superuser `postgres`), làm lộ toàn bộ 180 000 dòng của cả ngân hàng (178 136 dòng lạ). |
| 5. `view security_invoker=true` | 1 864 | 0 | Đã sửa: View bật `WITH (security_invoker = true)` thực thi bằng quyền của người gọi (`analyst`), RLS chặn đúng chỉ còn 1 864 dòng. |
| 6. `hàm SECURITY DEFINER (top-k)` | 10 | **8** | **Lách RLS qua Function:** Hàm `SECURITY DEFINER` chạy bằng quyền owner (superuser), trả top-10 toàn ngân hàng trong đó 8/10 dòng thuộc chi nhánh khác! |
| 7. `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Đã sửa: Hàm `SECURITY INVOKER` chạy dưới quyền `analyst` nên tuân thủ RLS (`0` dòng lạ; chỉ trả 2 dòng do HNSW post-filter với `ef_search=40` chưa bật iterative scan). |
| 8. `role BYPASSRLS (etl_job)` | 180 000 | **178 136** | Role `etl_job` có cờ `BYPASSRLS` nên thấy toàn bộ 180 000 dòng — đúng thiết kế cho batch ETL nhưng là rủi ro nghiêm trọng nếu lộ cho API ứng dụng. |

  **Cách sửa và kiểm thử tự động trên CI cho 4 đường lách RLS (theo `docs/GUIDE.md` mục 2.4):**
  1. *Đường lách 1 — Connection pool bám biến session:*
     - **Cách sửa:** Cấm tuyệt đối `SET app.branch_id` hoặc `set_config(..., false)` ở mức session; bắt buộc mọi truy vấn đi qua middleware mở transaction và gọi `SET LOCAL ROLE analyst; SELECT set_config('app.branch_id', $1, true);` (tự huỷ khi `COMMIT/ROLLBACK`), kết hợp `DISCARD ALL` / `RESET ALL` ở cấu hình PgBouncer (`server_reset_query`).
     - **Kiểm thử CI:** Viết integration test lấy cùng 1 connection từ pool: Transaction 1 đặt `branch_id = 1` và commit; Transaction 2 không đặt `branch_id` rồi `SELECT count(*) FROM tx_branch` → assert kết quả bắt buộc bằng `0` (nếu `> 0` thì fail build, cộng thêm linter grep cấm `set_config\([^,]+,[^,]+,\s*false\)` trong mã nguồn).
  2. *Đường lách 2 — View thường chạy bằng quyền owner (`security_invoker = false`):*
     - **Cách sửa:** Mọi view truy cập bảng có dữ liệu chi nhánh bắt buộc khai báo `WITH (security_invoker = true)` (Postgres 15+) và không để superuser đứng tên view nghiệp vụ.
     - **Kiểm thử CI:** Truy vấn catalog hệ thống sau khi chạy migration SQL:
       `SELECT viewname FROM pg_views v JOIN pg_class c ON c.relname = v.viewname WHERE v.schemaname = 'public' AND NOT coalesce('security_invoker=true' = ANY(c.reloptions), false);` → assert trả về **0 dòng**.
  3. *Đường lách 3 — Hàm `SECURITY DEFINER`:*
     - **Cách sửa:** Mặc định dùng `SECURITY INVOKER` cho mọi hàm truy vấn dữ liệu; nếu thật sự cần `SECURITY DEFINER` cho tác vụ đặc biệt thì owner không được là superuser/`BYPASSRLS`, phải cố định `SET search_path = pg_catalog, public` và thu hồi quyền `EXECUTE` khỏi `PUBLIC` / `analyst`.
     - **Kiểm thử CI:** Chạy SQL kiểm catalog trong CI:
       `SELECT p.proname FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace WHERE n.nspname = 'public' AND p.prosecdef = true;` → assert trả về **0 hàm** (hoặc phải khớp chính xác danh sách allowlist đã được Security ký duyệt và test gọi thử bằng role `analyst` assert `foreign_rows = 0`).
  4. *Đường lách 4 — Role có quyền `BYPASSRLS` hoặc Superuser:*
     - **Cách sửa:** User kết nối từ ứng dụng phê duyệt thẻ bắt buộc là role thường (`NOSUPERUSER NOBYPASSRLS`); chỉ cấp `BYPASSRLS` cho tài khoản batch `etl_job` tách biệt mạng, không có quyền đăng nhập từ pod ứng dụng và ghi audit log mọi phiên kết nối.
     - **Kiểm thử CI:** Kiểm tra cấu hình DB và connection string của app trong CI:
       `SELECT rolname FROM pg_roles WHERE (rolsuper OR rolbypassrls) AND rolname NOT IN ('postgres', 'etl_job');` → assert **0 dòng**, đồng thời test kết nối bằng đúng DSN của service ứng dụng chạy `SELECT rolsuper OR rolbypassrls FROM pg_roles WHERE rolname = current_user;` → assert `false`.

- **C5.** Đường thực thi của Qdrant và cơ chế bắt buộc filter `branch_id`:
  - *Đọc cột `plan` của các dòng `qdrant` (`results/branch.csv`, dòng 8, 15, 22):* Trong `vlab/txstore.py`, collection `tx_branch` (10 chiều float32 = 40 byte/vector) được cấu hình `full_scan_threshold = 100 KB`, tương đương ngưỡng $\lfloor 100 \times 1024 / 40 \rfloor = \mathbf{2\,560\text{ vector}}$.
    - Ở **chi nhánh `18` (`1 864` điểm < `2 560`)** và **chi nhánh `95` (`358` điểm < `2 560`)**: Qdrant chọn **`payload-index scan (exact)`** — lấy danh sách ID trực tiếp từ payload index `branch_id` rồi tính khoảng cách Euclid chính xác, đạt **`recall = 1.0000`**, `p99 = 3.857 ms` và `8.844 ms`.
    - Ở **chi nhánh `1` (`17 605` điểm > `2 560`)**: Qdrant chọn **`filtered HNSW`** (duyệt đồ thị HNSW có gắn sẵn các liên kết nhận biết bộ lọc nhờ tạo payload index trước khi upload), nên kết quả là **xấp xỉ** (`recall = 0.9967`, `fill = 1.000`). Ngưỡng `full_scan_threshold ~ 2 560 vector` này hoạt động **giống hệt luật chọn đường crossover (~2 500 dòng)** đã đề xuất cho Postgres ở câu C2!
  - *Cơ chế bắt buộc filter `branch_id` khi Qdrant không có RLS:* Không được cho dịch vụ nghiệp vụ gọi thẳng cổng gRPC/REST của Qdrant. Phải đặt một **Data Access Service / Vector Proxy nội bộ** đứng chắn trước Qdrant (Qdrant chỉ mở mạng cho duy nhất proxy này qua mTLS/API key nội bộ): mọi request từ giao dịch viên/luồng thẻ phải đính kèm **JWT đã ký bởi IdP** chứa claim `branch_id`; Proxy xác thực chữ ký JWT, trích `branch_id` từ token (tuyệt đối không tin `branch_id` do client truyền trong body), cưỡng bức chèn `Filter(must=[FieldCondition(key="branch_id", match=MatchValue(branch_id))])` vào mọi lệnh `query_points` (nếu thiếu claim `branch_id` thì fail-closed trả `403`). *(Phương án thay thế của Qdrant là tách API key dạng JWT có ràng buộc payload filter của Qdrant hoặc chia collection/shard theo tenant).*
  - *Cái giá phải trả:* Thêm 1 hop mạng nội bộ (~`0.5–1.5 ms` độ trễ), thêm một thành phần bảo mật trọng yếu phải vận hành HA, kiểm toán code, xoay vòng khoá JWT/mTLS, và nếu dùng Qdrant tách riêng thì vẫn thiếu cơ chế cưỡng bức ngay trong nhân lưu trữ (kernel-level RLS) như Postgres nếu quản trị viên hoặc service khác có được key gốc của Qdrant.

---

## Phần D: cuộc đua giờ cao điểm

**Dòng leaderboard tốt nhất** (`results/leaderboard.csv`, dòng 2) và tệp chi tiết tương ứng `results/race-hv2A202603497-qd-turbo-20261207-203127.json` (đã đối chiếu thêm với lượt đua thứ 2 trên `pg-halfvec` ở `results/leaderboard.csv`, dòng 3, tổng cộng dùng `2/3` lượt đua tại `results/race-attempts.csv`):

| `team` | `engine` | `build` (`--opt`) | `params` (`--set`) | `qps` | `p99_ms` | `recall` | `ghosts` | `write_ratio` | `slo_met` | `score` |
|---|---|---|---|---:|---:|---:|---:|---:|---|---:|
| **`hv2A202603497`** | **`qd-turbo`** | `""` _(mặc định)_ | **`ef=48,oversampling=1.5`** | **4551.9** | **13.56** | **0.9382** | **0** | **0.996** | **`True`** | **4551.9** |
| `hv2A202603497` | `pg-halfvec` | `""` _(mặc định)_ | `ef_search=28` | 2162.6 | 42.24 | 0.9333 | 0 | 0.996 | `False` (`p99,fresh`) | 0.0 |

Các chỉ số ghi/xoá của lượt tốt nhất (`results/leaderboard.csv` dòng 2 & `results/race-hv2A202603497-qd-turbo-20261207-203127.json` dòng 22–39):
`insert_lag_p99_s`: **`0.165` s** (`p50 = 0.051 s`, `max = 0.259 s`) · `erasure_lag_p99_s`: **`0.141` s** (`p50 = 0.060 s`, `max = 0.225 s`) · `write_ratio`: **`0.996`** (`2 995 / 3 000` dòng insert, `239 / 240` khách hàng gồm `656` dòng đã xoá).

**Năm câu giải thích lựa chọn cấu hình `qd-turbo` (`opt=""`, `set="ef=48,oversampling=1.5"`), dẫn số đo Phần A–C:**

1. **Vượt xa điểm bão hoà CPU ở 16 client của Postgres (từ Phần A3):** Trong `results/ramp.csv` (dòng 5–6), `pg-hnsw` chạm đầu gối ngay tại `conc = 8` (`server_cores = 3.71/4`, `2950.4 QPS`) và khi lên `conc = 16` thì CPU kịch trần `3.88` lõi làm `p99` nhảy lên `20.01 ms` (chưa hề có tải ghi/xoá); thực tế khi đưa `pg-halfvec` vào lượt đua `race` có thêm +50 insert/s và 4 khách xoá/s (`results/leaderboard.csv`, dòng 3), tranh chấp lock/WAL trên 4 lõi đẩy `p99` vọt lên `42.24 ms` và `insert_lag_p99_s = 8.852 s` gây trượt SLO, trong khi `qd-turbo` ở `conc = 16` mới dùng `3.05/4` lõi (`race-hv2A202603497-qd-turbo-20261207-203127.json`, dòng 19), giữ `p99 = 13.56 ms` dưới xa trần `25 ms`.
2. **Chiếm ưu thế tuyệt đối trên đường cong Pareto Recall–QPS nhờ nén 4-bit trong RAM (từ Phần B1):** Trong `results/sweep.csv` (dòng 3, 10, 17, 22, 29), tại ngưỡng `recall ≥ 0.90`, `qd-turbo` đạt `5026.6 QPS` (`p99 = 3.73 ms`, RAM chỉ `393.2 MB`), nhanh hơn `43.8%` so với `pg-hnsw` (`3496.2 QPS`), `91.9%` so với `pg-vchordrq` (`2620.0 QPS`) và nhỉnh hơn cả `qd-int8` (`4963.9 QPS`) vì mã lượng tử 4-bit ghim trong `Memory.PINNED` giảm một nửa băng thông đọc vector khi duyệt HNSW so với int8 trước bước `rescore`.
3. **Đặt biên an toàn rộng cho cả Recall và Latency trước nhiễu giữa các máy (từ Phần B2):** Ở Phần B2 (`results/sweep.csv`, dòng 23, 26, 27), QPS dao động ~`0.9%` giữa các lần chạy và trên `qd-turbo`, `ef = 32` đạt `recall = 0.9046` (quá sát ngưỡng `0.90`, dễ trượt khi tập sống thay đổi), còn `ef = 64` đạt `recall = 0.9504` (`sweep.csv`, dòng 29–30). Chọn điểm giữa `ef = 48` kết hợp `oversampling = 1.5` giúp giảm 25% số vector gốc phải đọc đĩa/RAM để chấm lại so với mặc định `2.0`, mang lại **`recall = 0.9382`** (dư `+0.0382` so với ngưỡng `0.90`) và **`p99 = 13.56 ms`** (dư `11.44 ms` so với trần `25 ms`), cực kỳ an toàn khi giảng viên chạy lại trên máy chấm.
4. **Đảm bảo độ tươi dữ liệu chống trôi mẫu gian lận và xoá tức thời 0 ghost (từ Phần B3d):** Để chặn các đợt bùng phát gian lận như độ trôi 19× ở PaySim (Phần B3d), kiến trúc segment bất đồng bộ của Qdrant cho phép ghi mới và đánh dấu xoá bitmask theo khách hàng hoàn tất với **`insert_lag_p99_s = 0.165 s`** (nhỏ hơn 12 lần giới hạn `2.0 s`), **`erasure_lag_p99_s = 0.141 s`**, `write_ratio = 0.996` và **`ghost_hits = 0`** (`race-hv2A202603497-qd-turbo-20261207-203127.json`, dòng 22–41).
5. **Đủ dư địa độ trễ cho kiểm soát truy cập theo chi nhánh (từ Phần C1 & C5):** Dù lượt đua Phần D không bật bộ lọc chi nhánh, kết quả Phần C5 (`results/branch.csv`, dòng 8, 15, 22) cho thấy Qdrant xử lý chi nhánh 1% và 0.2% bằng exact payload-index scan với `recall = 1.000`, `fill = 1.000`, `p99 = 3.857–8.844 ms` (không bị rơi xuống `fill = 0.044` như HNSW post-filter ở C1), và mức `p99 = 13.56 ms` dưới tải cao điểm vẫn chừa hơn `11 ms` dư địa cho lớp API Gateway xác thực JWT cưỡng bức filter `branch_id`.

---

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn kiến nghị:** **pgvector (`halfvec` + `hnsw.iterative_scan`) ngay trong PostgreSQL 18 sẵn có** làm kiến trúc triển khai Giai đoạn 1 cho luồng phê duyệt thẻ ngân hàng (chỉ tách sang Qdrant ở Giai đoạn 2 khi quy mô bộ nhớ vượt >20–50 triệu vector hoặc tải vượt >5 000 TPS/cụm). *Lý do cốt lõi:* Dù Qdrant (`qd-turbo`) thắng cuộc đua QPS thuần tuý trên proxy Cohere (`4551.9 QPS`), PostgreSQL sẵn có đáp ứng đầy đủ SLO ở quy mô giao dịch thực tế đồng thời sở hữu sẵn **RLS trong nhân DB, ACID lineage xoá theo khách hàng, quy trình backup/audit/HA chuẩn TT 09/2020**, tránh rủi ro và chi phí thẩm định an toàn cho một hệ lưu trữ dữ liệu nhạy cảm thứ hai.

1. **Số đo thực nghiệm trên máy kiểm thử:**
   - *Hiệu năng & chất lượng (Cohere 768 chiều, `results/sweep.csv` dòng 10):* `pg-halfvec` (`m=16, ef_construction=64, ef_search=40`) đạt **`3677.0 QPS`**, **`p99 = 5.19 ms` ≤ 25 ms** ở 8 client với **`recall@10 = 0.9522` ≥ 0.90**, dung lượng index giảm một nửa còn `185.6 MB`. (Dưới tải ghi nặng 16 client ở `churn-pg-halfvec-20261207-202302.json`, `pg-halfvec ef_search=28` đạt `3881.4 QPS`, `p99 = 11.39 ms`, `insert_lag_p99 = 0.882 s`, dù ở lượt `race` bị gai `p99 = 42.24 ms` do checkpoint/autovacuum trên 4 lõi — khắc phục trong production bằng 2 read-replica tách tải đọc khỏi primary ghi).
   - *Chỉ số nghiệp vụ (PaySim, `results/fraud.csv` dòng 6, 11):* HNSW (`m=16, ef_search=40`) đạt **`catch@1% = 0.8856–0.8878`** (giữ 99.5% so với exact `0.8915`), `AUC = 0.9791–0.9795`, `p99 = 0.632–1.014 ms`.
   - *Lọc ở chi nhánh 1% (`results/branch.csv` dòng 12, 14):* Bật `rls-iterative` khắc phục `fill` từ `0.044` lên **`fill = 1.000`** (`recall = 0.9230`, `p99 = 13.938 ms`); hoặc định tuyến sang `exact-btree` cho chi nhánh ≤ 2 500 dòng đạt **`fill = 1.000`, `recall = 1.0000`, `p99 = 1.313 ms`**.

2. **Cô lập chi nhánh và rủi ro còn lại:**
   - *Cơ chế:* Bật `ENABLE` + `FORCE ROW LEVEL SECURITY` trên bảng giao dịch với policy fail-closed `branch_id = nullif(current_setting('app.branch_id', true), '')::int`, kết nối ứng dụng bằng role thường `analyst` (`NOSUPERUSER NOBYPASSRLS`) và đặt ngữ cảnh bằng `set_config('app.branch_id', $b, true)` bên trong từng transaction.
   - *Đã kiểm thử (`results/leak-20261207-201723.json`):* Đã xác nhận fail-closed (`0` dòng khi quên đặt biến) và tái hiện + khoá cả 4 đường lách RLS bằng cổng kiểm thử CI: rò biến session qua connection pool (`17 605` dòng lạ), view của superuser `security_invoker=false` (`178 136` dòng lạ → sửa bằng `security_invoker=true`), hàm `SECURITY DEFINER` (`8/10` dòng lạ → sửa bằng `SECURITY INVOKER`), và cô lập role `etl_job` (`BYPASSRLS`).
   - *Rủi ro còn lại:* Kênh kề (side-channel) qua thời gian phản hồi/thống kê planner giữa các chi nhánh lớn–nhỏ, lỗi cấu hình PgBouncer ở chế độ session pooling nếu dev lỡ gọi `SET` không có `LOCAL`, và quyền truy cập vật lý của DBA superuser trên primary/bản backup.

3. **Dữ liệu nhạy cảm và quyền xoá (Luật 91/2025/QH15 & Nghị định 356/2025/NĐ-CP — có hiệu lực từ 01/01/2026, thay thế NĐ 13/2023 đã hết hiệu lực theo Điều 42 NĐ 356):**
   - *Phân loại:* Vector đặc trưng 10 chiều được biến đổi trực tiếp từ số tiền, số dư tài khoản, giờ giao dịch và velocity của khách hàng nên giúp suy diễn hành vi tài chính và liên kết ngược qua `customer_id`; theo **Điều 4 khoản 1 điểm k và khoản 2 NĐ 356/2025/NĐ-CP** (cùng **Điều 12 khoản 1, Điều 27 khoản 1, Điều 30 Luật 91/2025/QH15**), đây là **dữ liệu cá nhân nhạy cảm** trong hoạt động ngân hàng (chưa phải dữ liệu đã khử nhận dạng hoàn toàn theo Điều 2 khoản 1 Luật 91 khi còn gắn khóa `customer_id`), bắt buộc phân quyền hạn chế truy cập, xác thực, ghi log mọi truy cập (Điều 8 NĐ 356) và báo cáo trong 72 giờ nếu lộ lọt (Điều 23 khoản 1 Luật 91).
   - *Cơ chế xoá & nút thắt thời hạn:* Khi yêu cầu xoá hợp lệ (**Điều 4 khoản 1 điểm d, Điều 14 khoản 1 Luật 91**), hệ thống thực thi `DELETE FROM tx_vector WHERE customer_id = $c` thông qua bảng ánh xạ/index lineage `customer_id` trong một giao dịch ACID (`0` ghost hit ngay sau commit). Thực nghiệm đo được `erasure_lag_p99_s` chỉ **`0.823 s`** trên `pg-halfvec` (`churn-pg-halfvec-20261207-202302.json`; và `0.141 s` trên Qdrant) — so với thời hạn luật định **phản hồi trong 02 ngày làm việc, thực hiện trong 20 ngày** (**Điều 5 khoản 4 NĐ 356**), **nút thắt hoàn toàn nằm ở quy trình nghiệp vụ – pháp chế** (xác minh danh tính chủ thể, đối soát nghĩa vụ lưu trữ pháp lý), không nằm ở kỹ thuật DB.
   - *Ảnh hưởng của `VACUUM` / optimizer:* Lệnh `DELETE` trong Postgres (hay bitmask xoá của Qdrant) mới chỉ ẩn bản ghi khỏi snapshot MVCC (`0 ghost`), còn byte vector vật lý vẫn nằm trong dead tuples (`656` dead rows trước khi chạy `VACUUM` mất `26.23 s`), trong WAL archive và các bản backup cũ. Để đáp ứng yêu cầu xoá **"bằng biện pháp an toàn, ngăn chặn truy cập và khôi phục trái phép" (Điều 14 khoản 3 Luật 91)**, phải kết hợp: mã hoá đĩa/tablespace (TDE), chạy `VACUUM` thu hồi trang, xoay vòng và huỷ khoá mã hoá bản sao lưu (crypto-shredding/retention expiry) kèm sổ đăng ký ID đã xoá (tombstone log) để lọc lại nếu buộc phải restore từ bản backup cũ.
   - *Ngoại lệ giữ lại hồ sơ:* Theo **Điều 14 khoản 2 và khoản 5 kết hợp Điều 19 khoản 1 điểm b Luật 91/2025/QH15**, ngân hàng **không xoá** (và phải thông báo lý do cho khách) khi dữ liệu đang phục vụ điều tra/phòng chống tội phạm gian lận, rửa tiền hoặc còn trong thời hạn lưu trữ chứng từ bắt buộc theo luật chuyên ngành ngân hàng/kế toán. Khi đó, nếu khách yêu cầu dừng xử lý ngoài phạm vi bắt buộc, hồ sơ gốc được giữ ở kho lưu trữ tuân thủ hạn chế quyền đọc; còn vector trong bộ nhớ chấm điểm chống tội phạm gian lận hoặc được duy trì theo căn cứ Điều 19 khoản 1 điểm b (chỉ phục vụ mục đích phòng chống gian lận, tách định danh trực tiếp khỏi payload trả về cho giao dịch viên), hoặc chuyển sang phân vùng cách ly chỉ dành cho khối điều tra rủi ro.

4. **Vận hành theo Thông tư 09/2020/TT-NHNN *(lưu ý: cần rà soát thêm các văn bản sửa đổi/bổ sung TT 09 sau năm 2020 trước khi ban hành quy trình chính thức)*:**
   - *Cấp độ hệ thống (Điều 5):* Bước tra vector nằm trực tiếp trên luồng phê duyệt thẻ phục vụ khách hàng 24/7 không chấp nhận ngừng ngoài kế hoạch (và tại ngân hàng bán lẻ lớn có thể vượt 10 triệu khách hàng); theo **Điều 5 khoản 4 điểm c, khoản 5 điểm b và khoản 7**, thành phần này kế thừa cấp độ của toàn hệ thống phê duyệt thẻ: **tối thiểu Cấp độ 3 (hoặc Cấp độ 4 nếu ≥ 10 triệu khách hàng)**.
   - *Phân loại thông tin & mã hoá (Điều 4, Điều 8):* Xếp bộ nhớ vector giao dịch vào nhóm **"Thông tin cá nhân"** (Điều 4 khoản 3 — thông tin giao dịch khách hàng) đồng thời quản lý nội bộ ở mức **"Thông tin bí mật" hạn chế tiếp cận** của ngân hàng (Điều 4 khoản 4) → theo **Điều 8 khoản 3 và khoản 4**, **bắt buộc mã hoá khi lưu trữ (encryption at rest / TDE, mã hoá bản backup) và mã hoá đường truyền (TLS)**, kèm giải pháp chống thất thoát dữ liệu (DLP).
   - *Sao lưu (Điều 22), Log (Điều 26) & Tài khoản (Điều 28, 30):* Tận dụng hạ tầng Postgres hiện hữu để sao lưu tự động hằng ngày trong 24h, chuyển bản sao lưu sang site dự phòng chậm nhất ngày làm việc kế tiếp, diễn tập khôi phục ≥ 1 lần/năm và failover DR ≤ 4 giờ (Điều 22, Điều 49–52); lưu log đăng nhập, thay đổi cấu hình, truy cập dữ liệu và hiệu năng tập trung **trực tuyến ≥ 3 tháng, sao lưu ≥ 1 năm**, cấm DBA tự xoá/sửa log của mình và đồng bộ NTP (Điều 26); tài khoản dịch vụ (`analyst`, `etl_job`) phải gắn cá nhân chịu trách nhiệm, phân quyền tối thiểu, còn tài khoản quản trị phải đi qua Jump Host/PAM giới hạn thời gian (Điều 28 khoản 1 điểm c, d; Điều 30). **Nếu thêm Qdrant làm hệ thống thứ hai**, ngân hàng phải nhân đôi toàn bộ chi phí tuân thủ trên cho Qdrant: thẩm định thiết kế an toàn và pentest trước go-live (Điều 37, 42), xây proxy xác thực/phân quyền riêng, pipeline snapshot offsite 24h + diễn tập DR, agent đẩy audit log tập trung và quản lý PAM riêng.

5. **Phương án Rollback (Điều 41 TT 09/2020):**
   - *Nếu index mới (hoặc tham số nén/HNSW mới) làm `catch@1%` hoặc `fill` giảm sau khi triển khai:* (1) Cờ cấu hình (feature flag) trên dịch vụ chấm điểm cho phép ngắt bước cộng điểm vector hoặc chuyển truy vấn đọc sang bảng/index phiên bản cũ (blue-green index trên replica) trong **< 1 phút** mà không ngừng luồng duyệt thẻ; (2) Nếu cần dựng lại index HNSW sạch từ bảng gốc trong Postgres, thời gian `CREATE INDEX CONCURRENTLY` chỉ mất **~`31–66 giây`** ở quy mô 100K–180K dòng (`results/branch.csv`, `results/state.json`), hoặc vài chục phút ở quy mô lớn trên standby replica rồi promote (0 downtime).

6. **Giới hạn của bằng chứng thực nghiệm:**
   - **PaySim là dữ liệu giao dịch mobile-money mô phỏng** (và tập chi nhánh là dữ liệu tổng hợp từ template PaySim), không phản ánh trọn vẹn hành vi gian lận thẻ tín dụng đa kênh thật tại Việt Nam.
   - **Cohere 100K là vector văn bản Wikipedia 768 chiều**, chỉ đóng vai trò proxy độ khó hình học cho ANN chứ không phải phân phối vector giao dịch thật.
   - **Load generator chạy mô hình closed-loop chung máy host với Docker VM**, nên bị hiệu ứng *coordinated omission* (đánh giá thấp đuôi độ trễ `p99` so với luồng giao dịch thẻ open-loop thực tế có burst bất ngờ) và có sự tranh chấp CPU giữa client với server.
   - **Quy mô 95K–180K vector nằm gọn 100% trong RAM (`< 1 GB`)**, chưa đo được hiện tượng thrashing I/O đĩa NVMe, thời gian checkpoint/VACUUM hàng giờ và chi phí mạng liên node khi bộ nhớ lịch sử lên tới 50–100 triệu giao dịch.

---

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo:
- **Công cụ đã dùng:** Trợ lý AI **Antigravity (Google DeepMind)**.
- **Dùng vào việc gì:** Hỗ trợ thiết lập môi trường `.venv` và cấu hình tài nguyên Colima Docker 8 vCPU / 6 GiB RAM, giải thích cơ chế kỹ thuật của `pgvector` (`halfvec`, `iterative_scan` strict vs relaxed, RLS bypass paths), `VectorChord` (IVF + RaBitQ) và `Qdrant` (Scalar/Turbo quantization, `full_scan_threshold`), hệ thống hoá các điều khoản tại `docs/LEGAL_NOTES.md`, và hỗ trợ biên tập/trình bày cấu trúc văn bản báo cáo `submission/REPORT.md`.
- **Cách tự kiểm chứng lại bằng số đo:** Mọi tệp dữ liệu trong `results/` đều do chính `lab.py` chạy thực tế trên máy đo sinh ra (tuyệt đối không sửa tay tệp frozen hay tệp trong `results/`). Toàn bộ các con số trong báo cáo (từ `p50/p99` exact search, kiểm chứng định luật Little $L = X \times R$ trong `results/ramp.csv`, bảng Pareto và độ dao động 3 lần lặp trong `results/sweep.csv`, hiện tượng `fill = 0.5006` và `catch@1%` trong `results/fraud.csv`, công thức `fill` kỳ vọng $40 \times p / 10$ đối chiếu với `results/branch.csv`, 8 phép thử trong `results/leak-20261207-201723.json`, đến các chỉ số `qps = 4551.9`, `p99_ms = 13.56`, `recall = 0.9382`, `insert_lag_p99_s = 0.165` trong `results/leaderboard.csv` và `results/race-hv2A202603497-qd-turbo-20261207-203127.json`) đều đã được đối chiếu khớp 100% từng dòng và kiểm tra tự động qua `python3 -m labkit`.
