Nama: Debora Bryllian Maharani Gultom
NIM : 09030582428068
kelas: TK2B

Praktikum 5 Job Control

1. Eksekusi seluruh profile yang ada :
a. Edit file profile /etc/profile dan tampilkan pesan sebagai berikut :
echo “Profile dari /etc/profile”
b. Asumsi nama anda stD02001, maka edit semua profile yang ada yaitu :
/home/stD02001/.bash_profile
/home/. stD02001/.bash_login
/home/mahasiswa/.profile
/home/mahasiswa/.bashrc
Ganti nama /home/mahasiswa dengan nama anda sendiri. Pada setiap
file tersebut, cantumkan instruksi echo, misalnya pada /home/ mahasiswa/.bash_profile :
echo “Profile dari .bash_profile”
Lakukan hal yang sama untuk file lainnya, sesuaikan tampilan dengan nama file yang bersangkutan.
$ su mahasiswa
$ exit
kemudian gunakan opsi – sebagai berikut :
$ su – mahasiswa
$ exit
Jelaskan perbedaan kedua utilitas tersebut.
![no1](https://github.com/user-attachments/assets/6133030e-e2bb-492d-9efc-d0be2fc22a59)
Perbedaanya : terletak pada bagaimana lingkungan pengguna dikonfigurasi setelah perpindahan, jika menggunakan su debora maka hanya berpindah ke pengguna tersebut tanpa mengubah lingkungan secara penuh, direktori kerja tetap di tempat sebelumnya dan variabel lingkungan seperti $PATH serta $HOME masih mengikuti pengguna sebelumnya, sedangkan jika menggunakan su - debora maka perpindahan dilakukan secara penuh seperti simulasi login baru, direktori kerja akan berubah ke /home/debora dan variabel lingkungan akan diperbarui sesuai dengan pengguna rastiayuwidianti.

2. Prompt String (PS)
a. Edit file .bash_profile, ganti prompt PS1 dengan ‘>’. Instruksi export diperlukan dengan parameter nama variable tersebut, agar perubahan variable PS1 dikenal oleh semua shell
PS1=‟> „
export PS1
b. Eksperimen hasil PS1 :
$ PS1=“! > “
69 > PS1=”\d > “
Mon Sep 23 > PS1=”\t > “
10:10:20 > PS1=”Saya=\u > “
Saya=mahasiswa > PS1=”\w >”
~ > PS1=\h >”

![no2](https://github.com/user-attachments/assets/a0faa4ed-82bc-433c-bd7c-fc3c51b4a508)

3. Logout
Edit file .bash_logout, tampilkan pesan dan tahan selama 5 detik, sebelum eksekusi logout
Echo “Terima kasih atas sesi yang diberikan”
Sleep 5
clear

![no3](https://github.com/user-attachments/assets/3bf4d63b-0971-4950-8bbb-5f722a219eae)

4. Bash script
a. Buat 3 buah script p1.sh, p2.sh, p3.sh dengan isi masing-masing :
p1.sh
#! /bin/bash
echo “Program p1”
ls –l
p2.sh
#! /bin/bash
echo “Program p2”
who
p3.sh
#! /bin/bash
echo “Program p3”
ps x
b. Jalankan script tersebut sebagai berikut :
$ ./p1.sh ; ./p3.sh ; ./p2.sh
$ ./p1.sh &
$ ./p1.sh $ ./p2.sh & ./p3.sh &
$ ( ./p1.sh ; ./p3.sh ) &

![no4](https://github.com/user-attachments/assets/c47a242e-71fc-4573-8cf3-a8a6368c1fb5)
![no4 (2)](https://github.com/user-attachments/assets/66343bcf-55ca-4268-8c59-607845c3584e)
![no4 (3)](https://github.com/user-attachments/assets/09b5d991-412b-434d-bd8a-e350904b9f00)
![no4 (4)](https://github.com/user-attachments/assets/35ffb464-c07b-4dea-a899-22f47eb5707d)
![no4 (5)](https://github.com/user-attachments/assets/118b57db-44ae-421d-9146-76bfd3392f87)

5. Jobs
a. Buat shell-script yang melakukan loop dengan nama pwaktu.sh,
setiap 10 detik, kemudian menyimpan tanggal dan jam pada file hasil. #!/bin/bash
while [ true ]
do
date >> hasil
sleep 10
done
b. Jalankan sebagai background; kemudian jalankan satu program (utilitas find) di background sebagai berikut :
$ jobs
$ find / -print > files 2>/dev/null &
$ jobs
c. Jadikan program ke 1 sebagai foreground, tekan ^Z dan kembalikan program tersebut ke background
$ fg %1
$ bg
d. Stop program background dengan utilitas kil
$ ps x
$ kill [Nomor PID]

![no5](https://github.com/user-attachments/assets/28a6c350-9515-4b32-aefb-28375d4cc67e)

6. History
a. Ganti nilai HISTSIZE dari 1000 menjadi 20
$ HISTSIZE=20
$ h
b. Gunakan fasilitas history dengan mengedit instruksi baris ke 5 dari instruksi yang terakhir dilakukan
$ !-5
c. Ulangi instruksi yang terakhir. Gunakan juga ^P dan ^N untuk bernavigasi pada history bufer
$ !!
d. Ulangi instruksi pada history bufer nomor 150
$ !150
e. Ulangi instruksi dengan prefix “ls”
$ !ls

![no6](https://github.com/user-attachments/assets/0ffe87ee-c7f2-41f0-9f97-bd04d9c7c9cd)
