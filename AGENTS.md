# Animasi 2.5D: petunjuk untuk asisten AI

Repo ini berisi skill untuk membuat short animasi kartun 2.5D. Yang bisa kamu lakukan dengannya:

**Membuat film.** Kalau kamu hanya diberi link, clone dulu seluruh repo ini ke komputer pengguna; mesin, tekstur, dan alatnya tidak bisa dipakai dari halaman web. Kalau clone-nya sudah ada, `git pull` dulu. Lalu baca `plugins/animation-2-5d/skills/animation-2-5d/SKILL.md` sampai habis dan ikuti mulai dari bagian Pembuka, dengan `SKILL` = folder berkas itu. Film dibuat di folder proyek di luar repo ini. Urutan kerjanya diatur `flow.py`:

```
python3 plugins/animation-2-5d/skills/animation-2-5d/scripts/flow.py    # sebelum ada proyek
python3 tools/flow.py                                                   # di folder proyek, di awal setiap giliran
```

**Balasan pertamamu selalu berisi formulir karakter** yang dicetak perintah pertama, apa pun yang diminta pengguna, kecuali ia melampirkan `main-character.js`. Kirim, lalu tunggu. Tokoh utama digambar dari jawabannya di `main-character.js`; jangan mengisinya sendiri dan jangan memakai tokoh bawaan. Semua alat gambar terkunci sampai pengguna menyetujui karakternya.

Kerjakan hanya tahap yang ditampilkan. Kalau tertulis BERHENTI, akhiri giliranmu dan tunggu jawaban pengguna. Jangan menulis mesin animasi sendiri, memakai generator gambar, atau membuat suara sendiri.

**Memasang skill.** `python3 install.py` untuk Codex, Gemini CLI, Antigravity, dan OpenCode. Claude memakai cara di `README.md`.

**Mengubah skill.** Sesudah mengubah pengatur alur, jalankan `assets/tests/test-flow.py`. Sesudah mengubah mesin, pustaka tokoh, atau pemeriksa mutu, jalankan `assets/tests/test-qc.py`.

Di Windows, tulis `python` sebagai ganti `python3`. Pemakaian skill mengikuti `LICENSE`.
