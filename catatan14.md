# Catatan Tugas 14

## 1. Matriks akses (berkas.txt)

| Subjek | Sebelum (baca / tulis) | Sesudah (baca / tulis) |
|---|---|---|
| pemilik | ya / ya | ya / ya |
| rekan | tidak / tidak | ya / tidak |
| orang_lain | tidak / tidak | tidak / tidak |

## 2. Uji container

| Uji | Sebelum | Sesudah |
|---|---|---|
| pengguna | uid=0 (root) | uid=1000 |
| menulis /etc | berhasil | Read-only file system |
| CapEff | 00000000a80425fb | 0000000000000000 |
| NoNewPrivs | 0 | 1 |
| model menjawab | ya | ya (64,4 token per detik) |

Jaringan tertutup: getent menghasilkan "tanpa-internet", dan model tetap menjawab dari dalam container. ukur.py tidak bisa dipakai karena port tidak terbuka.

## 3. Tindakan dan prinsip keamanan

| Opsi | Mencegah | Prinsip |
|---|---|---|
| --user 1000:1000 | proses yang dibobol langsung punya hak root | hak seminimal mungkin |
| --read-only + --tmpfs /tmp | penyerang mengubah berkas sistem | kurangi permukaan serangan |
| --cap-drop ALL | memakai kemampuan khusus kernel | hak seminimal mungkin |
| no-new-privileges | menaikkan hak lewat program setuid | cegah eskalasi hak |
| --pids-limit 100 | fork bomb | batasi sumber daya |
| --internal | mengirim data keluar | pertahanan berlapis |

## 4. Pertanyaan analisis

1. ACL vs chmod: chmod hanya punya tiga golongan: pemilik, grup, dan lainnya.
ACL bisa memberi hak ke satu pengguna tertentu, misalnya rekan hanya boleh baca, tanpa mengubah hak orang lain.

2. Apa yang dicegah tiap opsi: --user: penyerang tidak langsung jadi root. --read-only: berkas sistem tidak bisa diubah. --cap-drop ALL: tidak ada kemampuan khusus kernel. no-new-privileges: tidak bisa menaikkan hak. --pids-limit: mencegah fork bomb.

3. Ancaman yang tersisa: Container dan komputer berbagi kernel, jadi kerentanan kernel (container escape) belum tertutup.
Folder /data masih bisa ditulis, jadi datanya tetap bisa dirusak.
Model atau pustaka yang dimuat bisa berbahaya.
