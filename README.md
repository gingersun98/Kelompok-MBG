# 🎮 TUTORIAL LENGKAP: GAME MBG LABIRIN 3D DI UNITY
### Panduan Step-by-Step dari Nol untuk Pemula

---

## 📋 GAMBARAN GAME

**Nama Game:** MBG Labirin 3D — Antar Sarapan ke Sekolah!

**Cerita:** Kamu adalah pengemudi mobil MBG (Makan Bergizi Gratis). Ambil ompreng (wadah makanan) di Dapur SPPG, antar ke 3 sekolah, lalu kembali ke dapur untuk dapat uang. Hindari mobil musuh!

### Elemen Game

| Elemen | Keterangan |
|--------|------------|
| 🚗 Player | Mobil MBG — dikontrol pakai WASD / Arrow Keys |
| 🏠 Dapur SPPG | Titik awal — ambil ompreng & kembali untuk dapat uang |
| 🏫 3 Sekolah | Titik pengiriman — antar ompreng ke sini |
| 🚙 Musuh | Mobil lain yang mengejar; tertangkap = nyawa berkurang |
| ⏱️ Timer | Batas waktu 120 detik |
| ❤️ Nyawa | 3 nyawa — habis = Game Over |

### Alur Core Loop
```
[DAPUR SPPG] → Ambil Ompreng
       ↓
[SEKOLAH 1] → Antar
       ↓
[DAPUR SPPG] → Ambil Ompreng
       ↓
[SEKOLAH 2] → Antar
       ↓
[DAPUR SPPG] → Ambil Ompreng
       ↓
[SEKOLAH 3] → Antar
       ↓
[DAPUR SPPG] → Dapat Uang → 🏆 MENANG!
```

---

## ✅ DAFTAR SEMUA SCRIPT

| Script | Dipasang Di | Fungsi |
|--------|-------------|--------|
| `GameManager.cs` | Empty Object "GameManager" | Otak game: nyawa, timer, kondisi menang/kalah |
| `PlayerCar.cs` | Cube "Player" | Kontrol mobil dengan keyboard |
| `CameraFollow.cs` | Main Camera | Kamera mengikuti player |
| `FoodPickup.cs` | Trigger Zone "Kitchen_SPPG" | Ambil ompreng & kembali ke dapur |
| `DeliveryPoint.cs` | Trigger Zone tiap sekolah | Antar ompreng ke sekolah |
| `EnemyCar.cs` | Cube "EnemyCar" | AI musuh yang patroli & mengejar |
| `UIManager.cs` | Canvas | Tampilkan semua teks & panel UI |
| `MainMenu.cs` | Empty Object "MenuController" | Tombol-tombol menu utama |

---

## ⚙️ PERSIAPAN

### Install Unity
1. Download **Unity Hub** di: https://unity.com/download
2. Di Unity Hub → **Installs** → **Install Editor**
3. Pilih **Unity 2022.3.x LTS** (versi paling stabil untuk pemula)
4. Saat instalasi, centang: ✅ **Microsoft Visual Studio Community**

### Buat Project Baru
1. Buka Unity Hub → klik **New Project**
2. Pilih template: **3D Core**
3. Nama project: `MBG_Labirin`
4. Pilih lokasi folder
5. Klik **Create Project** (tunggu 1–2 menit)

### Buat Folder Struktur
Di panel **Project** (bawah Unity), klik kanan area kosong → **Create > Folder**. Buat 5 folder:

```
Assets/
├── 📁 Scenes
├── 📁 Scripts
├── 📁 Prefabs
├── 📁 Materials
└── 📁 UI
```

---

## LANGKAH 1 — SETUP TAG

Tag digunakan script untuk mengenali objek game.

1. Menu **Edit > Project Settings**
2. Pilih **Tags and Layers** di kiri
3. Di bagian **Tags** → klik **+**, tambahkan:
   - `Player`
   - `Enemy`
4. Tutup window

---

## LANGKAH 2 — BUAT SCENE GAME

### 2.1 Buat & Simpan Scene
1. **File > New Scene** → pilih **Basic (Built-in)**
2. **File > Save As** → simpan di `Assets/Scenes/`, nama file: **GameScene**

### 2.2 Buat Lantai Labirin
1. Hierarchy → klik kanan → **3D Object > Plane**
2. Rename: `Floor`
3. Inspector — atur:
   - **Position**: X=0, Y=0, Z=0
   - **Scale**: X=5, Y=1, Z=5

### 2.3 Buat Dinding Labirin

**Cara buat satu dinding:**
1. Hierarchy → klik kanan → **3D Object > Cube**
2. Rename: `Dinding`
3. Scale contoh dinding panjang: X=0.3, Y=2, Z=10
4. Posisikan membentuk koridor

**Tips duplikat & susun:**
- `Ctrl+D` = duplikat objek
- `W` = pindahkan, `E` = rotasi, `R` = ubah ukuran
- Susun dinding agar membentuk jalan berliku

**Layout labirin minimal (dilihat dari atas):**
```
╔═════════╦═══════════╦═════════╗
║  DAPUR  ║   JALAN   ║         ║
║  SPPG   ║           ║         ║
╠════╗    ╚══╗   ╔════╩════╗   ║
║    ║       ║   ║         ║   ║
╠════╝   ╔══╝   ╚══╗  ╔═══╩═══╣
║SEKOLAH1║  JALAN  ║  ║SEKOLAH2║
╠════════╣          ║  ╠════════╣
║        ║    ╔════╝  ║        ║
║        ╚════╝       ║SEKOLAH3║
╚════════════════════╩════════╝
```

> 💡 **Tips Pemula**: Buat yang simple dulu — 4 dinding luar + beberapa pemisah tengah sudah cukup untuk game bisa jalan!

### 2.4 Buat Material Warna

1. Di `Assets/Materials` → klik kanan → **Create > Material**
2. Buat material berikut (klik pada material, ganti warna **Albedo** di Inspector):

| Nama Material | Warna | Untuk Objek |
|--------------|-------|-------------|
| `MatLantai` | Abu-abu terang | Floor |
| `MatDinding` | Abu-abu gelap | Semua dinding |
| `MatPlayer` | Biru | Mobil player |
| `MatKitchen` | Kuning | Bangunan Dapur |
| `MatSekolah` | Merah | Bangunan Sekolah |
| `MatMusuh` | Oranye | Mobil musuh |

3. Drag material ke objek di scene untuk memberi warna

---

## LANGKAH 3 — BUAT PLAYER (MOBIL MBG)

### 3.1 Buat Objek Player
1. Hierarchy → klik kanan → **3D Object > Cube**
2. Rename: `Player`
3. Inspector:
   - **Position**: X=0, Y=0.5, Z=0
   - **Scale**: X=1, Y=0.5, Z=1.5 (bentuk mirip mobil)
4. **Set Tag**: klik dropdown **Tag** di atas Inspector → pilih **Player**
5. Drag `MatPlayer` ke objek

### 3.2 Tambah Komponen Rigidbody
1. Pilih Player → **Add Component** → ketik "Rigidbody" → Enter
2. Di komponen Rigidbody:
   - **Drag**: 2 (agar tidak licin)
   - Expand **Constraints** → centang:
     - ✅ **Freeze Rotation X**
     - ✅ **Freeze Rotation Z**

> 🔴 **WAJIB:** Freeze Rotation X dan Z mencegah mobil tumbang/jungkir!

### 3.3 Buat Script PlayerCar.cs

1. `Assets/Scripts` → klik kanan → **Create > C# Script** → nama: `PlayerCar`
2. Double-click untuk buka Visual Studio
3. **Hapus semua isi yang ada**, ganti dengan kode berikut:

```csharp
using UnityEngine;

public class PlayerCar : MonoBehaviour
{
    [Header("Kecepatan")]
    public float kecepatanMaju = 5f;
    public float kecepatanBelok = 80f;
    public bool bisaBergerak = true;

    private Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    void FixedUpdate()
    {
        // Stop kalau tidak aktif atau game belum/sudah selesai
        if (!bisaBergerak) return;
        if (GameManager.Instance != null && !GameManager.Instance.gameAktif) return;

        // Input keyboard: WASD atau Arrow Keys
        float maju = Input.GetAxis("Vertical");     // W/S atau ↑/↓
        float belok = Input.GetAxis("Horizontal");  // A/D atau ←/→

        // Gerak maju / mundur
        Vector3 arah = transform.forward * maju * kecepatanMaju;
        rb.velocity = new Vector3(arah.x, rb.velocity.y, arah.z);

        // Belok (hanya saat bergerak maju/mundur)
        if (Mathf.Abs(maju) > 0.05f)
        {
            float rotasi = belok * kecepatanBelok * Time.fixedDeltaTime;
            rb.MoveRotation(rb.rotation * Quaternion.Euler(0f, rotasi, 0f));
        }
    }

    // Dipanggil GameManager untuk freeze/unfreeze player
    public void SetGerak(bool aktif)
    {
        bisaBergerak = aktif;
        if (!aktif)
        {
            rb.velocity = Vector3.zero;
            rb.angularVelocity = Vector3.zero;
        }
    }
}
```

4. **Save** (Ctrl+S), tutup Visual Studio
5. Drag script `PlayerCar` dari Project ke objek `Player` di Hierarchy

> 📌 **Catatan Unity versi baru (2023.2+):** Jika muncul warning, ganti `rb.velocity` dengan `rb.linearVelocity` di semua tempat.

---

## LANGKAH 4 — CAMERA FOLLOW

### 4.1 Buat Script CameraFollow.cs

1. Buat script baru: `CameraFollow`
2. Isi dengan:

```csharp
using UnityEngine;

public class CameraFollow : MonoBehaviour
{
    public Transform target;           // Drag Player ke sini
    public float jarakAtas = 7f;       // Ketinggian kamera di atas player
    public float jarakBelakang = 9f;   // Jarak kamera di belakang player
    public float smoothSpeed = 5f;     // Kelembutan gerakan kamera

    void LateUpdate()
    {
        if (target == null) return;

        // Hitung posisi ideal kamera
        Vector3 posisiIdeal = target.position
            - target.forward * jarakBelakang
            + Vector3.up * jarakAtas;

        // Gerakkan kamera perlahan menuju posisi ideal
        transform.position = Vector3.Lerp(
            transform.position,
            posisiIdeal,
            smoothSpeed * Time.deltaTime
        );

        // Kamera selalu melihat ke arah player
        transform.LookAt(target.position + Vector3.up * 1f);
    }
}
```

### 4.2 Setup di Editor
1. Pilih **Main Camera** di Hierarchy
2. Drag script `CameraFollow` ke Main Camera
3. Di Inspector CameraFollow → slot **Target** → drag objek `Player`

---

## LANGKAH 5 — AREA GAME (DAPUR & SEKOLAH)

### 5.1 Buat Dapur SPPG

**Bangunan visual:**
1. Hierarchy → **3D Object > Cube** → rename: `Building_Kitchen`
2. Scale: X=3, Y=2, Z=3
3. Drag `MatKitchen` (kuning)
4. Posisikan di pojok labirin (titik awal player)

**Trigger zone (area yang dideteksi script):**
1. **3D Object > Cube** → rename: `Kitchen_SPPG`
2. Scale: X=4, Y=0.2, Z=4 (tipis, di atas lantai)
3. Position Y: 0.1
4. Di **Box Collider** → centang ✅ **Is Trigger**
5. Klik kanan komponen **Mesh Renderer** → **Remove Component** (agar tidak kelihatan)
6. Posisikan tumpang tindih dengan `Building_Kitchen`

### 5.2 Buat 3 Sekolah

**Untuk setiap sekolah, buat dua objek:**

**Bangunan visual (contoh Sekolah 1):**
1. Cube → rename: `Building_School_1`
2. Scale: X=3, Y=2, Z=3
3. Drag `MatSekolah` (merah)
4. Posisikan di tiga titik berbeda di labirin

**Trigger zone:**
1. Cube → rename: `Trigger_School_1`
2. Scale: X=4, Y=0.2, Z=4
3. Box Collider → ✅ **Is Trigger**
4. Hapus Mesh Renderer
5. Posisikan di depan bangunan sekolah

Ulangi untuk `Building_School_2`, `Trigger_School_2`, `Building_School_3`, `Trigger_School_3`.

---

## LANGKAH 6 — GAME MANAGER

### 6.1 Buat Objek GameManager
1. Hierarchy → klik kanan → **Create Empty**
2. Rename: `GameManager`
3. Position: 0, 0, 0

### 6.2 Buat Script GameManager.cs

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;
using System.Collections;

public class GameManager : MonoBehaviour
{
    // ====================================================
    // SINGLETON — agar script lain bisa akses dengan
    // GameManager.Instance.NamaMethod()
    // ====================================================
    public static GameManager Instance;

    [Header("Status Pemain")]
    public int nyawa = 3;
    public int makananDiantarkan = 0;
    public int targetMakanan = 3;
    public bool sedangBawaMakanan = false;
    public int uang = 0;

    [Header("Timer")]
    public float totalWaktu = 120f;
    [HideInInspector] public float waktuTersisa;

    [Header("Status Game")]
    public bool gameAktif = false;

    // Posisi respawn setelah kena musuh
    private Vector3 posisiAman;
    private Quaternion rotasiAman;
    private PlayerCar playerCar;

    // ====================================================
    // SETUP
    // ====================================================

    void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
        }
        else
        {
            Destroy(gameObject);
            return;
        }
    }

    void Start()
    {
        // Cari player di scene
        playerCar = FindObjectOfType<PlayerCar>();
        if (playerCar != null)
        {
            posisiAman = playerCar.transform.position;
            rotasiAman = playerCar.transform.rotation;
        }

        MulaiGame();
    }

    // ====================================================
    // TIMER
    // ====================================================

    void Update()
    {
        if (!gameAktif) return;

        waktuTersisa -= Time.deltaTime;
        UIManager.Instance?.UpdateTimer(waktuTersisa);

        if (waktuTersisa <= 0f)
        {
            waktuTersisa = 0f;
            TriggerKalah("Waktu Habis!");
        }
    }

    // ====================================================
    // MULAI GAME
    // ====================================================

    public void MulaiGame()
    {
        nyawa = 3;
        makananDiantarkan = 0;
        sedangBawaMakanan = false;
        waktuTersisa = totalWaktu;
        uang = 0;
        gameAktif = true;

        UIManager.Instance?.UpdateSemuaUI();
        Debug.Log("[GameManager] Game dimulai!");
    }

    // ====================================================
    // SISTEM MAKANAN
    // ====================================================

    // Dipanggil saat player masuk trigger Kitchen_SPPG
    public void MasukDapur()
    {
        if (!gameAktif) return;

        if (makananDiantarkan >= targetMakanan)
        {
            // Semua makanan sudah diantar → dapat uang → MENANG!
            uang = 100 * makananDiantarkan;
            TriggerMenang();
        }
        else if (!sedangBawaMakanan)
        {
            // Ambil ompreng baru
            sedangBawaMakanan = true;
            UIManager.Instance?.UpdateSemuaUI();
            UIManager.Instance?.TampilkanPesan("🍱 Ompreng diambil! Antar ke Sekolah!");
        }
        else
        {
            // Sudah bawa makanan
            UIManager.Instance?.TampilkanPesan("Antar ompreng ke sekolah dulu!");
        }
    }

    // Dipanggil saat player masuk trigger sekolah
    public bool AntarMakanan()
    {
        if (!gameAktif) return false;

        if (!sedangBawaMakanan)
        {
            UIManager.Instance?.TampilkanPesan("Ambil ompreng dulu di Dapur SPPG!");
            return false;
        }

        makananDiantarkan++;
        sedangBawaMakanan = false;
        UIManager.Instance?.UpdateSemuaUI();

        string pesan = "✅ Makanan diantarkan! ("
            + makananDiantarkan + "/" + targetMakanan + ")";
        UIManager.Instance?.TampilkanPesan(pesan);

        if (makananDiantarkan >= targetMakanan)
            UIManager.Instance?.TampilkanPesan("Semua selesai! Kembali ke Dapur SPPG!");

        return true;
    }

    // ====================================================
    // SISTEM MUSUH
    // ====================================================

    // Dipanggil saat player tertangkap musuh
    public void KenaMasalah()
    {
        if (!gameAktif) return;

        nyawa--;
        UIManager.Instance?.UpdateSemuaUI();
        UIManager.Instance?.TampilkanEfekKena();
        Debug.Log("[GameManager] Kena musuh! Nyawa: " + nyawa);

        if (nyawa <= 0)
        {
            TriggerKalah("Nyawa Habis!");
        }
        else
        {
            StartCoroutine(RespawnPlayer());
        }
    }

    IEnumerator RespawnPlayer()
    {
        playerCar?.SetGerak(false);
        yield return new WaitForSeconds(1.5f);

        // Teleport player kembali ke posisi dapur
        if (playerCar != null)
        {
            playerCar.transform.position = posisiAman;
            playerCar.transform.rotation = rotasiAman;
            playerCar.SetGerak(true);
        }
    }

    // ====================================================
    // WIN / LOSE
    // ====================================================

    void TriggerMenang()
    {
        gameAktif = false;
        playerCar?.SetGerak(false);
        UIManager.Instance?.TampilkanMenang(uang);
        Debug.Log("[GameManager] MENANG! Uang: Rp " + uang);
    }

    void TriggerKalah(string alasan)
    {
        gameAktif = false;
        playerCar?.SetGerak(false);
        UIManager.Instance?.TampilkanKalah(alasan);
        Debug.Log("[GameManager] KALAH: " + alasan);
    }

    // ====================================================
    // TOMBOL UI
    // ====================================================

    public void RestartGame()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
    }

    public void KembaliMenu()
    {
        SceneManager.LoadScene("MainMenu");
    }
}
```

3. **Save** lalu drag script `GameManager.cs` ke objek `GameManager` di Hierarchy

---

## LANGKAH 7 — SISTEM MAKANAN (TRIGGER SCRIPTS)

### 7.1 Script FoodPickup.cs — untuk Dapur

```csharp
using UnityEngine;

// Script ini dipasang di trigger zone Kitchen_SPPG
public class FoodPickup : MonoBehaviour
{
    void OnTriggerEnter(Collider other)
    {
        // Hanya bereaksi pada Player
        if (!other.CompareTag("Player")) return;

        GameManager.Instance?.MasukDapur();
    }

    // Tampilkan area di Editor saat dipilih (membantu debugging)
    void OnDrawGizmos()
    {
        Gizmos.color = new Color(1f, 1f, 0f, 0.25f);
        Gizmos.DrawCube(transform.position, transform.localScale);
    }
}
```

**Setup:**
- Drag script `FoodPickup` ke objek `Kitchen_SPPG`

### 7.2 Script DeliveryPoint.cs — untuk Sekolah

```csharp
using UnityEngine;

// Script ini dipasang di trigger zone tiap sekolah
public class DeliveryPoint : MonoBehaviour
{
    [Header("Info Sekolah")]
    public string namaSekolah = "Sekolah 1";
    public bool sudahDiterima = false;

    [Header("Referensi Visual")]
    public Renderer visualBangunan; // Drag bangunan sekolah ke sini (untuk ganti warna)

    void Start()
    {
        UpdateTampilan();
    }

    void OnTriggerEnter(Collider other)
    {
        if (!other.CompareTag("Player")) return;
        if (GameManager.Instance == null || !GameManager.Instance.gameAktif) return;

        if (sudahDiterima)
        {
            UIManager.Instance?.TampilkanPesan(namaSekolah + " sudah menerima makanan! ✅");
            return;
        }

        bool berhasil = GameManager.Instance.AntarMakanan();

        if (berhasil)
        {
            sudahDiterima = true;
            UpdateTampilan();
        }
    }

    void UpdateTampilan()
    {
        if (visualBangunan == null) return;
        // Merah = belum diantar | Hijau = sudah diantar
        visualBangunan.material.color = sudahDiterima ? Color.green : Color.red;
    }

    void OnDrawGizmos()
    {
        Gizmos.color = sudahDiterima
            ? new Color(0f, 1f, 0f, 0.25f)
            : new Color(1f, 0f, 0f, 0.25f);
        Gizmos.DrawCube(transform.position, transform.localScale);
    }
}
```

**Setup untuk setiap sekolah:**
1. Drag script `DeliveryPoint` ke `Trigger_School_1`, `Trigger_School_2`, `Trigger_School_3`
2. Di Inspector tiap trigger:
   - **Nama Sekolah**: isi sesuai (Sekolah 1, Sekolah 2, Sekolah 3)
   - **Visual Bangunan**: drag bangunan sekolah yang sesuai (`Building_School_1`, dll.)

---

## LANGKAH 8 — MUSUH (ENEMY CAR)

### 8.1 Setup NavMesh (Jalur AI)

NavMesh adalah "peta" yang digunakan AI untuk bergerak mengikuti jalan tanpa menembus dinding.

**Langkah bake NavMesh:**
1. Pilih **semua dinding + Floor** di Hierarchy (klik satu, Shift+klik yang lain)
2. Di Inspector (atas) → klik dropdown **Static** → centang ✅ **Navigation Static**
3. Buka menu: **Window > AI > Navigation**
4. Panel Navigation muncul → klik tab **Bake**
5. Biarkan semua setting default
6. Klik tombol **Bake**
7. Muncul **overlay biru** di lantai = NavMesh berhasil! ✅

> 🔵 Area biru = jalur yang bisa dilewati AI musuh. Area di dalam dinding tidak biru = benar!

### 8.2 Buat Objek Enemy
1. Hierarchy → **3D Object > Cube** → rename: `EnemyCar`
2. Inspector:
   - **Position**: taruh di suatu titik di labirin (jauh dari player)
   - **Scale**: X=1, Y=0.5, Z=1.5
3. **Tag**: set ke `Enemy`
4. Drag `MatMusuh` (oranye)

### 8.3 Tambah Komponen Enemy

**NavMesh Agent:**
1. **Add Component** → ketik "NavMesh Agent" → Enter
2. Pengaturan:
   - **Speed**: 3.5
   - **Stopping Distance**: 0.3
   - **Radius**: 0.5
   - **Height**: 1

**Sphere Collider (untuk mendeteksi menangkap player):**
1. **Add Component** → **Sphere Collider**
2. Centang ✅ **Is Trigger**
3. **Radius**: 1.2

> 💡 Enemy punya dua collider: Box Collider (dari cube, untuk fisik) + Sphere Collider trigger (untuk deteksi player)

### 8.4 Buat Waypoints Patroli

Waypoints = titik-titik yang dilewati musuh saat patroli.

1. Hierarchy → klik kanan → **Create Empty** (buat 4 buah)
2. Rename: `WP_A`, `WP_B`, `WP_C`, `WP_D`
3. Posisikan di 4 titik berbeda di dalam labirin (Y=0)
4. Opsional: buat folder waypoints → klik kanan Hierarchy → **Create Empty**, rename `Waypoints`, drag 4 WP ke dalamnya

### 8.5 Buat Script EnemyCar.cs

```csharp
using UnityEngine;
using UnityEngine.AI;

public class EnemyCar : MonoBehaviour
{
    [Header("Kecepatan")]
    public float kecepatanPatrol = 2.5f;  // Kecepatan patroli biasa
    public float kecepatanKejar = 5f;     // Kecepatan saat mengejar player

    [Header("Deteksi")]
    public float jarakDeteksi = 8f;       // Radius mulai mengejar
    public float waktuKejarMaks = 5f;     // Berapa detik terus kejar setelah kehilangan player

    [Header("Patroli")]
    public Transform[] waypoints;         // Titik-titik patroli (isi di Inspector)

    // ── Private ──
    private NavMeshAgent agent;
    private Transform player;
    private bool sedangKejar = false;
    private float timerKejar = 0f;
    private int indexWP = 0;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
        agent.speed = kecepatanPatrol;

        // Cari player berdasarkan tag
        GameObject playerObj = GameObject.FindGameObjectWithTag("Player");
        if (playerObj != null) player = playerObj.transform;

        GerakKeWaypoint();
    }

    void Update()
    {
        // Hentikan musuh jika game tidak aktif
        if (GameManager.Instance == null || !GameManager.Instance.gameAktif)
        {
            agent.isStopped = true;
            return;
        }
        agent.isStopped = false;

        if (player == null) return;

        float jarak = Vector3.Distance(transform.position, player.position);

        // ─── Deteksi Player ───
        if (jarak <= jarakDeteksi)
        {
            sedangKejar = true;
            timerKejar = waktuKejarMaks;
        }

        // ─── Mode Kejar ───
        if (sedangKejar)
        {
            agent.speed = kecepatanKejar;
            agent.SetDestination(player.position);

            timerKejar -= Time.deltaTime;
            if (timerKejar <= 0f)
            {
                // Kehilangan player → kembali patroli
                sedangKejar = false;
                agent.speed = kecepatanPatrol;
                GerakKeWaypoint();
            }
        }
        // ─── Mode Patroli ───
        else if (waypoints.Length > 0)
        {
            if (!agent.pathPending && agent.remainingDistance < 0.5f)
            {
                indexWP = (indexWP + 1) % waypoints.Length;
                GerakKeWaypoint();
            }
        }
    }

    void GerakKeWaypoint()
    {
        if (waypoints.Length == 0) return;
        agent.SetDestination(waypoints[indexWP].position);
    }

    // Saat Sphere Collider trigger menyentuh Player
    void OnTriggerEnter(Collider other)
    {
        if (!other.CompareTag("Player")) return;
        if (GameManager.Instance == null || !GameManager.Instance.gameAktif) return;

        GameManager.Instance.KenaMasalah();

        // Reset enemy setelah menangkap player
        sedangKejar = false;
        agent.speed = kecepatanPatrol;
        GerakKeWaypoint();
    }

    // Tampilkan radius deteksi di Editor
    void OnDrawGizmosSelected()
    {
        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(transform.position, jarakDeteksi);
    }
}
```

### 8.6 Setup Enemy di Editor
1. Drag script `EnemyCar` ke objek `EnemyCar`
2. Di Inspector:
   - **Waypoints → Size**: 4
   - **Element 0**: drag `WP_A`
   - **Element 1**: drag `WP_B`
   - **Element 2**: drag `WP_C`
   - **Element 3**: drag `WP_D`

### 8.7 Buat Prefab Enemy
1. Drag objek `EnemyCar` dari Hierarchy ke folder `Assets/Prefabs`
2. Prefab terbuat — sekarang kamu bisa drag prefab ini ke scene berkali-kali untuk musuh lebih banyak
3. Setiap musuh bisa punya waypoints sendiri

---

## LANGKAH 9 — UI MANAGER

### 9.1 Buat Canvas
1. Hierarchy → klik kanan → **UI > Canvas**
   - Unity otomatis buat EventSystem juga
2. Pilih Canvas → Inspector:
   - **UI Scale Mode**: Scale With Screen Size
   - **Reference Resolution**: 1920 × 1080

### 9.2 Import TextMeshPro (TMP)

Pertama kali membuat Text UI:
1. Klik kanan Canvas → **UI > Text - TextMeshPro**
2. Muncul dialog "TMP Essentials" → klik **Import TMP Essentials**
3. Tunggu selesai
4. Hapus Text sementara tadi (kita buat ulang yang rapi)

### 9.3 Buat Elemen HUD

Buat semua elemen ini di dalam Canvas (klik kanan Canvas untuk tiap elemen):

**❤️ Text Nyawa** (kiri atas):
- **UI > Text - TextMeshPro** → rename: `Text_Nyawa`
- Teks: `❤️ Nyawa: 3` | Font Size: 24

**🍱 Text Makanan** (kiri, bawah Nyawa):
- TMP Text → rename: `Text_Makanan`
- Teks: `🍱 Diantar: 0/3` | Font Size: 22

**⏱️ Text Timer** (tengah atas):
- TMP Text → rename: `Text_Timer`
- Teks: `⏱️ 02:00` | Font Size: 28 | Bold: ✅

**📦 Text Status** (kanan atas):
- TMP Text → rename: `Text_Status`
- Teks: `📦 Tangan Kosong` | Font Size: 20

**📢 Text Pesan** (tengah layar):
- TMP Text → rename: `Text_Pesan`
- Font Size: 30 | Bold: ✅
- Di bagian atas Inspector panel ini: uncheck kotak aktif (disable)

**🔴 Image Flash** (efek kena musuh):
- Klik kanan Canvas → **UI > Image** → rename: `Image_Flash`
- Di Rect Transform: klik ikon anchor presets → pilih stretch ke semua arah
- **Color**: R=255, G=0, B=0, A=0 (merah tapi transparan penuh)

**🏆 Panel Menang:**
- **UI > Panel** → rename: `Panel_Menang`
- Di dalam panel, tambahkan:
  - TMP Text (besar): `🎉 SELAMAT! BERHASIL! 🎉`
  - TMP Text → rename: `Text_Uang` | Teks: `💰 Uang: Rp 0`
  - **UI > Button - TextMeshPro** → rename: `Btn_MainLagi` | Teks tombol: `Main Lagi`
  - Button → rename: `Btn_MenuMenang` | Teks: `Menu Utama`
- **Disable** Panel_Menang (uncheck di Inspector)

**💀 Panel Kalah:**
- UI > Panel → rename: `Panel_Kalah`
- Di dalam:
  - TMP Text (besar): `💀 GAME OVER`
  - TMP Text → rename: `Text_Alasan` | Teks: `Nyawa Habis!`
  - Button → rename: `Btn_CobaLagi` | Teks: `Coba Lagi`
  - Button → rename: `Btn_MenuKalah` | Teks: `Menu Utama`
- **Disable** Panel_Kalah

### 9.4 Buat Script UIManager.cs

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;
using System.Collections;

public class UIManager : MonoBehaviour
{
    public static UIManager Instance;

    [Header("Teks HUD")]
    public TMP_Text textNyawa;
    public TMP_Text textMakanan;
    public TMP_Text textTimer;
    public TMP_Text textStatus;
    public TMP_Text textPesan;

    [Header("Panel Menang")]
    public GameObject panelMenang;
    public TMP_Text textUang;

    [Header("Panel Kalah")]
    public GameObject panelKalah;
    public TMP_Text textAlasan;

    [Header("Efek")]
    public Image imageFlash;

    // Untuk stop coroutine pesan sebelum mulai yang baru
    private Coroutine coroutinePesan;

    // ====================================================
    // SETUP
    // ====================================================

    void Awake()
    {
        if (Instance == null) Instance = this;
        else Destroy(gameObject);
    }

    void Start()
    {
        panelMenang?.SetActive(false);
        panelKalah?.SetActive(false);
        textPesan?.gameObject.SetActive(false);

        if (imageFlash != null)
            imageFlash.color = new Color(1f, 0f, 0f, 0f);
    }

    // ====================================================
    // UPDATE HUD
    // ====================================================

    public void UpdateSemuaUI()
    {
        var gm = GameManager.Instance;
        if (gm == null) return;

        if (textNyawa != null)
            textNyawa.text = "❤️ " + gm.nyawa;

        if (textMakanan != null)
            textMakanan.text = "🍱 " + gm.makananDiantarkan + " / " + gm.targetMakanan;

        if (textStatus != null)
            textStatus.text = gm.sedangBawaMakanan
                ? "🚗 Membawa Ompreng!"
                : "📦 Tangan Kosong";
    }

    public void UpdateTimer(float waktu)
    {
        if (textTimer == null) return;

        int menit = Mathf.FloorToInt(waktu / 60f);
        int detik = Mathf.FloorToInt(waktu % 60f);
        textTimer.text = string.Format("⏱️ {0:00}:{1:00}", menit, detik);

        // Warna merah jika < 30 detik
        textTimer.color = (waktu < 30f) ? Color.red : Color.white;
    }

    // ====================================================
    // PESAN NOTIFIKASI
    // ====================================================

    public void TampilkanPesan(string pesan)
    {
        if (textPesan == null) return;

        // Stop pesan sebelumnya dulu
        if (coroutinePesan != null) StopCoroutine(coroutinePesan);
        coroutinePesan = StartCoroutine(ShowPesan(pesan));
    }

    IEnumerator ShowPesan(string pesan)
    {
        textPesan.text = pesan;
        textPesan.gameObject.SetActive(true);
        yield return new WaitForSeconds(2.5f);
        textPesan.gameObject.SetActive(false);
    }

    // ====================================================
    // EFEK
    // ====================================================

    public void TampilkanEfekKena()
    {
        StartCoroutine(EfekFlash());
    }

    IEnumerator EfekFlash()
    {
        if (imageFlash == null) yield break;
        imageFlash.color = new Color(1f, 0f, 0f, 0.5f); // Flash merah
        yield return new WaitForSeconds(0.25f);
        imageFlash.color = new Color(1f, 0f, 0f, 0f);   // Kembali transparan
    }

    // ====================================================
    // PANEL WIN / LOSE
    // ====================================================

    public void TampilkanMenang(int uang)
    {
        panelMenang?.SetActive(true);
        if (textUang != null)
            textUang.text = "💰 Dapat Uang: Rp " + uang.ToString("N0");
    }

    public void TampilkanKalah(string alasan)
    {
        panelKalah?.SetActive(true);
        if (textAlasan != null)
            textAlasan.text = alasan;
    }
}
```

### 9.5 Setup UIManager di Editor
1. Pilih objek **Canvas** di Hierarchy
2. **Add Component** → drag script `UIManager` ke Canvas
3. Di Inspector UIManager, drag semua elemen UI ke slot-nya:

| Slot Inspector | Drag dari Hierarchy |
|----------------|---------------------|
| Text Nyawa | `Text_Nyawa` |
| Text Makanan | `Text_Makanan` |
| Text Timer | `Text_Timer` |
| Text Status | `Text_Status` |
| Text Pesan | `Text_Pesan` |
| Panel Menang | `Panel_Menang` |
| Text Uang | `Text_Uang` (di dalam Panel_Menang) |
| Panel Kalah | `Panel_Kalah` |
| Text Alasan | `Text_Alasan` (di dalam Panel_Kalah) |
| Image Flash | `Image_Flash` |

### 9.6 Hubungkan Tombol ke GameManager

Untuk setiap tombol di panel:
1. Pilih tombol (misal `Btn_MainLagi`)
2. Di Inspector → bagian **On Click ()** → klik **+**
3. Drag objek `GameManager` ke slot yang muncul
4. Klik dropdown fungsi → pilih:

| Tombol | Fungsi |
|--------|--------|
| `Btn_MainLagi` | `GameManager > RestartGame` |
| `Btn_MenuMenang` | `GameManager > KembaliMenu` |
| `Btn_CobaLagi` | `GameManager > RestartGame` |
| `Btn_MenuKalah` | `GameManager > KembaliMenu` |

---

## LANGKAH 10 — MAIN MENU

### 10.1 Buat Scene MainMenu
1. **File > New Scene** → Basic (Built-in)
2. **File > Save As** → `Assets/Scenes/`, nama: **MainMenu**

### 10.2 Buat Tampilan Menu
1. Buat **Canvas** di scene MainMenu
2. Tambahkan elemen:
   - TMP Text (besar, bold): **MBG LABIRIN 3D**
   - TMP Text (kecil): **Antar Sarapan ke Sekolah!**
   - 3 Button: `Btn_Play`, `Btn_About`, `Btn_Quit`

**Teks tombol:**
- Btn_Play: `▶ MULAI MAIN`
- Btn_About: `ℹ️ TENTANG`
- Btn_Quit: `❌ KELUAR`

3. (Opsional) Buat `Panel_Tentang` berisi info singkat game, disable dulu

### 10.3 Script MainMenu.cs

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class MainMenu : MonoBehaviour
{
    public GameObject panelTentang; // Opsional

    public void TombolMain()
    {
        // Load scene game utama
        SceneManager.LoadScene("GameScene");
    }

    public void TombolTentang()
    {
        // Toggle panel tentang
        if (panelTentang != null)
            panelTentang.SetActive(!panelTentang.activeSelf);
    }

    public void TombolKeluar()
    {
        Debug.Log("Keluar game");
        Application.Quit();
    }
}
```

### 10.4 Hubungkan Tombol
1. Hierarchy → **Create Empty** → rename: `MenuController`
2. Drag script `MainMenu` ke `MenuController`
3. Untuk setiap tombol:
   - **On Click ()** → **+** → drag `MenuController`
   - Pilih fungsi yang sesuai

| Tombol | Fungsi |
|--------|--------|
| `Btn_Play` | `MainMenu > TombolMain` |
| `Btn_About` | `MainMenu > TombolTentang` |
| `Btn_Quit` | `MainMenu > TombolKeluar` |

---

## LANGKAH 11 — BUILD SETTINGS

Daftarkan kedua scene agar `SceneManager.LoadScene` bisa bekerja:

1. **File > Build Settings**
2. Buka scene **MainMenu** di Unity, klik **Add Open Scenes**
3. Buka scene **GameScene**, klik **Add Open Scenes** lagi
4. Atur urutan dengan drag:
   - **Index 0**: `Scenes/MainMenu`
   - **Index 1**: `Scenes/GameScene`
5. Tutup window

---

## LANGKAH 12 — TESTING

### Cara Test
1. Buka scene `GameScene`
2. Klik tombol ▶ **Play** di tengah atas Unity
3. Kontrol: **W/S** atau **↑/↓** = maju/mundur | **A/D** atau **←/→** = belok

### Checklist Testing (centang satu per satu!)

**Player & Kamera:**
- [ ] Mobil bergerak dengan WASD
- [ ] Kamera mengikuti dari belakang
- [ ] Mobil tidak menembus dinding

**Sistem Makanan:**
- [ ] Masuk Kitchen → pesan "Ompreng diambil!"
- [ ] Status berubah jadi "Membawa Ompreng"
- [ ] Masuk Sekolah + bawa makanan → makanan diantar, bangunan jadi hijau
- [ ] Masuk Sekolah tanpa makanan → pesan "Ambil ompreng dulu"
- [ ] Masuk Kitchen lagi saat bawa makanan → pesan "Antar dulu"
- [ ] Setelah 3 sekolah selesai → pesan "Kembali ke Dapur"
- [ ] Kembali ke Dapur setelah semua → MENANG! dapat uang

**Musuh:**
- [ ] Enemy berpatroli antar waypoints
- [ ] Enemy mengejar player saat dekat
- [ ] Tertangkap → flash merah, nyawa berkurang
- [ ] Nyawa 0 → Game Over

**Timer & UI:**
- [ ] Timer berjalan mundur
- [ ] Timer merah saat < 30 detik
- [ ] Timer habis → Game Over
- [ ] Tombol "Main Lagi" → restart level
- [ ] Tombol "Menu Utama" → kembali ke MainMenu

### Troubleshooting Cepat

| Masalah | Kemungkinan Penyebab | Solusi |
|---------|---------------------|--------|
| Player tembus dinding | Rigidbody bermasalah | Cek ada Rigidbody, non-kinematic |
| Trigger tidak bereaksi | Is Trigger belum dicentang | Cek ✅ Is Trigger di Collider |
| Error NullReference | Slot di Inspector kosong | Assign semua public variable di Inspector |
| Enemy tidak bergerak | NavMesh belum di-bake | Bake ulang: Window > AI > Navigation > Bake |
| UIManager.Instance null | Script UIManager tidak ada | Pastikan UIManager.cs ada di Canvas di scene |
| GameManager.Instance null | GameManager objek tidak ada | Cek ada objek "GameManager" dengan script di scene |
| Kamera tidak ikut | Target tidak di-assign | Drag Player ke slot Target di CameraFollow |
| Enemy terbang/tenggelam | NavMesh tidak pas | Cek Agent Height di NavMeshAgent, re-bake |

---

## RINGKASAN STRUKTUR SCENE

```
📁 GameScene
├── 🟡 GameManager (Empty)
│   └── Script: GameManager.cs
│
├── 🔵 Player (Cube)
│   ├── Script: PlayerCar.cs
│   ├── Rigidbody (Freeze RotX, RotZ)
│   ├── Box Collider
│   └── Tag: "Player"
│
├── 📷 Main Camera
│   └── Script: CameraFollow.cs → Target: Player
│
├── 🟨 Kitchen_SPPG (Trigger Zone, Cube tanpa Mesh Renderer)
│   ├── Script: FoodPickup.cs
│   └── Box Collider (Is Trigger ✅)
│
├── 🟨 Building_Kitchen (Cube visual kuning)
│
├── 🟥 Trigger_School_1 (Trigger Zone)
│   ├── Script: DeliveryPoint.cs → Nama: "Sekolah 1", Visual: Building_School_1
│   └── Box Collider (Is Trigger ✅)
│
├── 🏫 Building_School_1 (Cube visual merah→hijau)
│
├── (School_2 dan School_3 sama strukturnya)
│
├── 🟠 EnemyCar (Cube)
│   ├── Script: EnemyCar.cs → Waypoints: [WP_A, WP_B, WP_C, WP_D]
│   ├── Nav Mesh Agent
│   ├── Box Collider (default, untuk dinding)
│   ├── Sphere Collider (Is Trigger ✅, Radius 1.2)
│   └── Tag: "Enemy"
│
├── 📍 WP_A, WP_B, WP_C, WP_D (Empty — titik waypoint)
│
└── 🖥️ Canvas
    ├── Script: UIManager.cs (semua slot diisi)
    ├── Text_Nyawa, Text_Makanan, Text_Timer, Text_Status
    ├── Text_Pesan (disabled)
    ├── Image_Flash (alpha 0)
    ├── Panel_Menang (disabled) + Text_Uang + Btn_MainLagi + Btn_MenuMenang
    └── Panel_Kalah (disabled) + Text_Alasan + Btn_CobaLagi + Btn_MenuKalah

📁 MainMenu Scene
└── 🖥️ Canvas
    └── MenuController (Empty)
        └── Script: MainMenu.cs
```

---

## 🚀 PENGEMBANGAN LANJUTAN

Setelah core loop jalan, kamu bisa tambahkan:

### Level Selanjutnya
- Buat scene baru `Level2`, `Level3` dengan labirin lebih rumit
- Tambah lebih banyak musuh
- Timer lebih pendek
- Ubah `SceneManager.LoadScene("Level2")` untuk lanjut ke level berikutnya

### Audio
```csharp
// Di GameManager.cs, tambahkan:
public AudioClip soundAmbil, soundAntar, soundKena, soundMenang;
AudioSource audioSource;

void Start() {
    audioSource = GetComponent<AudioSource>();
    // ...
}

// Saat ambil makanan di MasukDapur():
audioSource.PlayOneShot(soundAmbil);

// Saat antar makanan di AntarMakanan():
audioSource.PlayOneShot(soundAntar);
```

### Simpan Skor Tertinggi
```csharp
// Simpan:
PlayerPrefs.SetInt("Highscore", uang);
PlayerPrefs.Save();

// Baca:
int highscore = PlayerPrefs.GetInt("Highscore", 0);
```

### Model 3D yang Lebih Bagus
- Buka **Window > Asset Store** di Unity
- Cari "free car 3D model" atau "food delivery car"
- Download & import, ganti Cube dengan model asli

### Mobile (Joystick Virtual)
- Asset Store: cari "Joystick Pack" (gratis)
- Ganti `Input.GetAxis()` dengan input dari joystick virtual

---

## 🎯 ALUR GAME LENGKAP (DIAGRAM FINAL)

```
[MAIN MENU]
    ├── TENTANG → Panel Info
    ├── KELUAR → Exit App
    └── MAIN ──────────────────────────────────────────────┐
                                                            ↓
                                            [LOAD GAME SCENE]
                                                            ↓
                              Inisialisasi: Nyawa=3, Makanan=0, Timer=120s
                                                            ↓
                                    ┌──────[PLAYER BERGERAK]◄───────────────┐
                                    ↓               ↓                ↓       │
                            [Masuk Dapur]   [Masuk Sekolah]  [Kena Musuh]   │
                                    ↓               ↓                ↓       │
                        Semua sudah antar?  Bawa makanan?     Nyawa -= 1     │
                            Ya  │  Tidak     Ya  │  Tidak    Nyawa == 0?     │
                                ↓     ↓         ↓      ↓     Ya │  Tidak    │
                           [MENANG] Ambil  Makanan+1  Pesan  [OVER] Respawn─┘
                           Dapat   Baru   Sekolah    "Ambil         ke Dapur
                           Uang         jadi Hijau   Dulu!"
                                ↓
                         [WIN SCREEN]
                         Tampilkan uang
                         ↓              ↓
                     Main Lagi     Menu Utama
                         ↓              ↓
                      [RESTART]    [MAIN MENU]

         Timer habis di mana saja → [GAME OVER SCREEN]
```

---

## ⚡ TIPS AKHIR UNTUK PEMULA

1. **Test sering** — klik Play setelah setiap langkah untuk cek apakah masih berjalan
2. **Simpan sering** — Ctrl+S setelah setiap perubahan
3. **Baca error** — error di Console (bawah Unity) biasanya menunjuk langsung ke masalahnya
4. **Mulai simple** — labirin sederhana dulu, musuh satu dulu, baru tambah fitur
5. **Gunakan Debug.Log()** — cetak pesan di Console untuk lacak masalah: `Debug.Log("Sampai sini!");`
6. **Backup project** — copy folder project ke tempat lain secara berkala

---

**🎉 Selamat! Core loop game MBG Labirin 3D kamu sudah jalan!**

*Dari sini, kamu tinggal mempercantik visual, menambahkan audio, dan memperluas konten. Yang terpenting: game sudah bisa dimainkan dari awal sampai akhir!*
