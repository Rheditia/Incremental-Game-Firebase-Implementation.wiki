# Technical Design Document
## [Incremental Game]
## 1. Content Version history
|Time|Ver|Author|Changes|
|:---|:--|:-----|:------|
|02-01-2021|0.0|Rheditia Ferdiansyah|Initial Document|

## Table of Content
1. [Content Version History](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/_new#1-content-version-history)
2. [Introduction](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/_new#2-introduction)
3. [Technical Overview](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/Home/_edit#3-technical-overview)
4. [Technical Feature](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/Home/_edit#4-technical-feature)
5. [Technical Design](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/Home/_edit#5-technical-design)
6. [Administrative Data](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/Home/_edit#6-administrative-data)
7. [Reusable Codes](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/Home/_edit#7-reusable-codes)
8. [Other Notes](https://github.com/Rheditia/Incremental-Game-Firebase-Implementation/wiki/Home/_edit#8-other-notes)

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

**4.1.2 Selected Implementation**

Membuat script yang mengimplementasikan IPointerDownHandler yang akan menerima input jika mouse di klik di tap area.

### 4.2 Upgrade & Unlock Resource

**4.2.1 Implementation 1**

## 5. Technical Design
### *5.1 Class Diagram*
### *5.2 Activity Diagram*

## 6. Administrative Data

## 7. Reusable Codes

## 8. Other Notes
