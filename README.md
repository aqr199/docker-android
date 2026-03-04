# 建立 Redroid 執行環境

## 安裝 ubuntu 24.04.4 server

ubuntu-24.04.4-live-server-amd64.iso

### 更新系統並安裝必要的驅動

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y linux-modules-extra-$(uname -r)
```

### 載入核心模組
在 Ubuntu 24.04 中，通常需要手動載入這些模組：

```
sudo modprobe binder_linux devices="binder,hwbinder,vndbinder"
sudo modprobe ashmem_linux (這個不需要)
```

檢查是否成功載入：

```
lsmod | grep -e binder -e ashmem
```

### 安裝 Docker

```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### 將目前使用者加入 docker 群組（免 sudo 執行）

```
sudo usermod -aG docker $USER
```

!!! 註：執行完後請重新登入或下指令 `newgrp docker` 生效

### 建立網路

```
docker network create inside_net
docker network create -d macvlan \
  --subnet=192.168.50.0/24 \
  --gateway=192.168.50.1 \
  -o parent=<網卡名稱> \
  network_pd
```

### macvlan 錯誤

Error response from daemon: failed to set up container networking: failed to create the macvlan port: operation not supported

### 檢查模組是否已載入

```
lsmod | grep macvlan
```

### 如果沒反應，請手動載入

```
sudo modprobe macvlan
```

### 系統自動載入

sudo nano /etc/modules

```
macvlan
```




## 啟動 redroid

測試可用

```
redroid/redroid:11.0.0-latest
redroid/redroid:12.0.0-latest
redroid/redroid:13.0.0-latest
redroid/redroid:14.0.0-latest
redroid/redroid:15.0.0-latest
teddynight/redroid16:latest
```

!!! docker-compose.yaml

```
services:
  redroid16:
    image: teddynight/redroid16:latest
    container_name: redroid16
    privileged: true
    restart: always
    command:
      - androidboot.redroid_width=720
      - androidboot.redroid_height=1280
      - androidboot.redroid_dpi=320
      - redroid.ashmem=memfd
      - androidboot.use_memfd=1
      - androidboot.redroid_gpu_mode=auto
      - ro.boot.redroid_audio=null
      - androidboot.redroid_audio=none
      - androidboot.redroid_fps=10
      - ro.audio.flinger_standalone=1
    networks:
      inside_net:
      network_pd:
          ipv4_address: 192.168.50.126
    volumes:
      - ./data:/data
networks:
  inside_net:
    external: true
  network_pd:
    external: true
```

## 檢視畫面

### 使用 scrcpy 連線

https://github.com/Genymobile/scrcpy

連線指令(windows)

```
adb.exe connect 192.168.50.126:5555
scrcpy.exe -s 192.168.50.126:5555
```

### 使用 ws-scrcpy 連線

建立 ws-scrcpy, 當前 NetrisTV/ws-scrcpy 無法使用 node:25 

```
docker build -f Dockerfile.ws-scrcpy -t aqr199/ws-scrcpy:node22 .
```

啟動 docker-compose.yaml

```
services:
  # 不需要對外開放 ports，除非你想從開發機用 adb connect 連進來
  ws-scrcpy:
    image: aqr199/ws-scrcpy:node22
    container_name: ws-scrcpy
    restart: always
    networks:
        inside_net:
        network_pd:
            ipv4_address: 192.168.50.125
networks:
  inside_net:
    external: true
  network_pd:
    external: true
    
```

!!! 啟動後, 要透過 ADB 連線 redroid16

```
docker compose exec ws-scrcpy adb connect redroid16:5555
```

!!! 透過網頁連線畫面, 192.168.50.125:8000


## 自建 redroid (android-15.0.0_r36)

### 建立建置用環境

```
docker build -f Dockerfile.redroid-builder --build-arg userid=$(id -u) --build-arg groupid=$(id -g) --build-arg username=builder -t aqr199/redroid-builder:ubuntu24 .
```

### 啟動建置環境

!!! docker-compose.yml

```
services:
  redroid-builder:
    image: aqr199/redroid-builder:ubuntu24
    container_name: redroid-builder
    hostname: redroid-builder
    # 啟用互動模式 (對應 -it)
    stdin_open: true
    tty: true
    # 掛載磁碟卷 (對應 -v)
    volumes:
      - ./data:/home/builder/redroid
      - ./patches:/home/builder/redroid-patches
    # 預設工作目錄 (如果你在 Dockerfile 有設，這裡可省略)
    working_dir: /home/builder
    restart: "no"
    cpus: 20.0
    mem_limit: 20g
    mem_swappiness: 0
```

### 進入 建置環境

```
docker compose exec redroid-builder bash
```

選擇建置版本, 要參考 remote-android/redroid-patches 列出的項目

!!! 下載需要的檔案

```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

mkdir ~/redroid && cd ~/redroid

# check supported branch in https://github.com/remote-android/redroid-patches.git
repo init -u https://android.googlesource.com/platform/manifest --git-lfs --depth=1 -b android-15.0.0_r36

# add local manifests
git clone https://github.com/remote-android/local_manifests.git ~/redroid/.repo/local_manifests -b 15.0.0

# sync code
# --no-tags：不下載標籤（Tags）。這可以減少大量不必要的 metadata 傳輸。
# --no-clone-bundle：跳過下載 bundle 檔案，直接從 Git 伺服器進行 clone。在某些網路環境下（如代理或特定的基礎設施），這能避免連線中斷。
repo sync -c --no-tags --no-clone-bundle

# apply redroid patches
# 如果要清除 patches
# repo forall -c "git am --abort 2>/dev/null || true"
# find ~/redroid -type f -name '*.rej' -exec rm -rf {} \;
git clone https://github.com/remote-android/redroid-patches.git ~/redroid-patches
~/redroid-patches/apply-patch.sh ~/redroid

```

!!! 開始建置

```
. build/envsetup.sh

# lunch 後面的參數, 要看 device/redroid/AndroidProducts.mk
lunch redroid_x86_64_only-ap3a-userdebug

# 預設會使用全部CPU, 要限制CPU數量, 留4~8個以上給 HOST
m -j12
```

!!! 注意事項
A. 要注意CPU使用量, 保留4~8核給主機, container 執行時也不能使用全部。


## 進階

### 增加 ARM 指令集轉譯層(尚未研究)

做法：從 Intel 或 Google 的系統鏡像中提取 libhoudini (Intel) 或 libndk_translation (Google)，並配置 ro.dalvik.vm.native.bridge 屬性。


## 自建 redroid (android-16.0.0_r2)

目前 android-16 有點問題, 下載檔案時要做一些調整

```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

mkdir ~/redroid && cd ~/redroid

# check supported branch in https://github.com/remote-android/redroid-patches.git
repo init -u https://android.googlesource.com/platform/manifest --git-lfs --depth=1 -b android-16.0.0_r2

# add local manifests

mkdir ~/redroid/.repo/local_manifests

cat <<EOF > ~/redroid/.repo/local_manifests/redroid.xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
    <remote name="redroid" fetch="https://github.com/remote-android/" revision="redroid-16.0.0" />
    <!-- Our own components -->
    <project path="device/redroid" name="device_redroid" groups="redroid" remote="redroid" />
    <project path="device/redroid-prebuilts" name="device_redroid-prebuilts" groups="redroid" remote="redroid" revision="master" clone-depth="1" />
    <project path="hardware/redroid/c2" name="redroid-c2" groups="redroid" remote="redroid" revision="master" />
    <project path="hardware/redroid/omx" name="redroid-omx" groups="redroid" remote="redroid" revision="master" />
    <project path="vendor/redroid" name="vendor_redroid" groups="redroid" remote="redroid" revision="master" />

</manifest>
EOF

# sync code
repo sync -c --no-tags --no-clone-bundle

# apply redroid patches
git clone https://github.com/TeddyNight/redroid-patches.git ~/redroid-patches
~/redroid-patches/apply-patch.sh ~/redroid

```



