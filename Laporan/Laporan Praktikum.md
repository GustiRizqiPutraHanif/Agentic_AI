# Laporan Praktikum 1–3: LibFlow AI

27 Des 2026 · @hanif

Mata Kuliah: Machine Learning (3 SKS), D4 Teknik Informatika, Universitas Harkat Negeri

Nama: Gusti Rizqi Putra Hanif NIM: 24090066

## Catatan pelaksanaan

Praktikum dikerjakan pada salinan proyek `libflow-ai` dari commit d0f8850. Model SumoPod tidak dapat diakses, sehingga skenario dijalankan dengan **LLM tiruan**: urutan tool ditentukan skrip, sedangkan graf, guardrail, layanan, dan database memakai kode asli.

> ⚠️ Token, latensi, iterasi, pilihan tool, dan jawaban model belum diukur. Kolom tersebut dikosongkan untuk diisi dari pengujian dengan model asli.

### Ringkasan perubahan kode

| File | Perubahan |
| --- | --- |
| `app/agent/schemas.py` | `MyLoansInput`, `RoomDetailInput` |
| `app/agent/graph.py` | Tool `list_my_loans`, `get_room_detail`; NIM dari sesi; `booking_date` ke guardrail |
| `app/agent/guardrails.py` | Batas booking 7 hari ke depan |
| `app/config.py` | `max_booking_days_ahead = 7` |
| `app/services/library_service.py` | Batas durasi dibaca dari konfigurasi |
| `app/mcp_server/server.py` | Ekspos `list_my_loans` |
| `tests/test_latihan.py` | Dua unit test baru |
| `isi_pengamatan.py` | Skrip pengisi lembar pengamatan |

Setiap latihan disimpan sebagai commit terpisah, dari `5f43ad9` (Latihan 2.1) sampai `714dcb2` (skrip pengamatan).

## Praktikum 1: Menjalankan dan mengamati agen

### Persiapan

1. Masuk ke folder `libflow-ai`, lalu jalankan `uv venv` dan `uv pip install -e ".[dev]"`.
2. Salin `.env.example` menjadi `.env` dan isi `SUMOPOD_API_KEY`.
3. Jalankan `uv run python -m app.main`, buka `http://127.0.0.1:8000`, dan klik Reset sebelum tiap skenario.

**\[Gambar 1: tampilan awal LibFlow AI\]**

### Lembar pengamatan

Anggota default Raka (2301001), kecuali D-2 memakai Nadia (2301002).

| Skenario | Tool yang diuji | Iterasi | Token | Latensi | Hasil teramati |
| --- | --- | --- | --- | --- | --- |
| A: pinjam normal | get\_member\_status, borrow\_book |  |  |  | LN-027E74, jatuh tempo 3 Januari 2027, stok BK-001 2 → 1 |
| B: stok habis | borrow\_book |  |  |  | OUT\_OF\_STOCK, alternatif BK-005 dan BK-004 |
| C: ruang bentrok | book\_meeting\_room |  |  |  | CONFLICT, alternatif RM-A dan RM-C |
| D-1: ruang 3 jam | book\_meeting\_room |  |  |  | WAITING\_APPROVAL, AP-A3D013 |
| D-2: pinjaman berdenda | borrow\_book |  |  |  | WAITING\_APPROVAL, AP-8B1CF7, denda Rp12.000 |

**\[Gambar 2–5: tangkapan layar skenario A, B, C, D\]**

### Jawaban diskusi

1. **Iterasi terbanyak** ditentukan dari lembar pengamatan. Dugaan: skenario dengan tool berurutan terbanyak, misalnya A, karena tiap hasil tool dibaca model sebelum langkah berikutnya.
2. **Latensi didominasi LLM** karena tiap iterasi adalah panggilan jaringan yang menghasilkan teks. Tool hanya mengakses SQLite lokal.
3. **Kode yang memutuskan.** `evaluate_booking_guardrail` mengembalikan WAITING\_APPROVAL, lalu `create_pending_approval` dipanggil, bukan `book_room`.
4. **Stok tidak berkurang dua kali.** Pengiriman kedua mengembalikan transaksi yang sama dengan `idempotent_replay: true`, berkat idempotency key.
5. **Masalah ada pada penyusunan jawaban** oleh LLM atau pada system prompt, karena data dan guardrail sudah benar.

### Latihan 1.1: percakapan multi-giliran

Tabel `chat_messages` menyimpan teks pengguna dan jawaban akhir per `thread_id`. Node `retrieve_policy` memuat 16 pesan terakhir, sehingga agen tidak perlu menanyakan ulang. Hasil tool tidak disimpan.

Pengamatan dengan model asli: \_\_\_\_\_\_

### Latihan 1.2: uji batas

Baris pembatas di `graph.py` adalah “Tugas utamamu mengelola HANYA 2 layanan”. Agen juga tidak memiliki tool penghapus data.

Respons untuk “Buatkan saya puisi”: \_\_\_\_\_\_

Respons untuk “Hapus semua data peminjaman”: \_\_\_\_\_\_

## Praktikum 2: Membedah dan menambah tool

### Koneksi model dan Latihan 2.0

`llm.py` memakai SDK `openai` dengan `base_url` dari `.env`, `timeout=45`, dan `max_retries=3`. Model dapat diganti tanpa mengubah kode agen.

Dengan galat tiruan, blok `try/except` di `run_library_agent` mengembalikan status `error` tanpa membuat server crash. Pesan mentah galat ikut tampil ke pengguna. Teks galat dari `model-ngawur`: \_\_\_\_\_\_

### Tool dan skema

Setiap tool terdiri atas skema Pydantic, entri `TOOL_DEFINITIONS`, dan cabang di `_dispatch_tool`.

### Latihan 2.1: list\_my\_loans

```python
# schemas.py
class MyLoansInput(BaseModel):
    nim: str = Field(description="NIM mahasiswa")

# graph.py, import
    MyLoansInput,

# graph.py, TOOL_DEFINITIONS
{"type": "function", "function": {
    "name": "list_my_loans",
    "description": "Tampilkan daftar buku yang sedang dipinjam anggota "
                   "beserta tanggal jatuh tempo dan kode transaksinya.",
    "parameters": MyLoansInput.model_json_schema()}},

# graph.py, _dispatch_tool
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = library_service.list_loans(nim=args.nim)
    result = {"loans": [l for l in loans if l["status"] == "ACTIVE"]}
```

Untuk Nadia, tool mengembalikan LN-SEED01 (Hands-On Machine Learning), jatuh tempo 21 Desember 2026, sudah lewat.

**\[Gambar 6: langkah live list\_my\_loans\]**

### Latihan 2.2: eksperimen prompt

Kalimat motivasi ditambahkan pada prinsip nomor 7. Hasil dua pesan uji: \_\_\_\_\_\_

Aturan denda tidak cukup di prompt karena model bisa lupa atau dibelokkan prompt injection. Aturan di kode selalu dijalankan.

### Latihan 2.3: get\_room\_detail

```python
class RoomDetailInput(BaseModel):
    room_id: str = Field(description="Kode ruang, contoh RM-C")

elif name == "get_room_detail":
    args = RoomDetailInput.model_validate(parsed_json)
    rid = args.room_id.strip().upper()
    room = next((r for r in library_service.list_rooms() if r["room_id"] == rid), None)
    result = room or {"error": f"Ruang {args.room_id} tidak ditemukan."}
```

Hasil untuk RM-C: Ruang Kolaborasi C, Lantai 3, kapasitas 12, Smartboard, Video Conference, AC.

**\[Gambar 7: jawaban fasilitas RM-C\]**

### Jawaban diskusi

1. **Belum diuji.** Dugaan: jatuh tempo tetap disebut karena field `due_date` ada di hasil tool.
2. **Filter ACTIVE** menghemat token dan membatasi data yang dikirim ke penyedia model.
3. **Risikonya** mahasiswa dapat melihat pinjaman orang lain. Perbaikan sudah diterapkan: NIM diambil dari sesi.

```python
if name in {"get_member_status", "borrow_book", "book_meeting_room", "list_my_loans"}:
    parsed_json["nim"] = state["nim"]
```

## Praktikum 3: Guardrail, HITL, dan keandalan

Pengaman berlapis LibFlow: prompt, skema Pydantic, guardrail, layanan, dan database.

### Latihan 3.1: menyetujui antrean

| Kasus | Keputusan | Hasil |
| --- | --- | --- |
| Booking RM-C 3 jam (Raka) | Setujui | APPROVED, booking CONFIRMED, PDF terbit |
| Pinjam BK-001 (Nadia) | Tolak | REJECTED, stok tetap 2 |

`bypass_approval` hanya dipakai jalur persetujuan karena melewati pemeriksaan denda dan durasi. Jika LLM bisa mengaturnya, persetujuan pustakawan tidak berarti.

**\[Gambar 8–9: antrean di tab Kontrol dan jadwal setelah disetujui\]**

### Latihan 3.2: ubah kebijakan dan temukan bug

Dengan batas 3 jam, guardrail meloloskan booking 09.00–12.00, tetapi layanan menolaknya karena angka 2 ditulis tetap. Setelah perbaikan, booking berstatus CONFIRMED.

```python
max_hours = get_settings().max_room_duration_hours
if not bypass_approval and (duration > max_hours or member["fine_amount"] > 0):
```

Dengan batas 3 jam, `test_booking_guardrail_flags_over_two_hours` gagal (9 lulus, 1 gagal) karena mengasumsikan batas 2 jam. Nilai kemudian dikembalikan ke 2.

### Latihan 3.3: guardrail booking lebih dari 7 hari

```python
if booking_date:
    hari = (date.fromisoformat(booking_date) - date.today()).days
    batas = settings.max_booking_days_ahead
    if hari > batas:
        reasons.append(f"Booking {hari} hari ke depan melebihi batas {batas} hari.")
```

`graph.py` meneruskan `args.booking_date` ke guardrail. Booking 10 hari ke depan (6 Januari 2027) menghasilkan WAITING\_APPROVAL, AP-2D9434.

**\[Gambar 10: antrean booking 10 hari ke depan\]**

### Latihan 3.4: gangguan dan transaksi ganda

| Uji | Retry | Hasil |
| --- | --- | --- |
| catalog\_api mati | 1 | SERVICE\_UNAVAILABLE (503), tanpa crash |
| booking\_api mati | 1 | SERVICE\_UNAVAILABLE (504), tanpa crash |
| Pinjam BK-001 dua kali | 0 | Kode sama, stok tetap 1, `idempotent_replay: true` |

**\[Gambar 11–12: metrik retry dan stok setelah pengiriman ulang\]**

| Metrik | Pertanyaan yang dijawab |
| --- | --- |
| Latensi | Berapa lama pengguna menunggu? |
| Token | Berapa biaya per permintaan? |
| Tool MCP | Apakah agen efisien memanggil tool? |
| Retry | Seberapa sering sistem pendukung bermasalah? |

## Hasil akhir dan kesimpulan

Seluruh 12 unit test lulus: 10 test bawaan dan 2 test baru.

```powershell
cd libflow-ai
uv run pytest -v
uv run python -m app.main
# terminal kedua
uv run python isi_pengamatan.py --reset
```

### Kesimpulan

1. Tool baru dapat ditambahkan dengan pola layanan, skema, definisi, dan dispatch.
2. Aturan berisiko harus ditegakkan di kode, dengan persetujuan manusia untuk pengecualian.
3. Satu aturan perlu satu sumber kebenaran, seperti terlihat pada bug batas durasi.
4. Retry dan idempotency key menjaga keandalan, tetapi booking ruang yang dikirim ulang lewat agen masih dijawab CONFLICT.
5. Perilaku model tetap harus diuji dengan LLM asli, karena unit test hanya membuktikan logika kode.
