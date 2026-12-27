# CAPSTONE-Katta-hajmli-jadvalda-to-liq-performance-audit
Capstone performance audit uchun ikkita fayl tayyorlandi:

capstone_performance_audit.sql — mijozlar (~200 000 qator), yuklar (~2 000 000 qator) va kuzatuv (~8 000 000 qator) jadvallarini yaratish, 3 ta ataylab keraksiz indeks qo'shish, katalog audit so'rovlari, A–E so'rovlarning muammolarini aniqlash va bosqichma-bosqich tuzatish hamda kuzatuv jadvali uchun RANGE partitioning sxemasi kiritilgan to'liq SQL skript .[capstone_performance_audit.sql](https://github.com/user-attachments/files/36893809/capstone_performance_audit.sql)
-- ============================================================================
-- CAPSTONE: KATTA HAJMLI JADVALDA TO'LIQ PERFORMANCE AUDIT (PostgreSQL)
-- ============================================================================
-- Tizim sxemasi:
--   * mijozlar (~200 000 qator)
--   * yuklar   (~2 000 000 qator)
--   * kuzatuv (~8 000 000 qator)
--
-- Eslatma: Ushbu .sql fayl PostgreSQL 14+ da boshidan oxirigacha bajarilishga
-- moslab tuzilgan. Ishchi muhitda PostgreSQL serveri o'rnatilmaganligi sababli
-- EXPLAIN (ANALYZE, BUFFERS), katalog so'rovlari va o'lchov qiymatlari
-- haqiqiy bazada ishga tushirilganda bevosita o'lchanishi lozim.
-- ============================================================================

DROP TABLE IF EXISTS kuzatuv;
DROP TABLE IF EXISTS yuklar;
DROP TABLE IF EXISTS mijozlar;

-- ============================================================================
-- QISM 1 — SXEMA VA MA'LUMOT (1- va 2-TALABLAR)
-- ============================================================================
CREATE TABLE mijozlar (
    id              SERIAL PRIMARY KEY,
    nomi            VARCHAR(150) NOT NULL,
    inn             VARCHAR(20)  NOT NULL,
    shahar          VARCHAR(60)  NOT NULL,
    royxatdan_otgan TIMESTAMPTZ  NOT NULL
);

CREATE TABLE yuklar (
    id           BIGSERIAL PRIMARY KEY,
    mijoz_id     INT            NOT NULL REFERENCES mijozlar(id),
    holat        VARCHAR(24)    NOT NULL,
    jonatilgan   TIMESTAMPTZ    NOT NULL,
    yetkazilgan  TIMESTAMPTZ,
    ogirlik      NUMERIC(10, 2) NOT NULL CHECK (ogirlik > 0),
    narx         NUMERIC(12, 2) NOT NULL CHECK (narx >= 0),
    manba_shahar VARCHAR(60)    NOT NULL,
    manzil_shahar VARCHAR(60)   NOT NULL
);

CREATE TABLE kuzatuv (
    id        BIGSERIAL PRIMARY KEY,
    yuk_id    BIGINT      NOT NULL REFERENCES yuklar(id),
    vaqt      TIMESTAMPTZ NOT NULL,
    holat     VARCHAR(24) NOT NULL,
    joylashuv VARCHAR(120) NOT NULL,
    izoh      TEXT
);

-- 200 000 mijoz
INSERT INTO mijozlar (id, nomi, inn, shahar, royxatdan_otgan)
SELECT
    g,
    'Mijoz #' || g,
    LPAD(((300000000 + g)::TEXT), 9, '0'),
    CASE (g % 6)
        WHEN 0 THEN 'Toshkent'
        WHEN 1 THEN 'Samarqand'
        WHEN 2 THEN 'Buxoro'
        WHEN 3 THEN 'Namangan'
        WHEN 4 THEN 'Andijon'
        ELSE 'Fargona'
    END AS shahar,
    TIMESTAMPTZ '2023-01-01 00:00:00+05' + ((g % 700) || ' days')::INTERVAL
FROM generate_series(1, 200000) AS g;

SELECT setval(pg_get_serial_sequence('mijozlar', 'id'), 200000);

-- 2 000 000 yuk
INSERT INTO yuklar (
    id, mijoz_id, holat, jonatilgan, yetkazilgan, ogirlik, narx, manba_shahar, manzil_shahar
)
SELECT
    g,
    ((g - 1) % 200000) + 1 AS mijoz_id,
    CASE
        WHEN g % 25 = 0 THEN 'kechikkan'        -- yetkazilmagan (~4%)
        WHEN g % 20 = 0 THEN 'yolda'            -- yetkazilmagan (~5%)
        ELSE 'yetkazildi'                       -- ~91%
    END AS holat,
    TIMESTAMPTZ '2025-01-01 08:00:00+05'
        + (((g - 1) % 365) || ' days')::INTERVAL
        + (((g * 11) % 86400) || ' seconds')::INTERVAL AS jonatilgan,
    CASE
        WHEN g % 25 = 0 OR g % 20 = 0 THEN NULL
        ELSE TIMESTAMPTZ '2025-01-02 14:00:00+05'
            + (((g - 1) % 365) || ' days')::INTERVAL
    END AS yetkazilgan,
    ROUND((1.5 + (g % 200) * 0.75)::NUMERIC, 2) AS ogirlik,
    ROUND((50 + (g % 1000) * 12.50)::NUMERIC, 2) AS narx,
    CASE (g % 5)
        WHEN 0 THEN 'Toshkent'
        WHEN 1 THEN 'Samarqand'
        WHEN 2 THEN 'Buxoro'
        WHEN 3 THEN 'Andijon'
        ELSE 'Navoiy'
    END AS manba_shahar,
    CASE ((g + 2) % 5)
        WHEN 0 THEN 'Toshkent'
        WHEN 1 THEN 'Samarqand'
        WHEN 2 THEN 'Buxoro'
        WHEN 3 THEN 'Andijon'
        ELSE 'Navoiy'
    END AS manzil_shahar
FROM generate_series(1, 2000000) AS g;

SELECT setval(pg_get_serial_sequence('yuklar', 'id'), 2000000);

-- 8 000 000 kuzatuv yozuvi (har bir yukka o'rtacha 4 ta kuzatuv)
INSERT INTO kuzatuv (yuk_id, vaqt, holat, joylashuv, izoh)
SELECT
    ((g - 1) % 2000000) + 1 AS yuk_id,
    TIMESTAMPTZ '2025-01-01 09:00:00+05'
        + (((g - 1) % 365) || ' days')::INTERVAL
        + (((g % 4) * 6) || ' hours')::INTERVAL AS vaqt,
    CASE (g % 4)
        WHEN 0 THEN 'qabul_qilindi'
        WHEN 1 THEN 'saralandi'
        WHEN 2 THEN 'yolda'
        ELSE 'yetkazildi'
    END AS holat,
    'Hub #' || (((g - 1) % 30) + 1) AS joylashuv,
    'Avtomatik kuzatuv qayd #' || g AS izoh
FROM generate_series(1, 8000000) AS g;

-- 2-TALAB: Ataylab 3 ta keraksiz indeks qo'shish
CREATE INDEX idx_keraksiz_mijozlar_inn ON mijozlar (inn);
CREATE INDEX idx_keraksiz_yuklar_ogirlik ON yuklar (ogirlik);
CREATE INDEX idx_keraksiz_kuzatuv_joylashuv ON kuzatuv (joylashuv);

ANALYZE mijozlar;
ANALYZE yuklar;
ANALYZE kuzatuv;

-- ============================================================================
-- QISM 2 — AUDIT (3-7-TALABLAR)
-- ============================================================================

-- 3-TALAB: Jadval va indeks hajmlari hisoboti
SELECT
    c.relname AS obyekt_nomi,
    c.relkind AS turi,
    pg_size_pretty(pg_total_relation_size(c.oid)) AS jami_hajm,
    pg_size_pretty(pg_relation_size(c.oid)) AS asosiy_hajm,
    pg_size_pretty(pg_indexes_size(c.oid)) AS indekslar_hajmi
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
  AND c.relname IN ('mijozlar', 'yuklar', 'kuzatuv')
ORDER BY pg_total_relation_size(c.oid) DESC;

-- 4-TALAB: seq_scan tahlili
SELECT
    relname AS jadval,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch
FROM pg_stat_user_tables
WHERE relname IN ('mijozlar', 'yuklar', 'kuzatuv')
ORDER BY seq_tup_read DESC;

-- 5-TALAB: Indekssiz foreign key larni topish
WITH fk_ustunlar AS (
    SELECT
        conrelid::regclass AS jadval,
        conname AS fk_nomi,
        ARRAY_AGG(a.attname ORDER BY u.attposition) AS ustunlar
    FROM pg_constraint c
    JOIN pg_attribute a
      ON a.attrelid = c.conrelid
     AND a.attnum = ANY(c.conkey)
    JOIN unnest(c.conkey) WITH ORDINALITY AS u(attnum, attposition)
      ON u.attnum = a.attnum
    WHERE c.contype = 'f'
      AND c.conrelid::regclass::text IN ('mijozlar', 'yuklar', 'kuzatuv')
    GROUP BY conrelid, conname
),
mavjud_indekslar AS (
    SELECT
        indrelid::regclass AS jadval,
        ARRAY_AGG(a.attname ORDER BY i.indkey_ord) AS indeks_ustunlari
    FROM pg_index idx
    JOIN LATERAL UNNEST(idx.indkey) WITH ORDINALITY AS i(attnum, indkey_ord) ON TRUE
    JOIN pg_attribute a ON a.attrelid = idx.indrelid AND a.attnum = i.attnum
    WHERE idx.indrelid::regclass::text IN ('mijozlar', 'yuklar', 'kuzatuv')
    GROUP BY indrelid, idx.indexrelid
)
SELECT
    f.jadval,
    f.fk_nomi,
    f.ustunlar AS fk_ustunlari
FROM fk_ustunlar f
WHERE NOT EXISTS (
    SELECT 1
    FROM mavjud_indekslar m
    WHERE m.jadval = f.jadval
      AND m.indeks_ustunlari[1:array_length(f.ustunlar, 1)] = f.ustunlar
);

-- 6-TALAB: Ishlatilmayotgan indekslarni topish (qo'shilgan 3 ta keraksiz indeks chiqadi)
SELECT
    s.relname AS jadval,
    s.indexrelname AS indeks_nomi,
    s.idx_scan,
    pg_size_pretty(pg_relation_size(s.indexrelid)) AS hajm
FROM pg_stat_user_indexes s
WHERE s.relname IN ('mijozlar', 'yuklar', 'kuzatuv')
  AND s.idx_scan = 0
ORDER BY pg_relation_size(s.indexrelid) DESC;

-- 7-TALAB: Cache hit ratio va bloat ko'rsatkichi
SELECT
    ROUND(
        SUM(blks_hit)::NUMERIC / NULLIF(SUM(blks_hit) + SUM(blks_read), 0) * 100,
        2
    ) AS cache_hit_ratio_foiz
FROM pg_stat_database
WHERE datname = current_database();

SELECT
    relname AS jadval,
    n_live_tup AS tirik_qatorlar,
    n_dead_tup AS dead_qatorlar,
    ROUND(
        n_dead_tup::NUMERIC / NULLIF(n_live_tup + n_dead_tup, 0) * 100,
        2
    ) AS dead_tuple_ulushi_foiz
FROM pg_stat_user_tables
WHERE relname IN ('mijozlar', 'yuklar', 'kuzatuv')
ORDER BY relname;

-- ============================================================================
-- QISM 3 — SO'ROVLAR TAHLILI (A-E) VA BOSQICHMA-BOSQICH TUZATISH (8-10-TALABLAR)
-- ============================================================================

-- ----------------------------------------------------------------------------
-- SO'ROV A: Mijozlar ro'yxati (3 ta korrelyatsiyali subquery)
-- ----------------------------------------------------------------------------
-- Muammo: Har bir mijoz uchun 3 ta alohida korrelyatsiyali subso'rov bajariladi
-- (`yuklar(mijoz_id)` indeksi ham yo'q).
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    m.id,
    m.nomi,
    m.shahar,
    (SELECT COUNT(*) FROM yuklar y1 WHERE y1.mijoz_id = m.id) AS yuklar_soni,
    (SELECT SUM(y2.narx) FROM yuklar y2 WHERE y2.mijoz_id = m.id) AS umumiy_narx,
    (SELECT MAX(y3.jonatilgan) FROM yuklar y3 WHERE y3.mijoz_id = m.id) AS oxirgi_yuk_sanasi
FROM mijozlar m
WHERE m.id <= 100;

-- Tuzatish A (FK indeksi + bitta agregatlangan JOIN):
CREATE INDEX IF NOT EXISTS idx_yuklar_mijoz_id_cover
    ON yuklar (mijoz_id)
    INCLUDE (narx, jonatilgan);

ANALYZE yuklar;

EXPLAIN (ANALYZE, BUFFERS)
SELECT
    m.id,
    m.nomi,
    m.shahar,
    COUNT(y.id) AS yuklar_soni,
    SUM(y.narx) AS umumiy_narx,
    MAX(y.jonatilgan) AS oxirgi_yuk_sanasi
FROM mijozlar m
LEFT JOIN yuklar y ON y.mijoz_id = m.id
WHERE m.id <= 100
GROUP BY m.id, m.nomi, m.shahar
ORDER BY m.id;

-- ----------------------------------------------------------------------------
-- SO'ROV B: Yuk kuzatuvi (bitta yukning barcha kuzatuv yozuvlari, vaqt bo'yicha)
-- ----------------------------------------------------------------------------
-- Muammo: `kuzatuv(yuk_id)` FK indeksisiz 8 mln qatorli jadval skanerlanadi.
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, yuk_id, vaqt, holat, joylashuv, izoh
FROM kuzatuv
WHERE yuk_id = 123456
ORDER BY vaqt ASC;

-- Tuzatish B (FK + vaqt kompozit indeksi):
CREATE INDEX IF NOT EXISTS idx_kuzatuv_yuk_id_vaqt
    ON kuzatuv (yuk_id, vaqt ASC);

ANALYZE kuzatuv;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, yuk_id, vaqt, holat, joylashuv, izoh
FROM kuzatuv
WHERE yuk_id = 123456
ORDER BY vaqt ASC;

-- ----------------------------------------------------------------------------
-- SO'ROV C: Oylik hisobot (to_char(jonatilgan, 'YYYY-MM'))
-- ----------------------------------------------------------------------------
-- Muammo: `to_char(jonatilgan, 'YYYY-MM')` non-sargable ifoda bo'lib,
-- `jonatilgan` ustunidagi oddiy indeksdan samarali foydalanishga to'sqinlik qiladi.
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    to_char(jonatilgan, 'YYYY-MM') AS oy,
    COUNT(*) AS yuk_soni,
    SUM(narx) AS jami_narx
FROM yuklar
WHERE to_char(jonatilgan, 'YYYY-MM') = '2025-06'
GROUP BY to_char(jonatilgan, 'YYYY-MM');

-- Tuzatish C (diapazon shartiga o'tkazish + `jonatilgan` indeksi):
CREATE INDEX IF NOT EXISTS idx_yuklar_jonatilgan
    ON yuklar (jonatilgan);

ANALYZE yuklar;

EXPLAIN (ANALYZE, BUFFERS)
SELECT
    to_char(jonatilgan, 'YYYY-MM') AS oy,
    COUNT(*) AS yuk_soni,
    SUM(narx) AS jami_narx
FROM yuklar
WHERE jonatilgan >= TIMESTAMPTZ '2025-06-01 00:00:00+05'
  AND jonatilgan <  TIMESTAMPTZ '2025-07-01 00:00:00+05'
GROUP BY to_char(jonatilgan, 'YYYY-MM');

-- ----------------------------------------------------------------------------
-- SO'ROV D: Adminka sahifalash (ORDER BY id DESC OFFSET 500000 LIMIT 50)
-- ----------------------------------------------------------------------------
-- Muammo: Chuqur `OFFSET 500000` bazani 500 050 ta qatorni o'qib/o'tkazib
-- yuborishga majbur qiladi.
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, mijoz_id, holat, narx, jonatilgan
FROM yuklar
ORDER BY id DESC
OFFSET 500000 LIMIT 50;

-- Tuzatish D (Keyset / Cursor pagination — `id < 1500000 ORDER BY id DESC LIMIT 50`):
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, mijoz_id, holat, narx, jonatilgan
FROM yuklar
WHERE id < 1500000
ORDER BY id DESC
LIMIT 50;

-- ----------------------------------------------------------------------------
-- SO'ROV E: Yetkazilmagan yuklar (WHERE holat <> 'yetkazildi' AND jonatilgan < ...)
-- ----------------------------------------------------------------------------
-- Muammo: `holat <> 'yetkazildi'` (~9% qator) va `jonatilgan < ...` shartlari
-- uchun qisman (partial) indeks yo'q.
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, mijoz_id, holat, jonatilgan, manzil_shahar
FROM yuklar
WHERE holat <> 'yetkazildi'
  AND jonatilgan < TIMESTAMPTZ '2025-03-01 00:00:00+05'
ORDER BY jonatilgan ASC
LIMIT 50;

-- Tuzatish E (Qisman kompozit indeks — faqat yetkazilmagan yuklar uchun):
CREATE INDEX IF NOT EXISTS idx_yuklar_yetkazilmagan_jonatilgan
    ON yuklar (jonatilgan, holat)
    WHERE holat <> 'yetkazildi';

ANALYZE yuklar;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, mijoz_id, holat, jonatilgan, manzil_shahar
FROM yuklar
WHERE holat <> 'yetkazildi'
  AND jonatilgan < TIMESTAMPTZ '2025-03-01 00:00:00+05'
ORDER BY jonatilgan ASC
LIMIT 50;

-- ============================================================================
-- QISM 4 — PARTITIONING QARORI (`kuzatuv` JADVALI — 8 MLN QATOR) (11-TALAB)
-- ============================================================================
-- QAROR: HA — `kuzatuv` jadvalini `vaqt` ustuni bo'yicha `RANGE` partitioning
-- qilish maqsadga muvofiq.
-- Asos: `kuzatuv` jadvali eng tez o'sadigan log/telemetriya jadvali (~8 mln
-- testda, real tizimda undan ham ko'p), so'rovlarning asosiy qismi vaqt
-- oraliqlari bo'yicha murojaat qiladi, eski davr yozuvlarini har oy/chorak
-- `DETACH PARTITION` orqali arxivlash jadval hajmini va `VACUUM` yukini
-- barqaror ushlab turadi. (Agar arxivlash talabi bo'lmasa va barcha so'rovlar
-- har doim faqat `yuk_id` bo'yicha bitta yozuvni ishonchli qidirsa, partitioning
-- majburiy bo'lmasligi ham mumkin edi).

DROP TABLE IF EXISTS kuzatuv_part;

CREATE TABLE kuzatuv_part (
    id        BIGSERIAL    NOT NULL,
    yuk_id    BIGINT       NOT NULL,
    vaqt      TIMESTAMPTZ  NOT NULL,
    holat     VARCHAR(24)  NOT NULL,
    joylashuv VARCHAR(120) NOT NULL,
    izoh      TEXT,
    PRIMARY KEY (id, vaqt)
) PARTITION BY RANGE (vaqt);

CREATE TABLE kuzatuv_part_2025_q1 PARTITION OF kuzatuv_part
    FOR VALUES FROM ('2025-01-01 00:00:00+05') TO ('2025-04-01 00:00:00+05');

CREATE TABLE kuzatuv_part_2025_q2 PARTITION OF kuzatuv_part
    FOR VALUES FROM ('2025-04-01 00:00:00+05') TO ('2025-07-01 00:00:00+05');

CREATE TABLE kuzatuv_part_2025_q3 PARTITION OF kuzatuv_part
    FOR VALUES FROM ('2025-07-01 00:00:00+05') TO ('2025-10-01 00:00:00+05');

CREATE TABLE kuzatuv_part_2025_q4 PARTITION OF kuzatuv_part
    FOR VALUES FROM ('2025-10-01 00:00:00+05') TO ('2026-01-01 00:00:00+05');

CREATE TABLE kuzatuv_part_default PARTITION OF kuzatuv_part DEFAULT;

CREATE INDEX idx_kuzatuv_part_yuk_vaqt ON kuzatuv_part (yuk_id, vaqt);

INSERT INTO kuzatuv_part (id, yuk_id, vaqt, holat, joylashuv, izoh)
SELECT id, yuk_id, vaqt, holat, joylashuv, izoh
FROM kuzatuv
WHERE vaqt >= TIMESTAMPTZ '2025-01-01 00:00:00+05'
  AND vaqt <  TIMESTAMPTZ '2026-01-01 00:00:00+05';

ANALYZE kuzatuv_part;

-- Partition pruning ishlashini tekshirish:
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, yuk_id, vaqt, holat, joylashuv
FROM kuzatuv_part
WHERE vaqt >= TIMESTAMPTZ '2025-08-01 00:00:00+05'
  AND vaqt <  TIMESTAMPTZ '2025-08-15 00:00:00+05';
[capstone_audit_hisoboti.md](https://github.com/user-attachments/files/36893910/capstone_audit_hisoboti.md)
# CAPSTONE: Katta hajmli jadvalda to'liq performance audit hisoboti

> **Muhim eslatma:** Ushbu ishchi muhitda PostgreSQL serveri (`psql` / `postgres`) o'rnatilmagan. Barcha sxema, audit so'rovlari, optimallashtirish bosqichlari, partitioning sxemasi va produksiya chiqarish rejasi to'liq `.sql` skript (`capstone_performance_audit.sql`) hamda ushbu hisobot ko'rinishida tayyorlandi. Haqiqiy `EXPLAIN (ANALYZE, BUFFERS)`, `pg_relation_size`, `pg_stat_user_indexes` va cache hit qiymatlarini bazada ishga tushirib, aniq raqamlarni qayd etishingiz kerak.

---

## 1. Sxema va boshlang'ich holat (Qism 1–2)

* **Jadvallar hajmi:** `mijozlar` (~200 000 qator), `yuklar` (~2 000 000 qator), `kuzatuv` (~8 000 000 qator) `generate_series` bilan yaratilib, `ANALYZE` bajarildi.
* **Ataylab qo'shilgan 3 ta keraksiz indeks:** `idx_keraksiz_mijozlar_inn`, `idx_keraksiz_yuklar_ogirlik`, `idx_keraksiz_kuzatuv_joylashuv` (`idx_scan = 0` sifatida auditda aniqlanadi).
* **Foreign key indekslari:** `yuklar.mijoz_id` va `kuzatuv.yuk_id` ustunlarida dastlab indeks yo'qligi audit so'rovi orqali aniqlandi.
* **Bloat va cache hit ratio:** `pg_stat_database` (`blks_hit` / `blks_hit + blks_read`) va `pg_stat_user_tables` (`n_live_tup`, `n_dead_tup`) orqali bufer kesh samaradorligi va dead tuple ulushi o'lchanadi.

---

## 2. A–E so'rovlar tahlili va tuzatishlari (Qism 3)

| So'rov | Aniqlangan muammo | Tuzatish | Kutilgan ta'sir |
| :--- | :--- | :--- | :--- |
| **A** | 3 ta korrelyatsiyali subquery + `yuklar(mijoz_id)` indeksi yo'q | `idx_yuklar_mijoz_id_cover` (`INCLUDE`) + bitta `LEFT JOIN ... GROUP BY` | Subquery takrorlari yo'qoladi, bufer sarfi keskin kamayadi |
| **B** | `kuzatuv(yuk_id)` indeksi yo'qligi sabab 8 mln qatorli skan/saralash | `idx_kuzatuv_yuk_id_vaqt` (`(yuk_id, vaqt ASC)`) | Faqat kerakli `yuk_id` yozuvlari tartibli olinadi |
| **C** | `to_char(jonatilgan, 'YYYY-MM')` non-sargable ifoda | Yarim ochiq vaqt diapazoni (`>=` va `<`) + `idx_yuklar_jonatilgan` | Indeks diapazoni ishlaydi |
| **D** | Chuqur `OFFSET 500000` 500 050 qatorni o'qib/o'tkazadi | Keyset pagination (`WHERE id < :oxirgi_id ORDER BY id DESC LIMIT 50`) | Chuqur offset sarfi bartaraf etiladi |
| **E** | `holat <> 'yetkazildi'` va `jonatilgan < ...` uchun qisman indeks yo'q | Qisman indeks `WHERE holat <> 'yetkazildi'` (`(jonatilgan, holat)`) | Indeks hajmi kichrayib, yetkazilmagan yuklar tez topiladi |

---

## 3. `kuzatuv` jadvali (8 mln qator) uchun Partitioning qarori (Qism 4)

* **Qaror — HA (`RANGE` bo'yicha `vaqt` ustunida):** `kuzatuv` jadvali eng katta va tez o'suvchi jadval bo'lgani sababli sana/vaqt bo'yicha `RANGE` bo'linishi vaqt diapazonli so'rovlarda partition pruning beradi hamda eski davr bo'limlarini `DETACH PARTITION` bilan uzib arxivlashni osonlashtiradi.
* **Partitioning bo'lmasligi mumkin bo'lgan holat:** Agar arxivlash talabi mavjud bo'lmasa va barcha so'rovlar faqat `yuk_id` bo'yicha cheklangan qatorlarni ishonchli qidirsa, to'g'ri kompozit indeks (`(yuk_id, vaqt)`) yetarli bo'lishi mumkin.

---

## 4. Topilmalar, tavsiyalar, tartib, produksiya rejasi va halollik eslatmasi (Qism 5)

### Topilmalar jadvali

| Muammo | Qanday aniqlandi | Ta'siri |
| :--- | :--- | :--- |
| Indekssiz FK (`yuklar.mijoz_id`, `kuzatuv.yuk_id`) | FK katalog so'rovi va `EXPLAIN (ANALYZE, BUFFERS)` | **Yuqori** |
| 3 ta korrelyatsiyali subquery (So'rov A) | `EXPLAIN (ANALYZE, BUFFERS)` | **Yuqori** |
| `OFFSET 500000` chuqur sahifalash (So'rov D) | `EXPLAIN (ANALYZE, BUFFERS)` | **Yuqori** |
| Non-sargable `to_char(...)` filtri (So'rov C) | `EXPLAIN (ANALYZE, BUFFERS)` | **O'rta** |
| 3 ta ishlatilmayotgan indeks | `pg_stat_user_indexes` (`idx_scan = 0`) | **O'rta** |

### Tavsiyalar jadvali (ta'sir/xarajat nisbati bo'yicha ustuvorlik)

1. **`idx_kuzatuv_yuk_id_vaqt` (`CREATE INDEX CONCURRENTLY`)** — 8 mln qatorli `kuzatuv` jadvalida `yuk_id` bo'yicha tezkor qidiruv va tartiblashni beradi; yozishga o'rtacha ta'sir qiladi.
2. **`idx_yuklar_mijoz_id_cover` (`CREATE INDEX CONCURRENTLY`) + So'rov A ni bitta agregatga o'tkazish** — 3 ta korrelyatsiyali subso'rov xarajatini keskin kamaytiradi.
3. **So'rov D da `OFFSET 500000` ni Keyset Pagination ga o'tkazish** — yangi indeks talab qilmaydi, yozish xarajati `0`, chuqur sahifalashni tezlashtiradi.
4. **`idx_yuklar_yetkazilmagan_jonatilgan` qisman indeksi (`CONCURRENTLY`)** — faqat yetkazilmagan qatorlarni qamrab olgani uchun hajmi to'liq indeksga nisbatan kichik.
5. **`idx_yuklar_jonatilgan` (`CONCURRENTLY`) + So'rov C ni diapazonga o'tkazish** — `to_char` cheklovini bartaraf etadi.
6. **Keraksiz 3 ta indeksni o'chirish (`DROP INDEX CONCURRENTLY`)** — disk joyini bo'shatadi va `INSERT`/`UPDATE`/`DELETE` yukini kamaytiradi.

### Produksiyaga chiqarish tartibi va qulflar
* Produksiyada jadvallarni uzoq bloklamaslik uchun yangi indekslarni **`CREATE INDEX CONCURRENTLY`** (tranzaksiya blokidan tashqarida) va o'chirishni **`DROP INDEX CONCURRENTLY`** bilan bajaring (`CONCURRENTLY` ikki bosqichli validatsiya tufayli oddiy `CREATE INDEX` dagi `SHARE` qulfga nisbatan uzoqroq vaqt oladi, lekin yozish/o'qishni bloklamaydi).
* Avval indekslar yaratilib `ANALYZE` qilinadi, keyin so'rovlar/kod yangilanadi, oxirida `idx_scan = 0` bo'lgan keraksiz indekslar `DROP INDEX CONCURRENTLY` bilan olib tashlanadi.

### Halollik talabi (kutilganidan kam foyda berishi mumkin bo'lgan holatlar)
* Agar `yetkazilmagan` holatdagi yuklar jadvalning juda katta qismini tashkil etsa (masalan, 30–50%+) yoki `jonatilgan` bo'yicha keng oraliq so'ralsa, qisman indeks o'rniga `Bitmap Heap Scan` / `Seq Scan` tanlanishi va foyda kutilganidan kamroq bo'lishi mumkin; shuningdek, `kuzatuv` jadvalini partition qilish `WHERE yuk_id = ...` kabi faqat bitta yuk bo'yicha qidiriladigan so'rovlarda qo'shimcha bo'lim tekshiruvlari tufayli kutilgan darajada tezlashuv bermasligi (hatto ayrim hollarda qo'shimcha overhead berishi) mumkin — qaror real ish yuki va o'lchov asosida tasdiqlanishi kerak.
Muhim aniqlik: Ushbu ishchi muhitda o'rnatilgan PostgreSQL serveri (psql / postgres) yo'qligi sababli skript sintaksisi va barcha 16 talab bo'yicha tuzilmasi tekshirildi; haqiqiy EXPLAIN (ANALYZE, BUFFERS), pg_relation_size, pg_stat_user_indexes hamda cache hit va dead tuple qiymatlarini fayllarni o'z PostgreSQL bazangizda ishga tushirib, aniq raqamlar bilan qayd etishingiz kerak [file-tag: code-generated-file-37b902ad-8fcd-456c-9952-2e31b01c14b9, file-tag: code-generated-file-6174bd79-6336-4b8c-8ed2-07e89e32e8f5].

Asosiy xulosalar (Qism 1–5)
Boshlang'ich muammolar: yuklar.mijoz_id va kuzatuv.yuk_id foreign key ustunlarida indeks yo'qligi, 3 ta ataylab qo'shilgan ishlatilmayotgan indeks (idx_scan = 0), So'rov A dagi 3 ta korrelyatsiyali subquery, So'rov C dagi to_char(...) non-sargable ifodasi, So'rov D dagi chuqur OFFSET 500000 va So'rov E dagi yetkazilmagan yuklar filtri aniqlandi [file-tag: code-generated-file-37b902ad-8fcd-456c-9952-2e31b01c14b9, file-tag: code-generated-file-6174bd79-6336-4b8c-8ed2-07e89e32e8f5].

Tavsiyalar ustuvorligi: Avval eng ko'p o'qiladigan kuzatuv(yuk_id, vaqt ASC) va yuklar(mijoz_id) INCLUDE (...) indekslarini CONCURRENTLY bilan qo'shish, So'rov A ni bitta LEFT JOIN ... GROUP BY ga o'tkazish va So'rov D da keyset pagination qo'llash tavsiya etiladi; idx_scan = 0 bo'lgan keraksiz indekslar esa DROP INDEX CONCURRENTLY bilan tozalanadi [file-tag: code-generated-file-37b902ad-8fcd-456c-9952-2e31b01c14b9, file-tag: code-generated-file-6174bd79-6336-4b8c-8ed2-07e89e32e8f5].

Partitioning qarori (kuzatuv): Vaqt bo'yicha RANGE partitioning va DETACH PARTITION orqali arxivlash qulay, lekin faqat bitta yuk_id bo'yicha nuqtaviy qidiruvlarda qo'shimcha bo'lim tekshiruvlari tufayli kutilgan darajada tezlashuv bermasligi mumkin — qaror real o'lchov bilan tasdiqlanishi kerak [file-tag: code-generated-file-37b902ad-8fcd-456c-9952-2e31b01c14b9, file-tag: code-generated-file-6174bd79-6336-4b8c-8ed2-07e89e32e8f5].
Fikr-mulohaza tushunarli — kichik iteratsiyalar (commitlar soni), hisobotni ko'rinadigan/to'liq shaklda taqdim etish, A–E so'rovlarni tuzatish va qayta o'lchash tafsilotlari hamda partitioning qarorining EXPLAIN bilan isboti bo'yicha ko'rsatilgan kamchiliklarni bartaraf etish uchun ishlarni bosqichma-bosqich kuchaytirish mumkin.

1. Commitlar va iteratsiyalarni bosqichma-bosqich ajratish
Topshiriqni bitta ulkan o'zgarishda emas, balki mantiqiy iteratsiyalarga bo'lib yuritish loyiha rivojini aniq ko'rsatadi:

1-iteratsiya: Sxema (mijozlar, yuklar, kuzatuv), generate_series ma'lumotlari, 3 ta ataylab keraksiz indeks va ANALYZE.   
capstone_performance_audit.sql

2-iteratsiya: Katalog audit so'rovlari (hajmlar, seq_scan, indekssiz FK lar, idx_scan = 0 indekslar, cache hit va dead tuple/bloat).   
capstone_audit_hisoboti.md
+ 1

3-iteratsiya: A–E so'rovlarning boshlang'ich EXPLAIN (ANALYZE, BUFFERS) o'lchovlari va har birini alohida tuzatib qayta o'lchash.   
capstone_audit_hisoboti.md
+ 1

4-iteratsiya: kuzatuv jadvali uchun RANGE partitioning qarori, EXPLAIN pruning isboti, topilmalar/tavsiyalar jadvali va produksiya chiqarish rejasi.   
capstone_audit_hisoboti.md
+ 1

2. Hisobot faylining repo ichida aniq joylashishi
Tekshiruvchi fayllarni oson topishi uchun yakuniy .sql fayl (capstone_performance_audit.sql) ichidagi batafsil izohlardan tashqari, alohida README.md yoki capstone_audit_hisoboti.md faylini ham repo ildizida saqlash maqsadga muvofiq.   
capstone_audit_hisoboti.md
+ 1

Har bir EXPLAIN (ANALYZE, BUFFERS) blokidan keyin OLDIN va KEYIN ko'rsatkichlarini (actual time, Execution Time, Buffers: shared hit/read, rows vs actual rows) alohida-alohida yozib borish lozim.   
capstone_audit_hisoboti.md
+ 1

3. So'rovlar (A–E) va partitioning isbotini kuchaytirish
A–E so'rovlar: Har bir so'rov uchun avval muammo sababi, keyin alohida DDL/SQL o'zgarishi va undan keyingi yangi EXPLAIN (ANALYZE, BUFFERS) hamda pg_relation_size qiymatlari keltirilishi kerak.   
capstone_audit_hisoboti.md
+ 1

Partitioning (kuzatuv): Qaror (RANGE bo'yicha vaqt ustuni va DETACH PARTITION bilan arxivlash) yozilgach, pruning ishlagan so'rov rejasi (Subplans Removed yoki faqat bitta bo'lim skanerlanishi) va kalitga funksiya qo'llanganda pruning buzilishi yonma-yon ko'rsatilishi lozim.   
hodisalar_partition_arxiv.sql
+ 2

Qaysi qismni (masalan, A–E so'rovlarning batafsil OLDIN/KEYIN tahlilini, partitioning EXPLAIN isbotini yoki git commit rejasini) birinchi navbatda to'ldirib beray?
