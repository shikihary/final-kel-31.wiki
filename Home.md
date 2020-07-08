## Design ERD:
![Design ERD](https://lh3.googleusercontent.com/tlMaDf3Gnjuv3XMmk8Sn0WE9QWsOyUrY6u_iQeM6cRKV5dpe-fRIrSY6rCyxpT1mt12MA5gyerwg9tDku0QBPZgbgvu7Ob3EwIrCbVkXmGsBteDJa1Y6GdhEFNgZEryN52CBntTPjUYfVeVE0FLe6ZVfhl3nsqhzdQ2tS-ETT37VpnydWhWyCBEF1Rjsf65N4P8QNZsM9HzXBmcVWL_tCSgy47L988aDSlaMNwbOJbVuUsvSi4b1Vx-vPsJzfVw1DDUb311azOSkpEIuFQFOGNjfpqEWMgrs6YFbwZht5F-kQ2cVilaKPBG69vK-a4sylPhldxOb0UMfTcv4L9EA_k-wPv-gcfoa5jGjZG97feGNCzyi5-TjxBNCTiQurUtJJHDNP9mAPgKgI3eonqf3703gzfv_6Gjx6K0fZbaEY4vzojGcnZt0uo-1NQnhNBNWDa-GOsvi-RSJyFwQxttTb03qE29nm3swpTn8sUorm5e2xTu_qJr3wnqfAfKIMaTqhJbnp7a9gaShaK2CDbPnYEm6ivvQLhlAJ-I45n8CtOlqRqQLXNxGcf5aIbUa0ef9iOAQ1jp3pMdihnV9fdHrVOkydQnsQgoPbwzX1EBrKNK8Kj2sj4Xpz4FDqZsBznJbfl25XNnrKBTA5Aq1DSMH3iti6a5_ITsmvTk89QDjiXO0HoK617Y4O-bHl-KR=w794-h549-no?authuser=0)
## Fitur Utama:
1. Pengguna dapat melihat & membuat pertanyaan baru yang terdiri dari: judul, isi pertanyaan, dan tag (memerlukan autentikasi).

2. Setiap pertanyaan memiliki penanda waktu (created_at, updated_at).

3. Setiap pengguna dapat memberikan jawaban pada sebuah pertanyaan (memerlukan autentikasi).

4. Setiap pertanyaan dan jawaban memiliki poin vote yang merepresentasikan tingkat ke-relevan-an sebuah pertanyaan dan penting untuk segera dijawab.

5. Setiap pengguna memiliki poin reputasi yang merepresentasikan tingkat kontribusi dalam forum tanya jawab.

6. Pengguna dapat memberikan komentar pada jawaban atau pertanyaan. (memerlukan autentikasi).

7. Pengguna dapat memberikan upvote, satu pengguna hanya boleh memberikan satu upvote. (memerlukan autentikasi).

8. Setiap pertanyaan atau jawaban yang di-upvote oleh pengguna lain maka pengguna yang membuat pertanyaan atau jawaban tersebut mendapatkan 10 poin reputasi.

9. Pengguna dapat memberikan downvote, ketika melakukan downvote maka pengguna tersebut dikurangi 1 poin reputasi.

10. Pembuat pertanyaan dapat menandai jawaban yang menurut dia paling tepat menyelesaikan masalahnya.

11. Setiap jawaban yang ditandai sebagai jawaban tepat maka pengguna yang membuat jawaban tersebut mendapatkan tambahan reputasi 15 poin.

12. Pengguna yang boleh downvote adalah pengguna dengan reputasi minimal 15 poin.
