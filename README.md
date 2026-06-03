# 🔍 Reconocimiento de Red con Nmap

> Laboratorio de exploración y análisis de puertos en entorno virtualizado con Kali Linux y Ubuntu Server.

---

## 📋 Descripción

Configuración de un entorno de hacking ético con dos máquinas virtuales (Kali Linux y Ubuntu Server) sobre KVM/QEMU.  
Se realizó reconocimiento completo de la red objetivo usando distintas técnicas de escaneo con **Nmap**, incluyendo detección de servicios, versiones y evasión de firewalls.

---

## 🛠️ Stack y Herramientas

| Tecnología | Uso |
|-----------|-----|
| Kali Linux | Máquina atacante |
| Ubuntu Server 25.10 | Máquina objetivo |
| KVM / QEMU | Hipervisor de virtualización |
| Nmap 7.95 | Escaneo y reconocimiento |
| OpenSSH | Acceso remoto a las VMs |

---

## ⚙️ Entorno Configurado

- Red interna: `192.168.122.0/24`
- Kali Linux: `192.168.122.88`
- Ubuntu Server: `192.168.122.74`
- Servicios instalados en el objetivo: **Apache 2.4.64**, **MySQL 8.x**, **OpenSSH 10.0p2**

---

## 🔬 Técnicas de Escaneo Aplicadas

### Escaneo básico
```bash
nmap 192.168.122.74
# Puertos encontrados: 22/tcp (SSH), 80/tcp (HTTP), 3306/tcp (MySQL)
```

### Escaneo forzado de paquetes fragmentados (evasión de firewall)
```bash
nmap -f 192.168.122.74
```

### Ping scan (descubrimiento de hosts)
```bash
nmap -sn 192.168.122.74
```

### Bypass de firewall estricto
```bash
nmap -Pn 192.168.122.74
```

### Detección de servicios y versiones
```bash
nmap -sV 192.168.122.74
# Resultado:
# 22/tcp  open  ssh    OpenSSH 10.0p2 Ubuntu
# 80/tcp  open  http   Apache httpd 2.4.64
# 3306/tcp open mysql  MySQL (unauthorized)
```

### Escaneo de rango de puertos específico
```bash
nmap -p 20-80 192.168.122.74
```

### Escaneo agresivo (laboratorio)
```bash
nmap -T4 192.168.122.74
```

---

## 📊 Resultados

| Puerto | Estado | Servicio | Versión |
|--------|--------|----------|---------|
| 22/tcp | open | SSH | OpenSSH 10.0p2 Ubuntu |
| 80/tcp | open | HTTP | Apache httpd 2.4.64 |
| 3306/tcp | open | MySQL | MySQL (unauthorized) |

---

## 🧠 Aprendizajes

- Diferencias entre técnicas de escaneo activo y pasivo
- Cómo los firewalls responden ante distintos tipos de paquetes
- Identificación de versiones de servicios como vector para búsqueda de vulnerabilidades
- Uso de `-f` (fragmentación) para evadir IDS básicos

---

## ⚠️ Aviso Legal

Este laboratorio fue realizado en un entorno **aislado y controlado** con fines **educativos**.  
No aplicar estas técnicas en redes o sistemas sin autorización expresa.
