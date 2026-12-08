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
  libxi-dev libxkbcommon-dev libxkbcommon-x11-dev \
  libxkbregistry-dev libxkbfile-dev libsm-dev libice-dev
```

> **Notas y problemas conocidos en Ubuntu 24.04 (`noble`):**
> * **`xkbregistry` / `xkbfile` / `SM;ICE`:** `src/lib/platform/CMakeLists.txt` requiere `libxkbregistry-dev` (incluido arriba).
> * **Versión de Qt 6 (`>= 6.7.0`):** Ubuntu 24.04 incluye Qt `6.4.2` en `apt`, pero Deskflow 1.27 requiere Qt `6.7.0` o superior (usa APIs como `QList::indexOf(..., Qt::CaseSensitivity)`). Si `cmake` falla por la versión de Qt, puedes instalar Qt 6.8.3 en tu carpeta de usuario con `aqtinstall`:
>   ```bash
>   python3 -m venv --without-pip /tmp/aqt-venv
>   curl -sS https://bootstrap.pypa.io/get-pip.py | /tmp/aqt-venv/bin/python3
>   /tmp/aqt-venv/bin/pip install aqtinstall
>   /tmp/aqt-venv/bin/aqt install-qt linux desktop 6.8.3 linux_gcc_64 -O ~/Qt
>   ```
>   Y después pasar `-DCMAKE_PREFIX_PATH=~/Qt/6.8.3/gcc_64` a `cmake`.
> * **`libei >= 1.3` y `libportal >= 0.9.1` (Wayland):** Ubuntu 24.04 incluye `libei 1.2.1` y `libportal 0.7.1`. Si estás usando sesión **X11** y no necesitas captura Wayland, en `src/lib/platform/CMakeLists.txt` quita `REQUIRED` de `pkg_check_modules(LIBEI ...)` y `pkg_check_modules(LIBPORTAL ...)` y condiciona `target_compile_definitions(platform PUBLIC WINAPI_LIBEI ...)` a `if(LIBEI_FOUND)` / `if(LIBPORTAL_FOUND)`.

### 2.2. Compilar e instalar
```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF
# Si usas Qt instalado con aqtinstall:
# cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF -DCMAKE_PREFIX_PATH=~/Qt/6.8.3/gcc_64
cmake --build build -j$(nproc)
sudo cmake --install build
```
Los binarios (`deskflow-core`, `deskflow`) se instalarán en `/usr/local/bin/` (o en `~/.local/bin/` si pasas `-DCMAKE_INSTALL_PREFIX=~/.local` para instalar sin `sudo`).
Si compilaste con Qt en `~/Qt/6.8.3/gcc_64` y falta `libxcb-cursor0`, ejecuta el servidor headless con:
```bash
LD_LIBRARY_PATH=~/Qt/6.8.3/gcc_64/lib QT_QPA_PLATFORM=offscreen DISPLAY=:0 ~/.local/bin/deskflow-core server
```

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
Si compilaste con Qt 6.8 en `~/Qt`, primero instala `libxcb-cursor0` (una sola vez):
```bash
sudo apt install -y libxcb-cursor0
```
Luego abre la aplicación gráfica:
```bash
LD_LIBRARY_PATH=~/Qt/6.8.3/gcc_64/lib DISPLAY=:0 ~/.local/bin/deskflow
```
*(Si instalaste en `/usr/local/bin` con Qt del sistema, basta con `deskflow`).*

* **Acceso directo en el menú (Lubuntu / LXQt):** `cmake --install` crea `~/.local/share/applications/org.deskflow.deskflow.desktop`. Si compilaste con Qt 6.8 en `~/Qt`, cambia `Exec=` a:
  ```ini
  Exec=env LD_LIBRARY_PATH=/home/<usuario>/Qt/6.8.3/gcc_64/lib /home/<usuario>/.local/bin/deskflow
  ```
  *(Y si `~/.local/share/applications` acaba de crearse, reinicia el panel con `pkill lxqt-panel && DISPLAY=:0 nohup lxqt-panel >/dev/null 2>&1 &` para verlo en **Accesorios**).*

* **Servidor:** Selecciona **Server**, pulsa **Configure server** y organiza las pantallas según su posición física.
* **Cliente:** Selecciona **Client**, introduce la **IP del servidor** y pulsa **Start**.

### Alternar entre modo *headless* y modo visual (UI)
Ambos modos comparten la misma configuración en `~/.config/Deskflow/` (`Deskflow.conf` y `deskflow-server.conf`), pero **no pueden ejecutarse a la vez** porque usan el puerto `24800`:

* **Pasar de *headless* a visual (UI):**
  ```bash
  pkill -f deskflow-core
  LD_LIBRARY_PATH=~/Qt/6.8.3/gcc_64/lib DISPLAY=:0 ~/.local/bin/deskflow
  ```
* **Pasar de visual (UI) a *headless*:**
  Cierra la ventana de `deskflow` y lanza el servidor en segundo plano:
  ```bash
  LD_LIBRARY_PATH=~/Qt/6.8.3/gcc_64/lib QT_QPA_PLATFORM=offscreen DISPLAY=:0 ~/.local/bin/deskflow-core server &
  ```

### Modo *headless* (sin interfaz gráfica, `deskflow-core`)
`deskflow-core` permite ejecutar Deskflow sin ventana gráfica (ideal para servidores o sesiones sin UI). En Deskflow 1.27 utiliza dos archivos en `~/.config/Deskflow/`:
* **`Deskflow.conf`:** ajustes generales y definición de equipos (`[core]`, `[computer_<nombre>]`).
* **`deskflow-server.conf`:** enlaces entre pantallas (`section: links`) y opciones (`section: options`).

* **Como Servidor (headless con X11):**
  ```bash
  # Si compilaste con Qt 6.8 en ~/Qt y no tienes libxcb-cursor0, usa QT_QPA_PLATFORM=offscreen:
  LD_LIBRARY_PATH=~/Qt/6.8.3/gcc_64/lib QT_QPA_PLATFORM=offscreen DISPLAY=:0 ~/.local/bin/deskflow-core server
  ```
* **Como Cliente:**
  ```bash
  deskflow-core client -s ~/.config/Deskflow/Deskflow.conf
  ```
*(Usa `deskflow-core --help` para ver todas las opciones; recuerda no ejecutar a la vez la UI y el servidor headless en el mismo puerto `24800`).*

#### Configurar posición de pantallas (modo *headless*)
Para que el ratón y el teclado pasen de un equipo a otro al llegar al borde de la pantalla:

1. **Declara el cliente** en `~/.config/Deskflow/Deskflow.conf` (el nombre debe coincidir con el `computerName` del PC cliente):
   ```ini
   [computer_mi-portatil]
   name=mi-portatil
   ```
2. **Enlaza las pantallas en ambos sentidos** (`left`, `right`, `up` o `down`) en `~/.config/Deskflow/deskflow-server.conf`:
   ```text
   section: links
   	mi-servidor:
   		right = mi-portatil
   	mi-portatil:
   		left = mi-servidor
   end
   ```
3. **Reinicia `deskflow-core server`** para aplicar los cambios y conecta el cliente a la IP del servidor (puerto `24800`).

#### Ejemplo de topología con varios PCs (ej. 10 equipos en cuadrícula 2×5)
Con muchos equipos conviene organizarlos en **cuadrícula 2D** (`left`, `right`, `up`, `down`) en lugar de una sola fila larga; todos los clientes se conectan a la misma IP del servidor (puerto `24800`):

```text
+------------------+     +------------------+     +------------------+     +------------------+     +------------------+
|  pc-01 (SERVER)  | <-> |      pc-02       | <-> |      pc-03       | <-> |      pc-04       | <-> |      pc-05       |
+------------------+     +------------------+     +------------------+     +------------------+     +------------------+
         ^                        ^                        ^                        ^                        ^
         | up / down              | up / down              | up / down              | up / down              | up / down
         v                        v                        v                        v                        v
+------------------+     +------------------+     +------------------+     +------------------+     +------------------+
|      pc-06       | <-> |      pc-07       | <-> |      pc-08       | <-> |      pc-09       | <-> |      pc-10       |
+------------------+     +------------------+     +------------------+     +------------------+     +------------------+
```

*(Consejo: en `section: options` de `deskflow-server.conf` puedes usar `switchDelay = 250` o `switchDoubleTap = 250` para evitar saltos accidentales al tocar un borde. Si prefieres cambiar de PC sin mover el ratón por los bordes, usa **hotkeys** como `switchToScreen` / `switchInDirection` desde *Configure server → Hotkeys*, o bloquea los bordes con `Scroll Lock`).*
