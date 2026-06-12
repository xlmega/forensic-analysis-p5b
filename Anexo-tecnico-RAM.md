# Obtención de símbolos del kernel e identificación del sistema operativo con Volatility 3

## 1. Introducción

Se identificó el kernel del sistema a partir del volcado de memoria y se generó el fichero JSON de símbolos correspondiente para que Volatility pudiera interpretar correctamente las estructuras internas de Linux.

---

## 2. Identificación del sistema operativo

Se identificó el sistema operativo mediante:

```bash
vol3 -f RAM.bin banners.Banners
```

Resultado:

* Sistema operativo: Linux (Ubuntu)
* Kernel: 4.4.0-1061-aws
* Arquitectura: x86_64

---

## 3. Problema inicial: ausencia de símbolos del kernel

Al ejecutar:

```bash
vol3 -f RAM.bin linux.pslist
```

Se obtuvo un error indicando que faltaban símbolos del kernel, lo que impedía a Volatility interpretar correctamente la memoria.

---

## 4. Generación de símbolos del kernel

### 4.1 Instalación de dependencias

```bash
sudo apt update
sudo apt install golang-go -y
```

---

### 4.2 Descarga y compilación de dwarf2json

```bash
git clone https://github.com/volatilityfoundation/dwarf2json
cd dwarf2json
go build
```

---

### 4.3 Descarga del kernel con símbolos

```bash
mkdir -p ~/kernel_dbg
cd ~/kernel_dbg
wget http://ddebs.ubuntu.com/pool/main/l/linux-aws/linux-image-4.4.0-1061-aws-dbgsym_4.4.0-1061.70_amd64.ddeb
```

---

### 4.4 Extracción del paquete

```bash
dpkg-deb -x linux-image-4.4.0-1061-aws-dbgsym_4.4.0-1061.70_amd64.ddeb extracted
```

---

### 4.5 Localización del vmlinux

```bash
find extracted -name "vmlinux*"
```

Resultado esperado:

```bash
extracted/usr/lib/debug/boot/vmlinux-4.4.0-1061-aws
```

---

### 4.6 Generación del JSON de símbolos

```bash
cd ~/volatility3/dwarf2json
./dwarf2json linux --elf ~/kernel_dbg/extracted/usr/lib/debug/boot/vmlinux-4.4.0-1061-aws > 4.4.0-1061-aws.json
```

---

### 4.7 Integración en Volatility

```bash
mkdir -p ~/.volatility3/symbols/linux
mv 4.4.0-1061-aws.json ~/.volatility3/symbols/linux/
```
