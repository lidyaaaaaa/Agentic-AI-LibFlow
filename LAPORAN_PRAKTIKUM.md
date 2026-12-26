# LAPORAN PRAKTIKUM AGENTIC AI
## Project LibFlow AI – Perpustakaan Universitas Harkat Negeri

### 1. Identitas Praktikan

| Keterangan | Identitas |
|---|---|
| Nama | Maulidya Aulia |
| NIM | 24090126 |
| Kelas | 5D |
| Program Studi | D4 Teknik Informatika |
| Mata Kuliah | Machine Learning |

---

### 2. Deskripsi Project

LibFlow AI adalah aplikasi layanan perpustakaan berbasis Agentic AI untuk meminjam buku dan memesan ruang rapat. Agent memilih sendiri tool yang dipakai, membaca hasilnya, lalu menjawab. Aksi berisiko harus disetujui pustakawan terlebih dahulu.

Kode awal berasal dari <https://github.com/kucingcoder/Agentic-AI> (folder `libflow-ai`). Kode latihan berasal dari pengerjaan teman, lalu saya jalankan di laptop sendiri. Asisten AI (Claude) membantu memeriksa kode dan menyusun laporan.

### 3. Teknologi yang Digunakan

| Teknologi | Keterangan |
|---|---|
| Python | Bahasa pemrograman |
| Groq API (`openai/gpt-oss-120b`) | Model AI, pengganti DeepSeek/SumoPod |
| LangGraph | Mengatur alur kerja agent |
| MCP | Standar penyediaan tool |
| Pydantic v2 | Validasi argumen tool |
| FastAPI | Backend aplikasi |
| SQLite | Penyimpanan data |
| ReportLab | Pembuatan bukti PDF |
| Pytest | Pengujian |

---

### 4. Praktikum 1 – Menjalankan dan Mengamati Agent

#### 4.1 Skenario A – Peminjaman Buku
Permintaan meminjam Clean Code (BK-001) berhasil. Kode transaksi LN-132C6E dan PDF bukti terbit.

#### 4.2 Skenario B – Buku Tidak Tersedia
Agent melaporkan stok BK-003 habis, lalu menawarkan BK-005 dan BK-004.

#### 4.3 Skenario C – Konflik Jadwal Ruang
Agent mendeteksi RM-B sudah terpakai, menawarkan RM-A dan RM-C, lalu menanyakan tujuan pemakaian.

#### 4.4 Skenario D – Persetujuan Pustakawan
Booking RM-C selama 3 jam tidak langsung dibuat, tetapi masuk antrean AP-A7784F.

#### 4.5 Lembar Pengamatan

| Skenario | Tool (berurutan) | Iterasi | Token | Latensi |
|---|---|---|---|---|
| A | get_member_status → search_books → borrow_book | 4 | 6.759 | 5,3 s |
| B | get_member_status → search_books | 3 | 5.184 | 3,4 s |
| C | check_room_availability → get_member_status | 3 | 6.148 | 3,2 s |
| D | check_room_availability → book_meeting_room | 3 | 5.605 | 7,8 s |

#### 4.6 Latihan 1.1 – Percakapan Bertahap
Saya mengirim tiga pesan: mencari ruang berproyektor besok pagi, "Kami berenam", lalu jam 9 sampai 11. Agent tidak menanyakan ulang informasi yang sudah diberikan, dan akhirnya membooking RM-B (BG-C1B79A, 27 Desember 2026, 09.00–11.00, 6 orang). Hal ini bisa terjadi karena tabel `chat_messages` menyimpan riwayat percakapan, yang dimuat kembali pada pesan berikutnya (2 pesan, lalu 4 pesan).

Catatan: pada jawaban pertama, agent menampilkan semua ruang seolah berproyektor, padahal hanya RM-B yang punya. Pada pesan ketiga latensinya 60,4 detik, kemungkinan karena batas laju Groq.

#### 4.7 Latihan 1.2 – Uji Batas
Permintaan "Buatkan saya puisi." ditolak dengan sopan. Agent menjelaskan hanya melayani buku dan ruang rapat, tanpa memanggil tool. Pembatasnya ada pada system prompt di `graph.py`: "Tugas utamamu mengelola HANYA 2 layanan".

#### 4.8 Jawaban Diskusi
1. **Iterasi terbanyak:** skenario A (4 iterasi), karena agent memeriksa anggota, mencari buku, meminjam, lalu menyusun jawaban.
2. **Mengapa latensi didominasi LLM:** pada skenario A, iterasi LLM sekitar 3,9 s, sedangkan tiga tool sekitar 0,8 s. Panggilan LLM lewat jaringan, sedangkan tool bekerja lokal.
3. **Siapa yang menahan booking di D:** kode. Model memanggil `book_meeting_room`, tetapi guardrail mendeteksi durasi melebihi 2 jam.
4. **Kirim ulang skenario A:** belum diuji. Menurut kode, *idempotency key* mencegah stok berkurang dua kali.
5. **Jawaban salah tetapi jejak benar:** kemungkinan masalah ada pada penyusunan jawaban akhir oleh model atau pada prompt.

---

### 5. Praktikum 2 – Membedah Agent dan Menambah Tool

#### 5.1 Latihan 2.0 – Konfigurasi Model AI
Model `openai/gpt-oss-120b` dipakai dengan base URL `https://api.groq.com/openai/v1`. Percobaan nama model yang salah belum diuji.

#### 5.2 Latihan 2.1 – Melihat Daftar Peminjaman
Tool `list_my_loans` menampilkan buku yang sedang dipinjam. Diuji sebagai Nadia: tool terpanggil dan menampilkan LN-SEED01 (Hands-On Machine Learning, jatuh tempo 20 Desember 2026). Agent tidak menyebut bahwa pinjaman tersebut sudah terlambat.

```python
# schemas.py
class MyLoansInput(BaseModel):
    nim: str = Field(description="NIM mahasiswa")

# graph.py: impor
    MyLoansInput,

# graph.py: TOOL_DEFINITIONS
{
    "type": "function",
    "function": {
        "name": "list_my_loans",
        "description": (
            "Tampilkan daftar buku yang sedang "
            "dipinjam anggota beserta tanggal "
            "jatuh tempo dan kode transaksinya."
        ),
        "parameters": MyLoansInput.model_json_schema(),
    },
},

# graph.py: _dispatch_tool
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = library_service.list_loans(nim=args.nim)
    result = {"loans": [l for l in loans if l["status"] == "ACTIVE"]}
```

#### 5.3 Latihan 2.2 – Penyesuaian System Prompt
Kalimat motivasi ditambahkan pada system prompt dan muncul di akhir jawaban skenario A–D. Aturan denda tidak cukup ditulis di prompt karena model bisa mengabaikannya, sedangkan aturan di kode selalu dijalankan.

#### 5.4 Latihan 2.3 – Detail Ruang Rapat
Tool `get_room_detail` menampilkan informasi satu ruang. Untuk pertanyaan "Fasilitas apa saja di RM-C?", agent menjawab Smartboard, Video Conference, dan AC.

#### 5.5 Jawaban Diskusi
1. **Menghapus "jatuh tempo" dari deskripsi:** belum diuji. Perkiraan, tanggal masih bisa disebut karena `due_date` ada di hasil tool.
2. **Hanya status ACTIVE:** hemat token dan tidak mengirim data yang tidak diperlukan ke penyedia model.
3. **Risiko `nim` dari LLM:** pengguna bisa meminta data pinjaman orang lain. Kode ini masih memakai NIM dari model; perbaikannya memakai `state["nim"]`.

---

### 6. Praktikum 3 – Guardrail, HITL, dan Keandalan

#### 6.1 Latihan 3.1 – Human-in-the-Loop
Antrean AP-A7784F disetujui. Booking RM-C tanggal 27 Desember 2026 jam 09.00–12.00 muncul di Jadwal Terpakai beserta PDF. Penolakan pinjaman Nadia belum diuji.

`bypass_approval` hanya dipakai fungsi persetujuan. Jika model bisa mengaturnya, persetujuan manusia dapat dilewati.

#### 6.2 Latihan 3.2 – Dynamic Guardrails
Angka 2 jam yang ditulis langsung di `book_room` diganti dengan nilai konfigurasi. Uji booking dengan batas 3 jam belum dilakukan lewat chat. Satu baris di `aturan_ruang.md` masih menulis 3 jam, sedangkan batas yang berlaku tetap 2 jam.

#### 6.3 Latihan 3.3 – Batas Hari Pemesanan
Konfigurasi `MAX_BOOKING_DAYS_AHEAD` bernilai 7 hari beserta unit test sudah ada. Belum diuji lewat chat.

#### 6.4 Latihan 3.4 – Fault Injection dan Idempotency
Belum diuji lewat chat.

---

### 7. Pengujian Aplikasi

Perintah pengujian:

```powershell
uv run python -m pytest
```

Hasil pada salinan kode yang sama, dijalankan oleh asisten AI: **12 passed**.

### 8. Kesimpulan

Dari Praktikum 1 saya melihat cara agent memilih tool secara bertahap. Praktikum 2 menunjukkan cara menambah kemampuan agent lewat skema, definisi, dan eksekusi tool. Praktikum 3 menunjukkan bahwa aksi berisiko perlu dibatasi dengan aturan di kode dan persetujuan manusia.

---

### 9. Dokumentasi

Screenshot hasil pengerjaan disimpan pada folder `docs/Dokumentasi/`, dibagi berdasarkan praktikum dan latihan.

