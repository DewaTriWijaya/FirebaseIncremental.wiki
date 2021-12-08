# Technical Design Document
   [IncrementalGame]

***

## Content version history
![Image](https://github.com/DewaTriWijaya/ImageAsset/blob/main/image/Screenshot%20(393).png)

## 1.Introduction
IncrementalGame merupakan sebuah game dimana player diharuskan untuk melakukan Tindakan sederhana, seperti mengklik layar berulang kali yang bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progressnya.

### 1.1Purpose & Objective
IncrementalGame ditargetkan untuk pemain casual, terutama penggemar game yang bertema mengumpulkan resource agar dapat dimainkan di sela-sela aktifitas para pemain.Target utama dalam game ini adalah untuk mengumpulkan  resource sebanyaknya untuk meng-update setiap level.pemain akan mengklik sebuah koin bertujuan mengumpulkan resource sebanyaknya untuk meng-update level sampai yang terbesar.

### 1.2	Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Membuat system Auto Collect Resource Pada Game
* Membuat fungsi Tap Tap untuk collect resource
* Mengimplementasi fitur Upgrade resource
* Mengimplementasi fitur Unlock
* Mengimplementasi fitur Achievement untuk pencapaian level

## 2.Technical Overview

### 2.1Target System Requirements
Platform/OS: Android 4.1 API level 16, Leptop(Desktop)  
RAM: 512MB

### 2.2Tools Used
![Image](https://github.com/DewaTriWijaya/ImageAsset/blob/main/image/Screenshot%20(394).png)

### 2.3Engines & Middleware  
Game ini akan dibuat dengan menggunakan Unity2D game engine.   

### 2.4File Format
![Image](https://github.com/DewaTriWijaya/ImageAsset/blob/main/image/Screenshot%20(396).png)  

### 2.5Technical Code

#### 2.5.1Technical specification
![Image](https://github.com/DewaTriWijaya/ImageAsset/blob/main/image/Screenshot%20(395).png)

## 3.Technical Feature

### 3.1Auto collect resource  
Pada game,objek koin akan membuat auto collect resource tanpa di Tap, sehingga akan bertambah terus resourcenya dengan sendirinya walaupan game tidak dimainkan.
#### 3.1.1Implementation 1 
Object pada koin akan di atur oleh script yang akan auto collect resource setiap per detiknya menambahkan sebuah gold.
#### 3.1.2Solution 2
Object pada koin akan auto collect resource setiap detiknya tetapi akan auto collect resource gold dengan cepat apabila kita menaikan level nya.
#### 3.1.3Selected Implementation
Dengan rumus matematika pertambahan untuk mensimulasikan auto collect resource setiap waktunya untuk menambahkan sebuah gold.

### 3.2Tap Collect Resource
Pada Game ini, kita akan men-Tap sebuah koin atau area yang sudah di tentukan untuk menambahkan/mempercepat mendapatkan sebuah resource gold.
#### 3.2.1Implementasi 1
Menambahkan sebuah area kotak untuk melakukan Tap resource gold. 
#### 3.2.2Solution 2
Menambahkan Script untuk bisa men-tap area yang sudah ditentukan untuk menambahkan resource gold.
#### 3.2.3Selected Implementation
Dengan menambahkan tap kita harus menambahkan sebuah gold dan text bahwanya gold bertambah seberapa.

### 3.3Upgrade Level 
Pada Game ini, kita menambahkan upgrade level supaya lebih ada challenge untuk bermain.Ugrade level ini berfungsi untuk menambahkan kecepatan untuk mendapatkan resource gold.
#### 3.3.1Implementasi 1
Menambahkan beberapa sebuah button untuk Upgrade level yang berbeda dari harga gold dan mempengaruhi kecepatan resource gold. 
#### 3.3.2Solution 2
Menambahkan sebuah script untuk meng-update kecepatan resource gold dan kapan level terbuka untuk bisa upgrade.
#### 3.3.3Selected Implementation
bahwanya apabila gold semakin banyak maka kita akan membeli sebuah level yang keluar supaya untuk mempercepat resource gold.

### 3.4Unlock Resource
Pada game ini, kita menambahkan sebuah unlock resource level, setiap level akan terbuka apabila sebuah gold memenuhi dengan apa yang akan dibeli.
#### 3.4.1Implementasi 1
Menambahkan warna apabila sebuah level terbuka dan sesuai dengan gold, untuk membeli level selanjutnya.
#### 3.4.2Solution 2
Menambahkan sebuah script untuk mengatur sebuah unlock level akan terbuka dan sesuai dengan gold untuk dibeli.
#### 3.4.3Selected Implementation
bahwanya apabila gold semakin banyak maka akan membuka sebuah level terus menerus sesuai dengan jumlah gold yang dimiliki user.

### 3.5Achievement
Menambahkan sebuah pencapaian Ketika mencapai sebuah level tertentu.
#### 3.5.1Implementasi 1
Menambahkan warna apabila sebuah level terbuka dan sesuai dengan gold, untuk membeli level selanjutnya.
#### 3.5.2Solution 2
Menambahkan sebuah script untuk mengatur sebuah unlock level akan terbuka dan sesuai dengan gold untuk dibeli.
#### 3.5.3Selected Implementation
bahwanya apabila gold semakin banyak maka akan membuka sebuah level terus menerus sesuai dengan jumlah gold yang dimiliki user, user pun akan membelinya dan akan muncul achievement Ketika sebuah level terakhir terbuka.

## 4.Technical Design
### 4.1Class Diagram
Diagram class yang digunakan dalam game adalah sebagai berikut.  
![Image](https://github.com/DewaTriWijaya/ImageAsset/blob/main/image/Screenshot%20(391).png)  
### 4.2Activity Diagram
Diagram aktivitas untuk menggambarkan alur permainan dalam IncrementalGame adalah sebagai berikut  
![Image](https://github.com/DewaTriWijaya/ImageAsset/blob/main/image/Screenshot%20(392).png)

## 5.Administrative Data
### 5.1Database
DataBase = tools FireBase

## 6.Reusable Codes
### 6.1TapArea Module
#### 6.1.1Description
Modul ini digunakan untuk mengimplementasikan konsep Tap area. Misalkan Tap area untuk game minesweeper yang men tap area lahan yang tidak ada ranjau.Modul ini digunakan untuk apabila ada fitur sebuah game yang menggunakan tap sebuah area. 
  
Modul ini terdiri dari sebuah class bernama TapArea.cs

#### 6.1.2How to Use
Bila terdapat sebuah class yang memerlukan TapArea,tambahkanlah object yang akan
keluar saat area di tap oleh user di script TapArea.

## 7.Other Notes
Menyelesaikan Tugas Technical Design Document DiloAcademy.