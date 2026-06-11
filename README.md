# 🛡️ Panduan Administrasi Sistem & Audit Keamanan Windows

Daftar perintah penting (cheatsheet) untuk Command Prompt (CMD) dan PowerShell yang dirancang untuk membantu administrator sistem dan profesional keamanan informasi dalam melakukan audit sistem, manajemen jaringan, dan pemantauan kepatuhan keamanan di lingkungan Windows.

---

## 📌 Daftar Isi
1. [Pemetaan Jaringan & Konektivitas](#1-pemetaan-jaringan--konektivitas)
2. [Audit Informasi Sistem](#2-audit-informasi-sistem)
3. [Manajemen Layanan & Proses](#3-manajemen-layanan--proses)
4. [Audit Izin Pengguna & Keamanan](#4-audit-izin-pengguna--keamanan)
5. [Log Sistem & Monitoring](#5-log-sistem--monitoring)

---

## 1. Pemetaan Jaringan & Konektivitas

Gunakan perintah ini untuk memverifikasi konfigurasi jaringan dan ketersediaan host.

### 💻 Command Prompt (CMD)
* **Melihat Tabel ARP Cache:**
  ```cmd
  arp -a
  ```
* **Memeriksa Konfigurasi DNS:**
  ```cmd
  nslookup target.local
  ```
* **Menampilkan Statistik Protokol Jaringan:**
  ```cmd
  netstat -ano
  ```

### ⚡ PowerShell
* **Verifikasi Koneksi ke Host:**
  ```powershell
  Test-NetConnection -ComputerName "192.168.1.1" -Port 80
  ```
* **Menampilkan Koneksi TCP Aktif:**
  ```powershell
  Get-NetTCPConnection -State Established
  ```

---

## 2. Audit Informasi Sistem

Mengumpulkan detail perangkat keras dan perangkat lunak untuk keperluan dokumentasi atau identifikasi kerentanan.

### 💻 Command Prompt (CMD)
* **Informasi Sistem Dasar:**
  ```cmd
  systeminfo | findstr /B /C:"OS Name" /C:"OS Version" /C:"System Type"
  ```
* **Daftar Pembaruan/Patch yang Terinstal:**
  ```cmd
  wmic qfe get Caption,Description,HotFixID,InstalledOn
  ```

### ⚡ PowerShell
* **Detail Arsitektur OS:**
  ```powershell
  Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, OSArchitecture
  ```

---

## 3. Manajemen Layanan & Proses

Memantau aplikasi yang berjalan untuk memastikan tidak ada proses yang tidak sah atau mencurigakan.

### 💻 Command Prompt (CMD)
* **Daftar Proses dengan Lokasi File:**
  ```cmd
  wmic process get name,executablepath,processid
  ```

### ⚡ PowerShell
* **Memeriksa Program yang Berjalan saat Startup:**
  ```powershell
  Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, User
  ```

---

## 4. Audit Izin Pengguna & Keamanan

Memeriksa hak istimewa pengguna untuk memastikan prinsip *Least Privilege* diterapkan.

### 💻 Command Prompt (CMD)
* **Memeriksa Hak Istimewa Pengguna Saat Ini:**
  ```cmd
  whoami /priv
  ```
* **Menampilkan Anggota Grup Administrator Lokal:**
  ```cmd
  net localgroup administrators
  ```

### ⚡ PowerShell
* **Mengecek Integritas File (Hash):**
  ```powershell
  Get-FileHash -Algorithm SHA256 "C:\Path\To\File.exe"
  ```

---

## 5. Log Sistem & Monitoring

Melihat aktivitas sistem untuk keperluan pemecahan masalah atau forensik dasar.

### ⚡ PowerShell
* **Menampilkan 10 Log Error Terbaru di System Log:**
  ```powershell
  Get-EventLog -LogName System -EntryType Error -Newest 10
  ```

---

## ⚠️ Disclaimer
Dokumen ini dibuat hanya untuk tujuan pendidikan dan manajemen sistem yang sah. Selalu ikuti kebijakan keamanan organisasi Anda sebelum menjalankan perintah pada sistem produksi.
