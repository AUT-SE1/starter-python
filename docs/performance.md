## ۱. الزام و شرایط آزمون

| مورد | مقدار |
|---|---|
| الزام (شناسه و متن) | `RSK-NFR-01`: زمان پاسخ ارزیابی در صدک ۹۵ کمتر از ۲۰۰ میلی‌ثانیه |
| Endpoint | `POST /api/v1/risk-assessments` |
| نرخ درخواست و مدت | ۵۰ درخواست در ثانیه (`RATE=50`)، ۳ دقیقه اندازه‌گیری پس از ۳۰ ثانیه گرم‌کردن، با فاصله‌ی `COOL_DOWN=90` ثانیه بین اجراها |
| Threshold در k6 | `p(95)<200` (`P95_MS=200`) |
| حجم داده | `1,000,000` ردیف در `rsk_velocity_ledger_entries` و `1,000,000` ردیف در `rsk_velocity_debit_lines` روی `10,000` حساب در ۳۰ روز اخیر + ۱ قانون فعال `AMOUNT_LIMIT` با سقف سرعت روزانه (`perf/seed.sql`) |
| منابع | `s4-rsk`: `cpus: "2"`, `mem_limit: 1g`؛ `s4-rsk-db`: `cpus: "2"`, `mem_limit: 1g` (`shared_preload_libraries=pg_stat_statements`) |
| ماشین | ماشین مجازی `Linux 7.0.0-48-generic x86_64` (۸ هسته، ۱۶ گیگابایت RAM) روی میزبان `Intel Core i5-12400` با ۳۲ گیگابایت RAM |
| همسایه‌ها | ندارد (آدرس HTTP سرویس S2-LDG در محیط آزمون تنظیم نشده؛ تاریخچه‌ی سرعت از جداول محلی `EntryPosted` خوانده می‌شود) |
| دستور اجرا | `COOL_DOWN=90 AUTH_USER=s3-service AUTH_PASS=pass bash perf/run.sh k6/post.js 3 -e NAME=baseline -e BASE_URL=http://s4-rsk:8084/api/v1 -e PATH_TEMPLATE=/risk-assessments -e BODY=data/body.json -e IDS=data/ids.txt -e RATE=50 -e P95_MS=200` |

## ۲. خط مبنا (پیش از هر تغییر)

| متریک | اجرای ۱ | اجرای ۲ | اجرای ۳ | میانه |
|---|---|---|---|---|
| p50 (ms) | 49803.7 | 52919.4 | 51773.9 | 51773.9 |
| p95 (ms) | 60000.6 | 60000.8 | 60000.3 | 60000.6 |
| p99 (ms) | 60001.0 | 60001.0 | 60000.9 | 60001.0 |
| Throughput (req/s) | 11.0 | 9.7 | 10.4 | 10.4 |
| نرخ خطا | 15.26% | 25.74% | 9.43% | 15.26% |
| dropped_iterations | 6859 | 7052 | 7003 | 7003 |

یادداشت: در اجرای کوتاه اولیه (`dryrun`، نرخ `5 req/s`، `WARMUP=5s`، `DURATION=10s`) با خطای `0.00%` و `dropped=0`، مقدار `p50=290.7 ms` و `p95=412.7 ms` ثبت شد؛ بنابراین سرویس پیش از رسیدن به نرخ `50 req/s` هم از سقف ۲۰۰ میلی‌ثانیه عبور می‌کند و در نرخ ۵۰ با سقف حدود ۱۰ درخواست در ثانیه اشباع شده و به Timeout پیش‌فرض ۶۰ ثانیه‌ای k6 می‌خورد. در داشبورد Grafana نیز خطای `5xx` سرور `0%` بود و افت/گسستگی نمودار در اوج هر اجرا ناشی از اشباع کامل Workerها و عقب‌ماندن/Timeout شدن Scrape متریک‌ها است (اعداد دقیق از k6 خوانده شده‌اند).

فایل‌های خروجی خام: `perf/results/baseline-20261218-135734.json`، `perf/results/baseline-20261218-140305.json`، `perf/results/baseline-20261218-140836.json`

تصویر داشبورد Grafana حین خط مبنا: `docs/perf/dashboard-before.png`

## ۳. فرضیه (پیش از تغییر، در Commit جدا)

- **فکر می‌کنیم زمان کجا می‌رود:** بخش عمده‌ی زمان هر درخواست `POST /api/v1/risk-assessments` احتمالاً در پرس‌وجوی تجمیعی `daily_velocity_for_account()` روی جداول یک‌میلیون‌ردیفی `rsk_velocity_debit_lines` و `rsk_velocity_ledger_entries` (و انتظار صف در ۳ Worker همگام Gunicorn برای پاسخ PostgreSQL) مصرف می‌شود.
- **چرا (چه چیزی در کد یا داده این را نشان می‌دهد):**
  1. در `s4_rsk/assessments/ledger_events.py`، این تابع علاوه بر Join روی `entry_id` و فیلتر بازه‌ی زمانی `occurred_at` (که برای یک روز حدود ۱/۳۰ داده‌های ۳۰روزه یعنی نزدیک به ۳۳ هزار ردیف را در بر می‌گیرد)، زیرپرس‌وجوی `.exclude(entry_id__in=reversed_entry_ids)` را روی `rsk_velocity_ledger_entries` اجرا می‌کند.
  2. در `s4_rsk/assessments/models.py` تنها Indexهای تک‌ستونه (`account_id`، `occurred_at`، `reverses_entry_id`) تعریف شده‌اند و Index ترکیبی یا جزئی (مثلاً برای `reverses_entry_id WHERE reverses_entry_id IS NOT NULL` یا پوشش فیلترها روی جداول سرعت) وجود ندارد.
  3. در `dryrun` با نرخ پایین `5 req/s` (بدون صف)، `p50=290.7 ms` ثبت شد؛ با ۳ Worker همگام Gunicorn، سقف نظری تقریبی `3 * (1000 / 290.7) ≈ 10.3 req/s` است که بسیار نزدیک به میانه Throughput خط مبنا (`10.4 req/s`) است.
  4. به‌عنوان عوامل ثانویه، هر درخواست `list_active_rules()`، بررسی اولیه‌ی `AssessmentCreateRequest`، بررسی عضویت گروه در `IsPaymentService` و چندین `INSERT` (شامل `RiskAssessment`، `DecisionReason` و `DecisionEvent`) را هم انجام می‌دهد، اما احتمالاً سهم این موارد در مقایسه با پرس‌وجوی جداول یک‌میلیون‌ردیفی کوچک‌تر است.
- **اگر درست باشد، Profile و EXPLAIN چه چیزی نشان خواهند داد:**
  - در Flame Graph حالت Wall-clock (`py-spy --idle --subprocesses`)، انتظار روی خواندن پاسخ PostgreSQL داخل `daily_velocity_for_account` احتمالاً پهن‌ترین بلوک متعلق به کد خودمان خواهد بود.
  - در `pg_stat_statements`، پرس‌وجوی تجمیعی `COUNT(DISTINCT ...), SUM(...)` روی `rsk_velocity_debit_lines` احتمالاً بیشترین `total_exec_time` و `mean_exec_time` ده‌ها تا چند صد میلی‌ثانیه‌ای دارد (اگر به‌جای آن تعداد `calls` بسیار بالا با زمان کم دیده شود، نشانه‌ی N+1 در مسیر دیگری است).
  - در `EXPLAIN (ANALYZE, BUFFERS)`، انتظار می‌رود `Seq Scan`، `Bitmap Heap Scan` یا `SubPlan` پرهزینه روی `rsk_velocity_ledger_entries` یا `rsk_velocity_debit_lines` با تعداد بالای صفحات خوانده‌شده (`shared hit` / `read`) و `Rows Removed by Filter` دیده شود.

## ۴. شواهد

- **Profile (ابزار و حالت: Wall-clock، `py-spy record --idle --subprocesses --duration 30 --pid 1`):** `docs/perf/profile-before.svg` (`14,995` نمونه، `0` خطا؛ سه Worker همگام Gunicorn مجموعاً `8,997` نمونه یعنی `60.0%` کل را داشتند).
  - پهن‌ترین بلوک متعلق به کد خودمان **`assess_ledger_history` (`integrations/ledger_client.py:190`)** با `8,691` نمونه (**`96.6%` زمان سه Worker** / `58.0%` کل SVG) است:
    - `socket.getaddrinfo` از طریق `LedgerClient.recent_debits` (`line 140`): `5,632` نمونه (`62.6%` زمان Workerها / `37.6%` کل) — انتظار روی DNS ناموفق برای `s2-ldg` در سه تلاش.
    - `time.sleep` برای backoff بین retryها در `LedgerClient.recent_debits` (`line 159`): `2,891` نمونه (`32.1%` زمان Workerها / `19.3%` کل).
    - ساخت مجدد `httpx.Client` و `ssl.create_default_context()` در `LedgerClient.recent_debits` (`line 133`): `116` نمونه (`1.3%` زمان Workerها / `0.8%` کل).
  - کل مسیر ذخیره‌سازی پایگاه‌داده (`with_db_retry` در `common/concurrency.py:67`) تنها `215` نمونه (**`2.4%` زمان Workerها** / `1.4%` کل) مصرف کرده است.
- **وضعیت هم‌زمان پایگاه‌داده (`pg_stat_activity`):** `6` اتصال `idle` (`ClientRead`) و تنها `1` اتصال `active` حین بار `50 req/s` — PostgreSQL عملاً بیکار بود.
- **تأیید محیط و نتایج ثبت‌شده:** متغیر `S2_LDG_BASE_URL=http://s2-ldg:8082` از `s4_rsk/.env` وارد Container شده بود در حالی که هیچ Containerای برای `s2-ldg` در `docker-compose.yaml` اجرا نیست؛ در جدول `rsk_decision_reasons` مقدار `LEDGER_UNAVAILABLE` برابر `14,983` ردیف (و `DAILY_VELOCITY_LIMIT_EXCEEDED` برابر `1,025` ردیف) بود، که باعث تبدیل همهٔ درخواست‌ها به `REVIEW` و اجرای یک `INSERT INTO rsk_manual_review_items` اضافه در هر درخواست شد.
- **EXPLAIN (ANALYZE, BUFFERS) مهم‌ترین پرس‌وجو، پیش از تغییر:**
  - در بازه‌ی امروز (۱۹ دسامبر، پس از گذشتن نیمه‌شب از زمان اجرای `seed.sql` در ۱۸ دسامبر)، `today_tehran_rows = 0` بود و اجرای سوم تنها `0.064 ms` (`shared hit=3`) زمان برد.
  - بنابراین برای بررسی واقعی روی داده‌ی پر، همان پرس‌وجو سه بار روی بازه‌ی تهران ۱۸ دسامبر (`22,088` ردیف) اجرا شد؛ اجرای اول سرد (`read=322`) برابر `1365.196 ms` و اجرای دوم گرم `0.516 ms` بود. خروجی اجرای سوم (گرم):

```text
Aggregate  (cost=803.99..804.00 rows=1 width=40) (actual time=0.282..0.283 rows=1 loops=1)
  Buffers: shared hit=506
  ->  Sort  (cost=803.97..803.98 rows=1 width=24) (actual time=0.279..0.279 rows=2 loops=1)
        Sort Key: d.entry_id
        Sort Method: quicksort  Memory: 25kB
        Buffers: shared hit=506
        ->  Nested Loop  (cost=10.06..803.96 rows=1 width=24) (actual time=0.047..0.271 rows=2 loops=1)
              Buffers: shared hit=506
              ->  Bitmap Heap Scan on rsk_velocity_debit_lines d  (cost=9.63..381.59 rows=50 width=24) (actual time=0.038..0.091 rows=100 loops=1)
                    Recheck Cond: (account_id = '00000000-0000-7000-8000-000000000042'::uuid)
                    Filter: (NOT (hashed SubPlan 1))
                    Heap Blocks: exact=100
                    Buffers: shared hit=106
                    ->  Bitmap Index Scan on rsk_velocity_debit_lines_account_id_c3791bd7  (cost=0.00..5.17 rows=100 width=0) (actual time=0.013..0.013 rows=100 loops=1)
                          Index Cond: (account_id = '00000000-0000-7000-8000-000000000042'::uuid)
                          Buffers: shared hit=3
                    SubPlan 1
                      ->  Index Only Scan using rsk_velocity_ledger_entries_reverses_entry_id_0b6a534c on rsk_velocity_ledger_entries u0  (cost=0.42..4.44 rows=1 width=16) (actual time=0.009..0.009 rows=0 loops=1)
                            Index Cond: (reverses_entry_id IS NOT NULL)
                            Heap Fetches: 0
                            Buffers: shared hit=3
              ->  Index Scan using rsk_velocity_ledger_entries_pkey on rsk_velocity_ledger_entries e  (cost=0.42..8.45 rows=1 width=16) (actual time=0.002..0.002 rows=0 loops=100)
                    Index Cond: (entry_id = d.entry_id)
                    Filter: (counts_toward_velocity AND (occurred_at >= '2026-12-17 20:30:00+00'::timestamp with time zone) AND (occurred_at < '2026-12-18 14:00:00+00'::timestamp with time zone))
                    Rows Removed by Filter: 1
                    Buffers: shared hit=400
Planning:
  Buffers: shared hit=20
Planning Time: 0.281 ms
Execution Time: 0.367 ms
```

- **pg_stat_statements، پنج پرس‌وجو با بیشترین زمان کل** (مجموع کل پنج پرس‌وجو روی `908` درخواست برابر `9,199 ms` یعنی حدود `10.1 ms` به‌ازای هر درخواست؛ پرس‌وجوی `daily_velocity_for_account` با `908` فراخوانی تنها `20 ms` کل و `0.022 ms` میانگین داشت):

| calls | total_ms | mean_ms | پرس‌وجو |
|---|---|---|---|
| 908 | 4463 | 4.915 | `INSERT INTO "risk_assessments" (...)` |
| 908 | 2117 | 2.332 | `INSERT INTO "rsk_manual_review_items" (...)` |
| 908 | 1663 | 1.832 | `INSERT INTO "rsk_decision_events" (...)` |
| 908 | 551 | 0.607 | `INSERT INTO "rsk_decision_reasons" (...)` |
| 908 | 405 | 0.446 | `INSERT INTO rsk_assessment_create_requests (...)` |

- **فرضیه درست بود؟ اگر نه، فرضیه‌ی جدید چیست؟**
  **خیر — فرضیه‌ی اولیه رد شد.** در شرایط خط مبنا، پرس‌وجوی `daily_velocity_for_account()` گلوگاه نبود (و حتی روی بازه‌ی پر ۱۸ دسامبر در حالت گرم `0.367 ms` طول کشید)؛ بلکه `96.6%` زمان Workerها صرف فراخوانی همگام و ناموفق به `S2_LDG_BASE_URL=http://s2-ldg:8082` (DNS ناموفق در سه تلاش، `time.sleep` بین retryها و ساخت مجدد `httpx.Client`) و `INSERT` اضافه‌ی صف بازبینی دستی (`LEDGER_UNAVAILABLE`) می‌شد.
  **فرضیه‌ی جدید:** اگر فراخوانی HTTP ناموفق به `s2-ldg` در محیطی که سرویس S2-LDG اجرا نیست حذف شود (از طریق خالی گذاشتن `S2_LDG_BASE_URL` در Compose محلی، مطابق توضیح بخش ۱)، زمان پاسخ از ~`290 ms` / `60s` به‌شدت افت کرده و ظرفیت سرویس به محدوده‌ی ده‌ها درخواست در ثانیه می‌رسد؛ پس از آن با دادهٔ تازه (شامل روز جاری) مشخص می‌شود آیا در نرخ `50 req/s` (یا بالاتر) گلوگاه بعدی نوشتن‌های پایگاه‌داده (`INSERT INTO risk_assessments`)، خواندن ۵۰۶ صفحه در `daily_velocity_for_account`، یا تعداد Workerها است.

---

## فاز دوم — آزمون واقعی بدون `s2-ldg` ناموجود و پیدا کردن نرخ شکست (`RATE=200`)

برای اندازه‌گیری واقعی مسیر `EntryPosted` / سرعت (بدون دست زدن به `s4_rsk/.env` یا محیط Staging)، فایل `docker-compose.perf.yml` مقدار `S2_LDG_BASE_URL` و `NEIGHBOR_BASE_URL` را فقط در اجرای محلی Benchmark خالی می‌کند و `perf/seed.sql` مجدداً اجرا شد تا روز جاری تهران دارای `19,080` ردیف واقعی باشد. در بررسی جدول `rsk_decision_reasons` پس از اجرا، `27,500` مورد `NO_RULE_MATCHED` و `1,240` مورد `DAILY_VELOCITY_LIMIT_EXCEEDED` ثبت شد و هیچ `LEDGER_UNAVAILABLE`ای وجود نداشت.

### خط مبنای `RATE=50` بدون `s2-ldg` (`baseline-no-s2`)

| متریک | اجرای ۱ | اجرای ۲ | اجرای ۳ | میانه |
|---|---|---|---|---|
| p50 (ms) | 12.8 | 12.9 | 12.8 | 12.8 |
| p95 (ms) | 16.5 | 16.6 | 16.5 | 16.5 |
| p99 (ms) | 19.6 | 19.3 | 18.9 | 19.3 |
| Throughput (req/s) | 50.0 | 50.0 | 50.0 | 50.0 |
| نرخ خطا | 0.00% | 0.00% | 0.00% | 0.00% |
| dropped_iterations | 0 | 0 | 0 | 0 |

فایل‌های خروجی خام: `perf/results/baseline-no-s2-20261219-102106.json`، `perf/results/baseline-no-s2-20261219-102508.json`، `perf/results/baseline-no-s2-20261219-102909.json`

### دو و چهار برابر کردن نرخ برای یافتن نقطه شکست (Probe سی‌ثانیه‌ای)

| نرخ (req/s) | p50 (ms) | p95 (ms) | p99 (ms) | Throughput (req/s) | نرخ خطا | dropped | وضعیت الزام |
|---|---|---|---|---|---|---|---|
| 100 (2×) | 14.2 | 19.9 | 25.1 | 100.0 | 0.00% | 0 | برآورده شد |
| 200 (4×) | 1363.7 | 3001.4 | 3090.6 | 189.9 | 0.00% | 303 | برآورده نشد |

بیشترین نرخی که الزام `p95 < 200 ms` در آن برقرار ماند: **`100` درخواست در ثانیه**. تصویر داشبورد پس از حذف `s2-ldg`: `docs/perf/dashboard-after-ledger-fix.png`.

### خط مبنای سه‌اجرایی در نرخ شکست `RATE=200` (`baseline-r200`)

دستور اجرا: `COOL_DOWN=30 AUTH_USER=s3-service AUTH_PASS=pass bash perf/run.sh k6/post.js 3 -e NAME=baseline-r200 -e BASE_URL=http://s4-rsk:8084/api/v1 -e PATH_TEMPLATE=/risk-assessments -e BODY=data/body.json -e IDS=data/ids.txt -e RATE=200 -e P95_MS=200`

| متریک | اجرای ۱ | اجرای ۲ | اجرای ۳ | میانه |
|---|---|---|---|---|
| p50 (ms) | 10703.4 | 3915.7 | 4021.7 | 4021.7 |
| p95 (ms) | 14419.2 | 6909.6 | 8421.2 | 8421.2 |
| p99 (ms) | 14848.4 | 7006.2 | 8981.0 | 8981.0 |
| Throughput (req/s) | 169.8 | 193.6 | 192.1 | 192.1 |
| نرخ خطا | 0.00% | 0.00% | 0.00% | 0.00% |
| dropped_iterations | 5441 | 1153 | 1428 | 1428 |

فایل‌های خروجی خام: `perf/results/baseline-r200-20261219-110135.json`، `perf/results/baseline-r200-20261219-110547.json`، `perf/results/baseline-r200-20261219-110957.json`

تصویر داشبورد Grafana حین خط مبنای `RATE=200`: `docs/perf/dashboard-before-r200.png`

### فرضیه‌ی فاز دوم (`RATE=200` — پیش از Profiling و تغییر کد)

- **فکر می‌کنیم زمان کجا می‌رود:** در نرخ `200 req/s`، سه Worker همگام Gunicorn (`--workers 3`) به سقف ظرفیت خود می‌رسند چون هر درخواست `POST /api/v1/risk-assessments` حدود `13–15 ms` زمان Wall-clock و چندین رفت‌وبرگشت SQL و عملیات نوشتن همگام داخل پایگاه‌داده (`INSERT`ها و `506` صفحه buffer hit در `daily_velocity_for_account()`) صرف می‌کند؛ مجموع این رفت‌وبرگشت‌ها سقف نظری `3 * (1000 / 14.2) ≈ 211 req/s` می‌سازد که نزدیک به میانه Throughput ثبت‌شده (`192.1 req/s`) است.
- **چرا (چه چیزی در کد یا داده این را نشان می‌دهد):**
  1. در `s4_rsk/assessments/views.py`، برای هر درخواست تازه ابتدا یک `SELECT` روی `AssessmentCreateRequest` بیرون از تراکنش اجرا می‌شود، سپس داخل تراکنش یک `INSERT ... ON CONFLICT` و در پایان یک `UPDATE` روی همان سطر انجام می‌گیرد (`3` رفت‌وبرگشت فقط برای Idempotency).
  2. در `s4_rsk/assessments/services.py` پس از ساخت `RiskAssessment`، `DecisionReason` و `DecisionEvent`، یک `SELECT` + `prefetch_related("reasons")` اضافی روی رکوردهای تازه ساخته‌شده اجرا می‌شود.
  3. در `s4_rsk/assessments/services.py` و `s4_rsk/rules/selectors.py` در هر درخواست `velocity_data_is_complete()` و `list_active_rules()` و در `s4_rsk/common/permissions.py` بررسی عضویت گروه `payment_service` دوباره روی PostgreSQL خوانده می‌شوند.
  4. در `daily_velocity_for_account()` (`s4_rsk/assessments/ledger_events.py`)، هر درخواست همچنان `~100` سطر از `rsk_velocity_debit_lines` را با `100` جست‌وجوی PK در `rsk_velocity_ledger_entries` می‌خواند (`506` buffer hit در حالت گرم و یکبار گرم‌شدن اولیه که با `169.8 req/s` در اجرای ۱ همخوانی دارد).
- **اگر درست باشد، Profile و EXPLAIN و `docker stats` چه چیزی نشان خواهند داد:**
  - در `py-spy --idle --subprocesses`، بخش عمده‌ی زمان هر سه Worker بین اجرای ORM/سریال‌سازی Python (DRF/JWT) و انتظار کوتاه ولی مکرر روی `psycopg` برای رفت‌وبرگشت‌های SQL تقسیم خواهد شد (بدون بلوک HTTP).
  - در `docker stats` حین بار، `s4-rsk` یا `s4-rsk-db` نزدیک به سقف `~200%` CPU خواهد بود؛ اگر CPU هر دو پایین‌تر باشد، صف ناشی از تعداد کم Workerهای همگام (`3`) است.
  - در `pg_stat_statements` (مرتب‌شده بر اساس `total_exec_time` و `calls`)، جمع زمان `INSERT`ها، `SELECT`های اضافی (Idempotency / `rules_riskrule` / `auth_group` / `prefetch`) و `daily_velocity_for_account` بیشترین سهم را خواهند داشت.

### شواهد فاز دوم (`RATE=200`)

- **مصرف منابع حین بار (`docker stats --no-stream`):**
  - `s4-rsk`: **`195.93%` CPU** (اشباع کامل روی سقف `cpus: "2"`)، `209.3MiB / 1GiB` RAM
  - `s4-rsk-db`: **`90.00%` CPU** (زیر نصف ظرفیت `cpus: "2"`)، `191.5MiB / 1GiB` RAM
- **وضعیت پایگاه‌داده (`pg_stat_activity`):** `3` اتصال `idle in transaction` (`ClientRead`)، `3` اتصال `idle` (`ClientRead`) و تنها `1` اتصال `active` — Workerهای Gunicorn بخش عمده‌ی زمان را داخل تراکنش در کد Python می‌گذرانند و منتظر پایگاه‌داده نیستند.
- **اجرای نمونه برای جمع‌آوری شاهد (`profile-r200-tmp`، نرخ `200 req/s`، `15s` گرم‌کردن + `60s` بار):** `p50=3345.4 ms`، `p95=5739.3 ms`، `p99=6100.4 ms`، `throughput=186.4 req/s`، `errors=0.00%`، `dropped=818` (مجموع `11,933` درخواست).
- **Flame Graph حالت Wall-clock (`py-spy record --idle --subprocesses --duration 30 --pid 1`):** `docs/perf/profile-before-r200.svg` (`14,994` نمونه، `0` خطا). یادداشت دقت: این ضبط حدود `~3.7s` پایانی بار را همپوشانی کرد (`368 + 367 + 364 = 1,099` نمونه فعال در `SyncWorker.handle` و مابقی `SyncWorker.wait`) اما توزیع در هر سه Worker کاملاً همگن بود:
  - `daily_velocity_for_account` (`services.py:148`): `170` نمونه (`15.5%` زمان فعال) — شامل `94` نمونه (`8.6%`) انتظار `psycopg` `Connection.wait` و `~76` نمونه (`6.9%`) اجرای ORM.
  - `APIView.dispatch:503` (JWT auth + `IsPaymentService`): `154` نمونه (`14.0%`).
  - `RiskAssessment.objects.prefetch_related("reasons").get(...)` (`services.py:225`): **`149` نمونه (`13.6%`)** — عمدتاً سربار خالص Python ORM، بازیابی دوگانه‌ی رکوردهای تازه‌ساخته‌شده و `prefetch_related_objects`.
  - بررسی اولیه‌ی `AssessmentCreateRequest` (`views.py:112`): `67` نمونه (`6.1%`) و `UPDATE` پایانی (`views.py:179`): `51` نمونه (`4.6%`).
  - `velocity_data_is_complete` (`services.py:145`): `62` نمونه (`5.6%`)؛ `evaluate_rules` (`services.py:166`): `52` نمونه (`4.7%`)؛ `RiskAssessment.objects.create` (`services.py:170`): `45` نمونه (`4.1%`).
- **`pg_stat_statements` — ده پرس‌وجوی پرهزینه (مجموع `16,500 ms` روی `11,933` درخواست ≈ `1.38 ms/req`):**

| calls | total_ms | mean_ms | پرس‌وجو |
|---|---|---|---|
| 11933 | 10309 | 0.864 | `SELECT COUNT(DISTINCT "rsk_velocity_debit_lines"."entry_id"), SUM("amount") ...` |
| 11933 | 1758 | 0.147 | `INSERT INTO "risk_assessments" (...)` |
| 11933 | 795 | 0.067 | `INSERT INTO "rsk_decision_events" (...)` |
| 11933 | 721 | 0.060 | `INSERT INTO rsk_assessment_create_requests (...)` |
| 11933 | 662 | 0.055 | `UPDATE "rsk_assessment_create_requests" SET "response" = ...` |
| 24392 | 571 | 0.023 | `SELECT $2 FROM ONLY "public"."risk_assessments" ... FOR KEY SHARE` |
| 11933 | 509 | 0.043 | `SELECT "rsk_assessment_create_requests" ...` |
| 11933 | 508 | 0.043 | `SELECT "rsk_decision_reasons" ...` |
| 11933 | 350 | 0.029 | `SELECT "risk_assessments" ...` |
| 11933 | 317 | 0.027 | `INSERT INTO "rsk_decision_reasons" (...)` |

- **آیا فرضیه درست بود؟** **بخش عمده‌ی فرضیه تأیید شد.** گلوگاه در `RATE=200` واقعاً سقف CPU سرویس `s4-rsk` (`195.93% / 200%` ≈ `10.5 ms` زمان CPU برای هر درخواست) است؛ در حالی که PostgreSQL در `90%` کار می‌کند. با توجه به اینکه برای عبور پایدار از `200 req/s` روی ۲ هسته زمان CPU باید زیر `10.0 ms/req` بیاید، بزرگ‌ترین هزینه‌ی خالص Python بدون نیاز به Migration یا ریسک Cache، بازخوانی اضافه‌ی `RiskAssessment` + `DecisionReason` در `services.py:225` (`149` نمونه / `13.6%` و `23,866` پرس‌وجوی اضافی به مجموع `858 ms`) است. Index ترکیبی روی جداول سرعت (کاهش `10,309 ms` / `62.5%` زمان پایگاه‌داده در `daily_velocity_for_account`) به‌عنوان بهبود بعدی روی جدول ثبت می‌شود.

## ۵. بهبود (فقط یکی)

- **تغییر:** حذف بازخوانی اضافه‌ی `RiskAssessment.objects.prefetch_related("reasons").get(...)` در `s4_rsk/assessments/services.py` پس از `create()` و `bulk_create()`؛ در عوض، لیست خروجی `DecisionReason.objects.bulk_create(...)` مستقیماً روی `assessment._prefetched_objects_cache = {"reasons": reasons}` قرار داده شده و همان شیء برگشت داده می‌شود.
- **چرا این و نه گزینه‌های دیگر:** بر اساس شواهد فاز دوم در `RATE=200`، سرویس `s4-rsk` روی سقف `cpus: "2"` به `195.93%` CPU رسیده بود در حالی که `s4-rsk-db` در `90%` کار می‌کرد. این تک‌تغییر هم `149` نمونه (`13.6%`) از زمان فعال Workerها در Flame Graph و هم `23,866` پرس‌وجوی `SELECT` اضافی (`858 ms` مجموع در `pg_stat_statements`) را بدون نیاز به Migration، ریسک Cache کهنه یا تغییر قرارداد حذف کرد.
- **هزینه‌اش:** تکیه بر ویژگی داخلی Django (`_prefetched_objects_cache`) و `INSERT ... RETURNING` در PostgreSQL برای پر کردن `id` در `bulk_create` (با حفظ تمام تست‌های `assessments/`).
- **اگر Cache است:** Cache اضافه نشده است؛ شمارنده‌ی قانون سرعت و تصمیم تراکنش‌ها همچنان در هر درخواست مستقیم از PostgreSQL خوانده می‌شوند.

## ۶. پیش و پس (همان اسکریپت، همان داده، همان ماشین)

مقایسه‌ی میانه‌ی سه اجرا در نرخ شکست **`RATE=200`** (`30s` گرم‌کردن + `180s` بار، `COOL_DOWN=30`، با `docker-compose.perf.yml`):

| متریک (میانه‌ی سه اجرا) | پیش (`baseline-r200`) | پس (`after-r200`) | تغییر |
|---|---:|---:|---|
| p50 (ms) | 4021.7 | 44.5 | −98.9% (~90.4× سریع‌تر) |
| p95 (ms) | 8421.2 | 795.8 | −90.6% (~10.6× سریع‌تر) |
| p99 (ms) | 8981.0 | 916.7 | −89.8% (~9.8× سریع‌تر) |
| Throughput (req/s) | 192.1 | 200.0 | +4.1% |
| نرخ خطا | 0.00% | 0.00% | بدون تغییر |
| dropped_iterations | 1428 | 0 | −100% (`335`، `0`، `0`) |

- **جزئیات سه اجرای پس از بهبود:** اجرای ۱ (`p50=1393.8`، `p95=2510.1`، `throughput=198.1`، `dropped=335`)، اجرای ۲ (`p50=44.5`، `p95=795.8`، `throughput=200.0`، `dropped=0`)، اجرای ۳ (`p50=40.4`، `p95=329.7`، `throughput=200.0`، `dropped=0`).
- **مصرف منابع حین اجرا (`docker stats --no-stream`):** `s4-rsk` بین `184.55%` تا `189.22%` CPU (`210.5–212.5MiB / 1GiB`)؛ `s4-rsk-db` بین `88.09%` تا `93.03%` CPU (`197.6–198.7MiB / 1GiB`).
- **فایل‌های خروجی خام:** `perf/results/after-r200-20261219-125649.json`، `perf/results/after-r200-20261219-130050.json`، `perf/results/after-r200-20261219-130452.json`
- **تصویر داشبورد Grafana پس از بهبود:** `docs/perf/dashboard-after-r200.png` (هر سه اجرا روی `200 req/s` صاف بدون افت Scrape و خطای `5xx` صفر درصد؛ اختلاف `p95` Grafana با k6 ناشی از اندازه‌گیری صف انتظار پیش از رسیدن درخواست به Django در k6 و پنجره‌ی میانگین‌گیری Histogram است).
- **تست‌های هم‌زمانی جلسه‌ی ۱۰ پس از تغییر:** `<CI_LINK_FROM_PR_2>`

## ۷. وضعیت الزام

- **در نرخ الزام اصلی پروژه (`RSK-NFR-01`، `RATE=50`):** **برآورده شد** (`baseline-no-s2`: میانه `p95 = 16.5 ms`، `0.00%` خطا، `0` dropped؛ همچنین در Probe `RATE=100`: `p95 = 19.9 ms`).
- **در نرخ شکست چهار برابر (`RATE=200`، `P95_MS=200`):** **برآورده نشد** (اگرچه با یک تغییر میانه `p95` از `8421.2 ms` به `795.8 ms` رسید، `p50` از `4021.7 ms` به `44.5 ms` افت کرد و `Throughput` به `200.0 req/s` با `0` dropped رسید).
- **دلیل و گلوگاه بعدی:** در `RATE=200`، مصرف CPU سرویس `s4-rsk` همچنان نزدیک سقف `cpus: "2"` (`184.55%–189.22%`) است، به‌طوری که هر میکرو-توقف در Gunicorn صف کوتاهی ایجاد کرده و `p95` را (به‌ویژه در اجرای اول سردتر) بالای `200 ms` می‌برد. گام‌های بعدی پیشنهادی: (۱) حذف `SELECT` پیش‌بررسی `AssessmentCreateRequest` پیش از `INSERT ... ON CONFLICT` (`views.py:112`، `509 ms` در `pg_stat_statements`)، (۲) تنظیم `gunicorn` worker / Cache با TTL کوتاه و بی‌اعتبارسازی برای `list_active_rules()`، و (۳) افزودن Index ترکیبی روی جداول سرعت برای کاهش `10,309 ms` زمان پرس‌وجوی `daily_velocity_for_account()` در پایگاه‌داده.
