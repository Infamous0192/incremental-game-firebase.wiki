# 1 Intoduction
Incremental Game adalah genre game yang ditentukan oleh fitur utama strateginya: membiarkan game berjalan sendiri dengan interaksi pemain minimum atau nol. Interaksi dengan game, meskipun sering kali berguna untuk kemajuan, bersifat opsional untuk periode gameplay yang diperpanjang.
## 1.1 Purpose & Objective
Tujuan dari Incremental game adalah menghasilkan resource sebanyak mungkin dengan cara melakukan click pada suatu tombol dan melakukan upgrade untuk menghasilkan resource yang lebih banyak lagi. Game ini ditujukan untuk seseorang yang mengisi waktu luang pemain dan dapat berjalan sendiri dengan interaksi yang minimum, oleh karena itu game ini disebut dengan Incremental Game atau Idle Game.
## 1.2 Project Scope
Game ini akan mengimplentasikan fitur berikut:
* Incremental jumlah gold/click dan gold/detik sesuai dengan upgrade yang dimiliki.
* Beberapa opsi upgrade untuk menambah jumlah gold yang bertambah.
* Melakukan penyimpanan progress dari player melalui local dan cloud (menggunakan Firebase Storage).
# 2 Technical Overview
## 2.1 Target System Requirement
* **Platform/OS**: Android 5
* **RAM**: 512 MB
## 2.2 Tools Used
| User | Tool | Version |
| ---------- | ------------- | ------------- |
| Programmer | Unity | 2018.3.3f1 |
| Programmer | Android SDK | Platform API 26 |
| Programmer | Firebase Storage SDK | 8.3.0 |
| Programmer | Firebase Analytics SDK | 8.3.0 |
## 2.3 Engines & Middlewares
Game ini dibuat menggunakan Unity 2D Game Engine. Game ini juga menerapkan fitur Physics2D dari Unity untuk menerapkan objek-objek dua dimensi dari game. Dan untuk storage penyimpanan data player menggunakan penyimpanan local dan Firebase Storage untuk penyimpanan cloud.
## 2.4 File Format
| Type| Format | Description |
| ---------- | ------------- | ------------- |
| Assets | .png | Digunakan untuk sprites dari game  |
| Code Script| .cs | Game Script |
## 2.5 Technical Code
* **Platform/OS**: Android OS
* **Programming Language**: C#
# 3 Technical Feature
## 3.1 Resource/Gold Increment
Pemain dapat mendapatkan Resource atau Gold dari setiap kali meng-click tombol dan hasil gold per detik. Jumlah gold yang yang didapatkan akan bertambah setiap kali melakukan upgrade.
### 3.1.1 Simple Solution
Setiap kali pemain meng-click maka `total_gold += value` dan ketika player melakukan upgrade maka jumlah value yang didapat bertambah maka `value += upgrade.value`.
### 3.1.2 Alt. Solution
Program bisa berjalan dengan lancar tetapi suatu saat jumlah gold akan mengalami overload karena untuk `total_gold` menggunakan tipe data `double` sehingga akan mengalami error jika melebihi batas maksimal tipe data tersebut. Oleh karena itu perlu menyiapkan alternatif tipe data, dan didapat menggunakan library seperti BigInteger sebagai penggantinya nanti.
## 3.2 Save Progress
Progress pemain dapat disimpan dan tidak hilang ketika dimainkan kembali.
### 3.2.1 Database Choice
Progress pemain dapat disimpan pada local storage tetapi progress permainan akan hilang jika data dari pemain terhapus atau pemain ingin memainkan game ini setelah pernah menghapusnya. Oleh karena itu diperlukan penyimpanan berbasis cloud. Untuk penyimpanan cloud ini, memerlukan bantuan Third Party menggunakan Firebase Storage, sehingga tidak perlu membuat atau menyewa host server sendiri dengan bantuan Firebase Storage.
### 3.2.2 Save Mechanic
Terdapat 2 buah tombol saat pemain membuka permainan yaitu tombol load from local dan load from cloud. Ketika pemain memilih load from local maka akan mengecek terlebih dahulu apakah data di local ada jika tidak ada maka progress memakai nilai default dari game. Sedangkan, jika pemain memilih tombol load from cloud maka mengecek terlebih dahulu apakah data di cloud ada, dan jika tidak ada maka akan mengecek data dari local dangan melakukan pengecekan kembali.
## 3.3 Achievement
Pemain mendapatkan achievement setiap kali pemain memenuhi persyaratan.
### 3.3.1 Solutions
Untuk memunculkan achievement diperlukan pengecekan setiap kali pemain melakukan upgrade resource. Lalu, mengecek apakah kondisi terpenuhi untuk mendapatkan achievement.
# 4 Technical Design
## 4.1 Class Diagram
![](https://github.com/Infamous0192/incremental-game-firebase/blob/firebase/class%20diagram.jpeg?raw=true)
## 4.2 Activity Diagram
![](https://raw.githubusercontent.com/Infamous0192/incremental-game-firebase/firebase/ActivityDiagramIncGameRev2.jpg)
# 5 Administrative Data
## Firebase
| Item           | Value                              | Note |
| -------------- | ---------------------------------- | ---- |
| Project Name   | Incremental Game                   |      |
| Project Number | 666786697933                       |      |
| Project ID     | incremental-game-e76ca             |      |
| Storage Bucket | incremental-game-e76ca.appspot.com |      |
# 6 Reusable Codes