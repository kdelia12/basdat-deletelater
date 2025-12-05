# Ringkasan Materi SQL (berdasarkan folder `materi`)

Setiap bab berisi topik dan perintah SQL kunci, disertai contoh yang memakai skema `umkm` dari `umkm.ddl`/`umkm.sql`.

## Bab 1 – SQL Environment
- Topik/perintah: koneksi Apex/Oracle, cek katalog (`USER_TABLES`, `DICTIONARY`), konsep schema, dasar `CREATE TABLE`.
- Contoh UMKM:
```sql
SELECT table_name FROM user_tables ORDER BY table_name;
CREATE TABLE tmp_demo (id NUMBER, nama VARCHAR2(50));
DROP TABLE tmp_demo;
```

## Bab 2 – RDBMS & Kategori SQL
- Topik/perintah: DDL (`CREATE/ALTER/DROP/RENAME/TRUNCATE`), DML (`INSERT/UPDATE/DELETE/MERGE`), TCL (`COMMIT/ROLLBACK/SAVEPOINT`), DCL (`GRANT/REVOKE`), aturan penamaan.
- Contoh UMKM:
```sql
ALTER TABLE umkm ADD (website VARCHAR2(100));
RENAME umkm TO umkm_usaha;
TRUNCATE TABLE produk; -- hati-hati: hapus semua baris

MERGE INTO umkm u
USING (SELECT 'U009' id_umkm, 'Outlet Baru' nama_usaha, 'Retail' jenis_usaha,
              SYSDATE tahun_berdiri, 'Sudah Berizin' status_izin, 1000000 omzet_tahunan FROM dual) s
ON (u.id_umkm = s.id_umkm)
WHEN MATCHED THEN UPDATE SET u.nama_usaha = s.nama_usaha
WHEN NOT MATCHED THEN INSERT VALUES (s.id_umkm, s.nama_usaha, s.jenis_usaha, s.tahun_berdiri, s.status_izin, s.omzet_tahunan);

SAVEPOINT sebelum_uji;
ROLLBACK TO sebelum_uji;
COMMIT;
-- GRANT SELECT ON umkm_usaha TO user_lain;
-- REVOKE SELECT ON umkm_usaha FROM user_lain;
```

## Bab 3 – Input Data
- Topik/perintah: `SELECT *`, proyeksi kolom, seleksi baris, `ORDER BY` ASC/DESC, `INSERT ... VALUES`, `INSERT ... SELECT`, `CREATE TABLE ... AS SELECT` (copy table), import/export (SQL Script).
- Contoh UMKM:
```sql
CREATE TABLE produk_copy AS SELECT * FROM produk WHERE 1 = 0;
INSERT INTO produk_copy VALUES ('PR011','Paket Promo', 'Makanan', 30000, 10, 'U001');
INSERT INTO produk_copy (id_produk, nama_produk, kategori, harga, stock, umkm_id_umkm)
SELECT id_produk || '_X', nama_produk, kategori, harga+5000, stock, umkm_id_umkm FROM produk;
SELECT nama_produk, harga FROM produk_copy ORDER BY harga DESC;
```

## Bab 4 – Baris & Kolom
- Topik/perintah: alias kolom/tabel, konkatenasi `||`, literal, `DISTINCT`, `WHERE`, operator perbandingan (=, <, >, <=, >=, <>), `BETWEEN`, `IN/NOT IN`, `LIKE` + `ESCAPE`, `IS NULL/IS NOT NULL`, operator logika (AND/OR/NOT), precedence.
- Contoh UMKM:
```sql
SELECT DISTINCT jenis_usaha FROM umkm;
SELECT nama_produk || ' (' || kategori || ')' AS label
FROM produk
WHERE harga BETWEEN 20000 AND 80000
  AND kategori IN ('Makanan','Kerajinan')
  AND nama_produk LIKE 'G%';
SELECT * FROM penduduk WHERE email IS NULL OR hp IS NOT NULL;
SELECT * FROM penduduk WHERE nama LIKE '%\\_%' ESCAPE '\\';
```

## Bab 5 – Update Data
- Topik/perintah: `UPDATE` satu/lebih kolom, `DELETE`, subquery di `UPDATE`/`DELETE`, klausa `WHERE`, constraint errors, `SELECT ... FOR UPDATE`, contoh tanpa `WHERE` (bahaya).
- Contoh UMKM:
```sql
UPDATE produk SET stock = stock - 1 WHERE id_produk = 'PR001';
DELETE FROM transaksi_detail WHERE id_transaksi = 'TR999'; -- contoh
SELECT * FROM produk WHERE id_produk = 'PR001' FOR UPDATE;
ROLLBACK;

UPDATE penduduk p
SET email = (SELECT 'user'||ROWNUM||'@mail.com' FROM dual)
WHERE p.nik = '3201012801850001';

DELETE FROM penduduk
WHERE umkm_id_umkm IN (SELECT id_umkm FROM umkm WHERE status_izin = 'Proses Perizinan');
```

## Bab 6 – Function (Part 1)
- Topik/perintah: fungsi karakter (LOWER, UPPER, INITCAP, CONCAT, SUBSTR, LENGTH, INSTR, LPAD/RPAD, TRIM, REPLACE), tabel `DUAL`, variabel substitusi.
- Contoh UMKM:
```sql
SELECT INITCAP(nama_usaha) AS nama_rapi,
       SUBSTR(nik, 1, 4) AS kode_area,
       LENGTH(email) AS panjang_email
FROM penduduk;
SELECT RPAD(nama_produk, 20, '.') AS label FROM produk;
SELECT REPLACE(kategori, 'a', '*') FROM produk;
```

## Bab 7 – Function (Part 2)
- Topik/perintah: fungsi angka (ROUND, TRUNC, MOD), fungsi tanggal (SYSDATE, MONTHS_BETWEEN, ADD_MONTHS, NEXT_DAY, LAST_DAY, ROUND/TRUNC tanggal), konversi data eksplisit (TO_CHAR/TO_NUMBER/TO_DATE) + format model RR/YY.
- Contoh UMKM:
```sql
SELECT id_umkm,
       ROUND(omzet_tahunan/12) AS estimasi_omzet_bulan,
       TO_CHAR(tahun_berdiri, 'YYYY') AS tahun_berdiri
FROM umkm;

SELECT id_program,
       MONTHS_BETWEEN(tanggal_selesai, tanggal_mulai) AS durasi_bulan,
       TO_CHAR(tanggal_mulai, 'DD-Mon-YYYY') AS mulai_fmt
FROM program_bantuan;

SELECT MOD(stock, 2) AS stok_ganjil_genap FROM produk;
SELECT TO_DATE('27-Oct-95', 'DD-Mon-RR') AS interpretasi_rr FROM dual;
```

## Bab 8 – Function (Part 3)
- Topik/perintah: nested function, fungsi null (NVL, NVL2, NULLIF, COALESCE), ekspresi kondisional (`CASE` ANSI, `DECODE` Oracle).
- Contoh UMKM:
```sql
SELECT nama,
       NVL(email, 'belum_ada') AS email_safe,
       CASE
         WHEN omzet_tahunan >= 100000000 THEN 'besar'
         WHEN omzet_tahunan >= 50000000 THEN 'menengah'
         ELSE 'kecil'
       END AS kategori_omzet
FROM umkm u LEFT JOIN penduduk p ON u.id_umkm = p.umkm_id_umkm;

SELECT last_name,
       DECODE(jenis_usaha,
              'Retail','Ritel',
              'Kuliner','Makan',
              'Lain') AS alias_usaha
FROM umkm;

SELECT NULLIF(LENGTH(nama_produk), LENGTH(kategori)) AS beda_panjang
FROM produk;
```

## Bab 9 – Group Function
- Topik/perintah: agregat (COUNT, SUM, AVG, MIN, MAX, VARIANCE, STDDEV), `GROUP BY`, aturan kolom non-agregat di SELECT, `HAVING`, `ORDER BY`.
- Contoh UMKM:
```sql
SELECT kategori, AVG(harga) AS rata_harga, SUM(stock) AS total_stock
FROM produk
GROUP BY kategori
HAVING COUNT(*) > 1
ORDER BY rata_harga DESC;

SELECT umkm_id_umkm, COUNT(*) AS jml_transaksi, SUM(total_harga) total
FROM transaksi
GROUP BY umkm_id_umkm
HAVING SUM(total_harga) > 100000;
```

## Bab 10 – Operator Set & Ringkasan Lanjutan
- Topik/perintah: operator set (`UNION/UNION ALL/INTERSECT/MINUS`), agregasi lanjutan `ROLLUP`, `CUBE`, `GROUPING SETS`, fungsi `GROUPING`.
- Contoh UMKM:
```sql
SELECT id_umkm FROM umkm
MINUS
SELECT DISTINCT umkm_id_umkm FROM produk;

SELECT umkm_id_umkm, SUM(keuntungan) AS total_keuntungan
FROM laporan_keuangan
GROUP BY ROLLUP (umkm_id_umkm);

SELECT id_umkm AS id, nama_usaha AS nama, 'UMKM' AS tipe FROM umkm
UNION ALL
SELECT nik, nama, 'PENDUDUK' FROM penduduk;

SELECT umkm_id_umkm, bulan, SUM(keuntungan) AS tot
FROM laporan_keuangan
GROUP BY GROUPING SETS ((umkm_id_umkm, bulan), (umkm_id_umkm), ());
```

## Bab 11 – SubQuery
- Topik/perintah: subquery satu baris (>, <, =), multi-baris (IN/ANY/ALL), `EXISTS/NOT EXISTS`, subquery berkorelasi, subquery di `HAVING`, klausa `WITH` (CTE).
- Contoh UMKM:
```sql
SELECT nama_usaha, omzet_tahunan
FROM umkm
WHERE omzet_tahunan > (SELECT AVG(omzet_tahunan) FROM umkm);

SELECT nama_usaha
FROM umkm
WHERE id_umkm IN (SELECT umkm_id_umkm FROM relation_6 WHERE program_bantuan_id_program = 'P003');

SELECT * FROM produk
WHERE harga < ANY (SELECT harga FROM produk WHERE kategori = 'Pakaian');

SELECT u.nama_usaha
FROM umkm u
WHERE EXISTS (SELECT 1 FROM produk p WHERE p.umkm_id_umkm = u.id_umkm);

WITH besar AS (
  SELECT id_umkm FROM umkm WHERE omzet_tahunan > 100000000
)
SELECT * FROM laporan_keuangan WHERE umkm_id_umkm IN (SELECT id_umkm FROM besar);
```

## Bab 12 – Join (Multiple Table)
- Topik/perintah: ANSI join (`NATURAL`, `USING`, `ON`), `CROSS JOIN`, `INNER/LEFT/RIGHT/FULL OUTER`, non-equijoin (`BETWEEN` di ON), self join, join Oracle lama dengan `(+)`, kueri hierarkis (`START WITH / CONNECT BY`), alias tabel.
- Contoh UMKM:
```sql
SELECT u.nama_usaha, p.nama_produk, p.harga
FROM umkm u
JOIN produk p ON u.id_umkm = p.umkm_id_umkm;

SELECT t.id_transaksi, r.program_bantuan_id_program
FROM transaksi t
JOIN relation_6 r USING (umkm_id_umkm);

SELECT u.id_umkm, a.id_asosiasi FROM umkm u CROSS JOIN asosiasi_umkm a;

SELECT u.id_umkm, p.nama_produk
FROM umkm u LEFT JOIN produk p ON u.id_umkm = p.umkm_id_umkm;

SELECT p.id_produk, t.id_transaksi
FROM produk p FULL OUTER JOIN transaksi_detail td ON p.id_produk = td.id_produk;

SELECT p.nama_produk, g.grade_level
FROM produk p
JOIN job_grades g ON (p.harga BETWEEN g.lowest_sal AND g.highest_sal);

SELECT u.id_umkm, p.nama_produk
FROM umkm u, produk p
WHERE u.id_umkm = p.umkm_id_umkm(+);

-- Self join & hierarkis contoh konseptual (aktifkan jika ada struktur parent-child)
-- START WITH ... CONNECT BY PRIOR ...
```

> Catatan: Query di atas adalah contoh; sesuaikan dengan kebutuhan dan jalankan pada skema `umkm` sesuai hak akses dan data yang tersedia.

