# Manual de Instalación y Uso de Deskflow (`fenixninja/deskflow`)

Este manual sirve de guía rápida para clonar, compilar, instalar y ejecutar nuestro *fork* de **Deskflow** en **Lubuntu/Ubuntu**, **Windows** y **macOS**.

---

## 1. Clonar el repositorio

```bash
git clone https://github.com/fenixninja/deskflow.git
cd deskflow
```

---

## 2. Instalación en Lubuntu / Ubuntu / Debian

### 2.1. Dependencias de compilación
```bash
sudo apt update
sudo apt install -y \
  git cmake build-essential ninja-build \
  qt6-base-dev qt6-tools-dev qt6-tools-dev-tools \
  libssl-dev libx11-dev libxtst-dev libxinerama-dev libxrandr-dev \
  libxi-dev libxkbcommon-dev libxkbcommon-x11-dev
```

### 2.2. Compilar e instalar
```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
sudo cmake --install build
```
Los binarios (`deskflow-gui`, `deskflow-core`, `deskflow-daemon`) se instalarán en `/usr/local/bin/`.

### 2.3. Inicio automático tras reinicio (Lubuntu / LXQt)
```bash
mkdir -p ~/.config/autostart
cp deploy/linux/org.deskflow.deskflow.desktop ~/.config/autostart/
```

---

## 3. Instalación en Windows

* **Opción rápida (recomendada si no vas a modificar código en ese equipo):**
  Descarga el instalador `.msi` / `.exe` desde [GitHub Releases](https://github.com/deskflow/deskflow/releases).
* **Compilar desde nuestro fork:**
  Requiere **Visual Studio 2022** (C++), **CMake**, **Ninja**, **Qt 6** y **OpenSSL**:
  ```powershell
  cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
  cmake --build build
  ```

---

## 4. Instalación en macOS

* **Opción rápida (recomendada si no vas a modificar código en ese equipo):**
  Descarga el `.dmg` desde [GitHub Releases](https://github.com/deskflow/deskflow/releases) o instala vía Homebrew:
  ```bash
  brew install --cask deskflow
  ```
* **Compilar desde nuestro fork:**
  Requiere **Xcode Command Line Tools**, **CMake**, **Ninja**, **Qt 6** y **OpenSSL** (vía Homebrew):
  ```bash
  brew install cmake ninja qt@6 openssl
  cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
  cmake --build build -j$(sysctl -n hw.ncpu)
  ```
*(En macOS es necesario conceder permisos de **Accesibilidad** en Ajustes del Sistema > Privacidad y seguridad).*

---

## 5. Abrir el puerto en el Firewall (Solo en el Servidor)

Deskflow usa por defecto el puerto **24800 (TCP)**.

* **Lubuntu / Ubuntu (UFW):**
  ```bash
  sudo ufw allow 24800/tcp
  sudo ufw reload
  ```
  *(Opcional, restringido a tu red local):*
  ```bash
  sudo ufw allow from 192.168.1.0/24 to any port 24800 proto tcp
  ```
* **Con `iptables`:**
  ```bash
  sudo iptables -A INPUT -p tcp --dport 24800 -j ACCEPT
  ```
* **Comprobar que el servidor está escuchando:**
  ```bash
  ss -tulpn | grep 24800
  ```

---

## 6. Ejecución

### Desde interfaz gráfica (UI)
```bash
deskflow-gui
```
* **Servidor:** Selecciona **Server**, pulsa **Configure server** y organiza las pantallas según su posición física.
* **Cliente:** Selecciona **Client**, introduce la **IP del servidor** y pulsa **Start**.

### Desde terminal (sin interfaz gráfica)
* **Como Servidor:**
  ```bash
  deskflow-core server -f -c /ruta/a/tu/deskflow.conf
  ```
* **Como Cliente:**
  ```bash
  deskflow-core client -f <IP_DEL_SERVIDOR>
  ```
*(Quita `-f` si no quieres verlo en primer plano; usa `deskflow-core --help` para ver todas las opciones).*
