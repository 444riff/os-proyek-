# Prediksi 3.2

Prediksi CPU dibatasi 0,5:
Program tetap berjalan sampai selesai, tidak gagal. Loop tetap 5 detik, tapi jatah CPU-nya separuh, jadi hitungan turun sekitar separuh dibanding --cpus=1. Memori tetap naik sampai 400 MB karena batas CPU tidak mengatur memori.

Prediksi memori dibatasi 128 MB:
Program mati sekitar 120 MB dengan exit code 137 dan OOM=true. Memori tidak bisa diperlambat seperti CPU, jadi saat melewati batas, kernel mengirim SIGKILL.

# Hasil 3.3
- --memory=128m: berhenti di 120 MB, exit=137 OOM=true
