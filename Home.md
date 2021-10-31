# Technical Design Document
 [Tap Office – Idle Clicker Game]

Content version history

Time-Ver-Author-Changes/improvement
1. 09-09-2019-0.0-Febrina-Initial Document
2. 09-09-2019-0.1-Edwar-Penambahan fitur: Boost Coin selama 5 detik
			




##  1. Introduction
Tap Office – Idle Clicker Game merupakan idle game dimana terdapat coin yang dapat di tap untuk mendapatkan coin kemudian coin digunakan untuk naik ke jabatan yang lebih tinggi serta koin yang didapatkan akan lebih tinggi.


### 1.1 Purpose & Objective
Tap Office – Idle Clicker ditargetkan kepada orang yang menyukai Idle Game untuk mengisi sela-sela waktu luang.
Target utama dalam Game ini ialah menjadi Kepala dinas dengan pendapatan yang tinggi. Dapatkan coin dengan cara di tap dan secara otomatis


### 1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Coin yang dapat di tap untuk mendapatkan coin
* Mendapatkan Coin secara otomatis berdasarkan waktu
* Jabatan untuk upgrade jumlah coin yang akan didapat.




## 2. Technical Overview

### 2.1. Target System Requirements
Platform/OS: Android 4.1 API level 16
RAM: 512MB


### 2.2. Tools Used
Users	Tool	Use
prog	Android SDK	Android 9 (API level 28)
prog	Unity	Ver 2018.3.3f1 (64-bit)


### 2.3. Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. 


### 2.4. File Format
Assets	.png Image used in game on Code script	.cs	Game script
		

### 2.5. Technical Code

2.5.1	Technical specification
Platform:	Android Mobile cription
Programming language:	C#
	



## 3. Technical Feature

### 3.1. Tap to Get Coin
Penjelasan fitur dan problem yang dihadapi, dan solusinya

Pada Game terdapat Tap Area dimana terdapat Koin dan koin akan didapat saat tap di tap area.

3.1.1	Solution 1  
Membuat Tap area pada canvas kemudian mengimplementasikan script yang dapat menambahkan koin saat di tap. 
3.1.2	Solution 2
Membuat Script pada object Coin yang diimplementasikan script yang dapat menambahkan koin saat di tap. 
3.1.3	Selected Implementation
Solusi yang dipilih dan alasannya

Membuat Tap area akan lebih dibutuhkan karena player idle game biasanya lebih bermain dengan melakukan tap secara acak tanpa perlu terlalu fokus pada game yang dimainkan.

### 3.2. Get Coin Automatic
Penjelasan fitur dan problem yang dihadapi, dan solusinya

Pada Game terdapat waktu yang akan menambahkan koin secara otomatis.

3.2.1	Solution 1  
Mengimplementasikan script penambahan coin secara otomatis saat game berjalan
3.2.2	Solution 2
Mengimplementasikan script penambahan coin secara otomatis setiap saat bahkan saat game tidak dijalankan

3.2.3	Selected Implementation
Solusi yang dipilih dan alasannya

Mengimplementasikan script penambahan coin secara otomatis saat game berjalan lebih dipilih agar tidak terjadinya penumpukan coin padahal game tidak dimainkan.
## 4. Technical Design
### 4.1. Class Diagram
 ![Class](https://user-images.githubusercontent.com/28188477/136589838-e142ef33-0c1b-4f01-a242-cf879a3af0b6.jpg)

## 4.2.Activity Diagram
![Activity](https://user-images.githubusercontent.com/28188477/139590374-44eaa0bc-6716-46c4-a338-2f164f3daf07.jpg)

## 5. Administrative Data
### 5.1. Firebase
* Project name : Edwar - Incremental Game
* Project ID : edwar---incremental-game
* Project number : 283187064232
* Default GCP resource location : nam5 (us-central) 
* Public-facing name : project-283187064232
* App ID : 1:283187064232:android:5e670bc9d46cd3256f419d
* App nickname : Edwar - Incremental Game
* Package name : com.edwar.incremental

## 6. Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada.


## 7. Other Notes
Notes lain yang perlu dicatat dalam project yang ada.

