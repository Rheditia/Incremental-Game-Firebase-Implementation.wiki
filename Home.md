# Technical Design Document
## [Incremental Game]
## 1. Content Version history
|Time|Ver|Author|Changes|
|:---|:--|:-----|:------|
|02-01-2021|0.0|Rheditia Ferdiansyah|Initial Document|

## Table of Content
1. [Content Version History](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#1-content-version-history)
2. [Introduction](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#2-introduction)
3. [Technical Overview](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#3-technical-overview)
4. [Technical Feature](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#4-technical-feature)
5. [Technical Design](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#5-technical-design)
6. [Administrative Data](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#6-administrative-data)
7. [Reusable Codes](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#7-reusable-codes)
8. [Other Notes](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki#8-other-notes)

## 2. Introduction
Incremental Game merupakan sebuah game casual dimana player melakukan sebuah tindakan sederhana berupa melakukan tap pada screen secara berulang untuk mendapatkan gold. Gold yang sudah didapat tersebut dapat digunakan untuk mengupgrade *resource* untuk menambahkan Gold yang didapat secara otomatis melalui *Auto Collect*.
### *2.1 Purpose and objective*
Incremental game ditargetkan untuk pemain casual, terutama kepada pemain yang ingin mengisi waktu luang di sela-sela aktifitas mereka.
Target utama dari game ini adalah untuk mengumpulkan gold sebanyak-banyaknya tanpa batas. Pemain dapat mengupgrade *resource* mereka agar mendapatkan gold yang lebih banyak setiap detik.
### *2.2 Project Scope*
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Tap untuk collect resource.
* Menampilkan angka output dari resource yang didapat setelah Tap.
* Auto Collect gold berdasarkan resource yang sudah diupgrade.
* Membuka resource dan mengupgrade resource.
* Achievement setiap Resource diupgrade.
* Save melalui local & cloud.
* Menembakkan analytics untuk ditinjau oleh developer.

## 3. Technical Overview
### *3.1 Target System Requirements*
**Platform/OS:** Android 4.4 'KitKat' (API level 19)

**RAM:** 512MB
### *3.2 Tools Used*
|Users|Tool|Use|
|:---|:--|:-----|
|Prog|Java SDK|jdk_v1.8.0|
|Prog|Unity|Ver 2018.3.3f1|
### *3.3 Engines & Middleware*
Game ini dibuat dengan menggunakan Unity2D game engine. Sistem penyimpanan data diintegrasikan dengan Firebase.
### *3.4 File Format*
|Name|Format|Description|
|:---|:--|:-----|
|Assets|.png|Image used in game|
|Code script|.cs|Game script|
### *3.5 Technical Code*
**3.5.1 Technical specification**
| | |
|:---|:--|
|Platform|Android Mobile|
|Programming language|C#|
## 4. Technical Feature
### 4.1 Tap pada icon coin
Pada game, Player dapat tap pada icon coin untuk mendapatkan gold.

**4.1.1 Implementation 1 - IPointerDownHandler**

Interface yang diimplementasikan untuk menerima callback OnPointerDown.

**4.1.2 Implementation 2 - Button**

Membuat button dengan warna transparan diatas area tap. lalu jalankan method *CollectByTap* ketika OnClick().

**4.1.3 Selected Implementation**

Membuat script yang mengimplementasikan IPointerDownHandler yang akan menerima input jika mouse di klik pada tap area.

### 4.2 Upgrade & Unlock Resource

**4.2.1 Implementation 1 - Button**

Dengan button. Kita alternasi warna button yang aktif berdasarkan status Resource yang dimiliki pemain. Mengunci button jika Resource belum dimiliki pemain / belum bisa dibuka.

**4.2.3 Selected Implementation**

Membuat script yang menghandle resource yang dimiliki player. Jika player player sudah membuka Resource, maka player bisa menambahkan levelnya. Jika player ingin membuka resource baru, maka akan di cek terlebih dahulu apakah player mempunyai gold yang cukup, jika tidak maka UnlockResource akan dikunci dahulu sehingga player tidak bisa membuka resource baru.

### 4.3 Saving

**4.3.1 Implementation 1 - Local Save**

Melakukan local save menggunakan *PlayerPrefs* dengan mengkonversi Object class menjadi json lalu kita set nilainya menjadi preference yang diidentifikasi dengan key yang kita tentukan. untuk Load kita cari *PlayerPrefs* yang mempunyai key yang kita tentukan.

**4.3.2 Implementation 2 - Cloud Save**

Menggunakan Firebase Storage untuk menyimpan data pemain melalui cloud.

**4.3.3 Selected Implementation**

Mengkombinasikan kedua cara saving.Menggunakan 2 Button, yaitu *load from local* dan *load from cloud*. Jika Player belum mempunyai data maka secara otomatis akan dibuat data baru baik local maupun pada cloud, lalu data baru tersebut diimplementasikan pada game pemain. Data yang penting seperti *LevelUp* & *UnlockResource* secara langsung diupload ke cloud sedangkan data seperti *gold* yang bertambah setiap frame akan diupload ke cloud setiap 5 detik.

## 5. Technical Design
### *5.1 Class Diagram*

[image info](https://drive.google.com/file/d/1xCsHnPReY-ai9Q5yQxMV9-DTQDohvUop/view?usp=sharing)

[[/images/Incremental Game Class Diagram.png|Class Diagram]]

### *5.2 Activity Diagram*

## 6. Administrative Data

## 7. Reusable Codes

## 8. Other Notes
