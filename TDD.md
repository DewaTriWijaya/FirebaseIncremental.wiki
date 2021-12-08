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