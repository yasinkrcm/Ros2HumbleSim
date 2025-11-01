# TurtleBot3 SLAM & Nav2 Kontrol Rehberi

Bu rehber, TurtleBot3 robotunu Gazebo ortamında çalıştırarak SLAM ile harita oluşturma ve Nav2 ile otonom navigasyonu adım adım gösterir.

---

## Gereksinimler

- ROS 2 (Humble veya uygun sürüm)
- TurtleBot3 paketleri
- Gazebo
- RViz

---

## Adım 1: Robotu Gezdir ve Harita Oluştur

1. **Terminal 3’ü açın ve teleop başlatın:**
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard cmd_vel:=cmd_vel
```
2. **WASD tuşları ile robotu hareket ettirin:**
   - `W` → ileri  
   - `S` → geri  
   - `A` → sol  
   - `D` → sağ  
   - `K` → dur  
   - `Shift + J/L` → yanlara kayma (holonomic)  

> Robotu tüm ortamda gezdirin, RViz’de harita oluşacaktır.

---

## Adım 2: RViz’de Haritayı İzle

- **Map** → Topic: `/map`  
- **LaserScan** → Topic: `/scan`  
- **RobotModel** → Görünür  

> Harita gri → siyah → beyaz olarak güncellendikçe SLAM çalışıyor demektir.

---

## Adım 3: Haritayı Kaydet

1. **Terminal 4’ü açın ve haritayı kaydedin:**
```bash
ros2 run nav2_map_server map_saver_cli -f ~/my_map
```
2. **Çıktı örneği:**
```
[INFO] Received a XXX x XXX map @ 0.05 m/pix
[INFO] Writing map to /home/yasinkrcm/my_map.pgm and /home/yasinkrcm/my_map.yaml
```

> Bu adım sonunda `~/my_map.pgm` ve `~/my_map.yaml` dosyaları oluşur.

---

## Adım 4: Nav2 ile Otonom Navigasyon

1. **Terminal 5’te Nav2’yi başlatın:**
```bash
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=true
```
2. **RViz’de:**
   - `2D Pose Estimate` → Robotu haritaya yerleştirin  
   - `Nav2 Goal` → Hedef verin → Robot otonom gider

---

## Doğru Çalışma Sırası

```bash
# Terminal 1: Gazebo
export TURTLEBOT3_MODEL=waffle
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

# Terminal 2: SLAM
ros2 launch nav2_bringup slam_launch.py use_sim_time:=true

# Terminal 3: Teleop (robotu manuel hareket ettirmek için)
ros2 run teleop_twist_keyboard teleop_twist_keyboard cmd_vel:=cmd_vel

# Terminal 4: Haritayı kaydet
ros2 run nav2_map_server map_saver_cli -f ~/my_map

# Terminal 5: Nav2 (Otonom navigasyon)
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=true
```

---

## Kontrol Komutları

```bash
# cmd_vel yayını kontrolü
ros2 topic echo /cmd_vel

# map frame kontrolü
ros2 topic echo /tf | grep map -A 2

# Harita yayınlanıyor mu?
ros2 topic echo /map
```

---

## Sonuç

| Durum                  | Çalışıyor mu? |
|------------------------|---------------|
| teleop_twist_keyboard  | EVET          |
| Robot hareket ediyor   | EVET          |
| SLAM harita oluşturuyor| EVET          |
| map frame’i var        | EVET          |
| Nav2 çalışıyor         | EVET          |

> Artık robotu WASD ile manuel kontrol edebilir, SLAM ile harita oluşturabilir, haritayı kaydedip Nav2 ile otonom navigasyonu test edebilirsiniz.

---

## Sıradaki Adımlar

- **Haritayı kaydet:** `~/my_map.yaml` + `.pgm` oluşturun ve Nav2 ile test edin  
- **Telefonla kontrol:** Web joystick + canlı kamera kurulumu