# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Thanh Tùng
Mã sinh viên: 2A202603807

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Cấu hình B (Haiku: $0.0005/call) rẻ hơn A (Sonnet: $0.0100/call) đúng 20 lần nếu tính per call, nhưng lại đắt hơn 3.93 lần per resolved ticket ($0.6486 so với $0.1652). Phần lớn chi phí của B đến từ human escalation: 30 ticket phải đẩy sang người tốn $45.00 trên tổng $45.40 (chiếm 99.1%).
2. Đặt H là chi phí mỗi lần escalate. Ta có `(3.2 + 8H) / 92 = (0.4 + 30H) / 70`, giải ra `H ≈ $0.0851/ticket`. Chỉ khi chi phí escalation thấp hơn mức này thì Haiku mới rẻ hơn Sonnet.
3. Đo theo "requests served" hay "per token" bỏ qua tỉ lệ giải quyết được việc, số lần retry và chi phí đẩy sang người. Model rẻ hơn nhiều per token nhưng hay sai lại làm tổng chi phí trên mỗi ticket xử lý xong tăng vọt.

## Bài 2 · Visibility & attribution

1. Theo `showback.md` (tổng spend prod $0.3237), `acme` là tenant tốn nhất với $0.1320 (40.8%), kế đến là `lawfirm` $0.1160 (35.8%) và `startup_x` $0.0487 (15.1%). Tuy nhiên nhóm `(untagged)` chiếm $0.0270 (8.3%, còn tỉ lệ spend thiếu tag bắt buộc là 5.8%) — lớn hơn khoảng cách giữa `acme` và `lawfirm` ($0.0160), nên nếu phần chưa gắn tag đó thuộc về `lawfirm` thì thứ hạng top 1 sẽ đổi ngược.
2. Cho gateway tự suy diễn `tenant`, `env`, `feature` mặc định từ API key/JWT thay vì chờ client truyền tay. Rollout làm 2 bước: chạy warn + tự điền tag mặc định trước 1–2 tuần, khi tỉ lệ thiếu tag về 0% mới bật chặn (HTTP 400) ở staging rồi tới prod.
3. Nên bắt đầu bằng showback vì dữ liệu vẫn còn gần 6–8% untagged và các đội cần thời gian làm quen số liệu trước khi bị trừ ngân sách thật. Rủi ro là vì chưa đánh thẳng vào tiền của team nên họ dễ xem xong rồi bỏ qua, không chủ động tối ưu.

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate 90%, ngưỡng được chọn là `0.6` (resolution 90.5%, escalate 17.4%, cost $0.00199/resolved). So với baseline 100% Sonnet ($0.00819/resolved, resolution 98.3%), ngưỡng này tiết kiệm được 75.7% cost per resolved ticket.
2. Khi đặt `human_cost_usd = 1.5`, ngưỡng tối ưu nhảy lên `1.0` ($0.03454/resolved) và thực tế gọi thẳng Sonnet ($0.03413/resolved) rẻ hơn mọi ngưỡng cascade (ở ngưỡng 0.6 cost tăng lên $0.15945). Lý do là mỗi ticket bị Haiku làm sai mất $1.50 tiền escalation, lớn hơn rất nhiều so với vài phần nghìn đô tiết kiệm được từ model nhỏ.
3. Ở ngưỡng `1.0`, cascade tốn $0.00860/resolved, đắt hơn gọi thẳng Sonnet ($0.00819/resolved) khoảng 5%. Vì 100% ticket đều bị escalate nên request nào cũng phải trả cả hai lần call (Haiku trước rồi mới tới Sonnet).
4. Trước khi lên production cần kiểm thêm độ chuẩn (calibration) của confidence score trên dữ liệu thật, p95 latency/TTFT (vì ticket escalate phải chờ 2 lần gọi nối tiếp), và chạy shadow/canary để đo chi phí lỗi thực tế theo từng nhóm ticket.

## Bài 4 · Prompt caching

1. Trên Sonnet 5.5, hit rate hoà vốn với TTL 5 phút là 20.8%, còn TTL 1 giờ là 51.3%. Nên trả thêm cho TTL 1 giờ khi traffic thưa hơn mức 5 phút/request (như phiên chat dài hoặc job nền) khiến cache 5 phút cứ hết hạn liên tục, còn TTL 1 giờ giữ được hit rate vượt xa 51.3%.
2. Prefix cache so khớp từng token tính từ đầu prompt. Đưa order ID lên đầu làm mỗi đơn hàng mới khác ngay từ đoạn đầu (`shared_prefix_tokens = 0`), nên trên tập thử chỉ đạt 2 hit / 8 miss (so với 9 hit / 1 miss khi để prefix ổn định trước); ra production hit rate gần như về 0 nhưng vẫn phải trả write premium 1.25×–2× cho mỗi lần miss.
3. Sau khi cache ở hit rate 80%, cost giảm từ $0.02140 còn $0.01004/request ($30,120/tháng thay vì $64,200/tháng), lúc này riêng output ($0.00500/request) đã chiếm gần một nửa (49.8%) tổng cost. Đòn bẩy tiếp theo là tối ưu output: yêu cầu trả lời gọn hơn, đẩy tác vụ dễ sang model nhỏ (cascade) hoặc dùng Batch API giảm 50% cho việc không cần realtime.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng `0.85`, có 8 hits thì tới 7 là false hits (false-hit rate 88%). Nếu gặp false hit, khách hàng sẽ nhận nhầm trạng thái đơn hàng, số điện thoại hoặc mã giảm giá của người khác — vừa sai nghiệp vụ vừa có nguy cơ lộ thông tin cá nhân.
2. Tăng ngưỡng lên `0.95` làm cả `hits` lẫn `true_hits` rơi về 0, tức cache mất tác dụng hoàn toàn mà vẫn tốn chi phí embedding. Do các cặp near-miss chỉ khác vài chữ số có điểm similarity (0.826–0.930) ngang hoặc cao hơn cả paraphrase (0.509–0.924), nên chỉnh một ngưỡng duy nhất không giải quyết được.
3. Entity guard hiện tại chỉ lọc từ chứa chữ số nên sẽ bỏ sót các khác biệt bằng chữ như phủ định ("có" vs "không", "đã nhận" vs "chưa nhận"), tên sản phẩm, địa điểm, ngày tháng viết bằng chữ ("thứ Hai" vs "chủ nhật"), hoặc câu hỏi phụ thuộc ngữ cảnh tài khoản ("đơn gần nhất của tôi đâu?").
4. Với embedding thật, điểm paraphrase cao hơn nhưng near-miss thường cũng rất cao vì mô hình ngữ nghĩa ít phân biệt các chuỗi mã đơn khác nhau. Thành ra bẫy near-miss vẫn còn nguyên, thậm chí dễ làm đội vận hành chủ quan hơn nếu không kèm entity guard hay tách cache key theo user/entity.

## Bài 6 · Log sampling

1. Volume giảm 5.9× (từ 50,000 xuống 8,538 log; giữ đủ 98/98 ERROR; chi phí 1M log/ngày giảm từ $2.10 còn $0.36/ngày). Mức này thấp hơn 10–100× trên slide vì tập giả lập có khá nhiều trace bắt buộc giữ 100% (~10% tổng trace gồm WARN, ERROR, chậm >10s, cost >$1), cộng thêm 60% log thường là INFO (giữ 10%).
2. Dùng chung `bucket(trace_id)` để giữ hoặc bỏ trọn cả một trace. Nếu random riêng lẻ từng dòng log thì một trace bị cắt vụn, mất bước trước bước sau nên lúc debug không lần ra được nguyên nhân.
3. Head sampling quyết định ngay khi request mới vào, lúc chưa biết nó sẽ chạy bao lâu hay tốn bao nhiêu tiền, nên sẽ bỏ sót phần lớn các trace chậm >10s, trace cost >$1 và những trace đến bước sau mới văng lỗi.
4. Có thể giữ 1 dòng summary nhẹ (latency, tokens, cost, model, status) hoặc đẩy sang metrics thay vì lưu full DEBUG log; đồng thời sample đều theo `feature`/`tenant`, thêm cờ bật debug tạm thời theo `user_id` khi cần điều tra và đặt rate cap để không vỡ ngân sách.

## Bài 7 · Cut-validation gate

Kết quả chạy `gate.py` cho 4 ứng viên (baseline eval `0.920`):
- `cut_cascade_th06.json`: eval `0.905`, p95 latency `3900 ms`, p95 TTFT `700 ms`, cost `-76%` -> **PASS** (`exit=0`)
- `cut_haiku_only.json`: eval `0.818`, p95 latency `1900 ms`, p95 TTFT `300 ms`, cost `-94%` -> **FAIL** (`eval_below_min`, `eval_regression`, `exit=1`)
- `cut_prefix_order_id_first.json`: eval `0.920`, p95 latency `3350 ms`, p95 TTFT `560 ms`, cost `+11%` -> **FAIL** (`no_savings`, `exit=1`)
- `cut_scale_to_zero.json`: eval `0.920`, p95 latency `9400 ms`, p95 TTFT `8900 ms`, cost `-17%` -> **FAIL** (`latency_p95`, `ttft_p95`, `exit=1`)

1. Rẻ nhất là `100% Haiku 5.5` (giảm 94% cost), nhưng bị loại vì rớt cả hai điều kiện chất lượng: `eval_below_min` (`0.818 < 0.900`) và `eval_regression` (tụt 0.102 so với baseline `0.920`).
2. Có thể đặt lịch pre-warm GPU trước giờ cao điểm, còn trong khung giờ tắt GPU nếu có request lẻ thì route tạm sang hosted API trong lúc chờ GPU khởi động. Cách này vẫn giữ được phần lớn tiền tiết kiệm ban đêm mà khách không bị dính cold start 8.9s.
3. Thay đổi được làm ra để cắt cost; nếu cost không giảm (thậm chí tăng 11% như trường hợp order ID lên đầu) thì ship lên chỉ thêm độ phức tạp và rủi ro mà không có lợi ích gì, nên gate phải chặn.
4. Gắn script làm check bắt buộc trong CI/CD trước khi deploy thay đổi cấu hình router, prompt, cache hay autoscaling. Quyền override chỉ nên dành cho Tech Lead / Engineering Manager (kèm Product/FinOps owner) trong trường hợp khẩn cấp, có ghi lý do vào log và hạn xử lý rõ ràng.
