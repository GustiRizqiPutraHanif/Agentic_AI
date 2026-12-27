# Praktikum Agentic AI — LibFlow AI
 
Repo praktikum **Machine Learning (3 SKS)** untuk modul **Praktikum Agentic AI — LibFlow AI** (Perpustakaan Universitas Harkat Negeri). Isinya kode aplikasi `libflow-ai` (model DeepSeek via **SumoPod**) beserta **laporan Praktikum 1–3**.
 
Kode sumber awal: [kucingcoder/Agentic-AI](https://github.com/kucingcoder/Agentic-AI).
 
## Struktur Repo
 
```text
Agentic-AI/
├── README.md
├── laporan/
│   ├── LAPORAN_PRAKTIKUM_1-3.md   # laporan Praktikum 1–3
│   └── gambar/                    # screenshot UI
└── libflow-ai/
    ├── app/                       # FastAPI, agen LangGraph, MCP, service, web UI
    ├── data/policy/               # aturan buku dan ruang (Markdown)
    ├── docs/                      # tech stack dan rundown
    ├── tests/                     # unit test (pytest)
    ├── isi_pengamatan.py          # pengisi lembar pengamatan Praktikum 1
    ├── .env.example               # salin menjadi .env
    ├── pyproject.toml
    └── uv.lock
```
 
## Hasil Praktikum
 
| Praktikum | Isi |
|---|---|
| 1 | Skenario pinjam normal, stok habis, ruang bentrok, dan persetujuan Pustakawan (HITL) |
| 2 | Tool baru `list_my_loans` dan `get_room_detail`; NIM diambil dari sesi, bukan dari LLM |
| 3 | Perbaikan batas durasi yang hardcode, guardrail booking > 7 hari, gangguan 503/504, idempotensi |
 
Skenario sudah diuji pada tingkat kode dengan LLM tiruan. Token, latensi, dan respons model asli belum diukur.
 
## Fitur Aplikasi
 
- **Chat**: pinjam buku dan booking ruang rapat, langkah agen tampil live, unduh PDF bukti.
- **Katalog**: stok buku, daftar ruang, dan jadwal terpakai.
- **Kontrol**: latensi, token, tool, retry, dan antrean Persetujuan Pustakawan.
- **Guardrail**: booking > 2 jam, booking > 7 hari ke depan, denda > Rp0, atau kuota 3 buku penuh masuk antrean persetujuan.
 
## Teknologi
 
FastAPI, LangGraph, MCP, Pydantic v2, SQLite, ReportLab, OpenAI SDK, rank-bm25. Lihat [`libflow-ai/docs/TECH_STACK.md`](libflow-ai/docs/TECH_STACK.md).
 
## Cara Menjalankan
 
Prasyarat: **Python 3.11+**, disarankan juga [`uv`](https://docs.astral.sh/uv/).
 
```powershell
cd libflow-ai
copy .env.example .env    # Linux/macOS: cp .env.example .env
```
 
Isi `.env`:
 
```env
SUMOPOD_BASE_URL=https://ai.sumopod.com/v1
SUMOPOD_API_KEY=<isi-api-key-sumopod>
DEEPSEEK_MODEL=deepseek-v4.1-flash-1017
APP_HOST=127.0.0.1
APP_PORT=8000
MAX_AGENT_STEPS=8
MAX_ROOM_DURATION_HOURS=2
MAX_FINE_AUTO_ALLOW=0
MAX_BOOKING_DAYS_AHEAD=7
```
 
Pasang dependensi dan jalankan server:
 
```powershell
# Dengan uv
uv venv
uv pip install -e ".[dev]"
uv run python -m app.main
 
# Tanpa uv
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
python -m app.main
```
 
Buka `http://127.0.0.1:8000`. Database dan data awal dibuat otomatis saat pertama kali dijalankan.
 
## Mengisi Lembar Pengamatan
 
Jalankan saat server menyala, di terminal kedua:
 
```powershell
uv run python isi_pengamatan.py --reset
```
 
Hasilnya tersimpan di `hasil_pengamatan.md`. Opsi `--reset` mengembalikan database ke kondisi awal.
 
## Menjalankan Test
 
```powershell
cd libflow-ai
uv run pytest
# tanpa uv: python -m pytest
```
 
Hasil: **12 passed** (10 test bawaan dan 2 test baru).
 
> Jangan mengunggah file `.env` ke GitHub karena berisi API key.

 
