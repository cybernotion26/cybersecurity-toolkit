# Busqueda de Informacion

## 1. Subfinder 

- **Categoría:** Reconocimiento
- **Función:** Enumeración pasiva de subdominios

**Instalación (Kali Linux):**

```bash
sudo apt install subfinder
```

**Comando básico:**

```bash
subfinder -d example.com
```

---
## 2. Nmap

- **Categoría:** Reconocimiento y escaneo de redes.
- **Función:** Descubrimiento de hosts, escaneo de puertos y detección de servicios y versiones.
- **Tipo:** Enumeracion activa.

# Laboratorio: Kali Linux + Metasploitable 2

- **Categoría:** Configuración de laboratorio y reconocimiento de redes
- **Red:** Host-only (VMware)
- **Herramienta principal:** Nmap

---

## 1. Identificar la interfaz de red

En ambas máquinas:

```bash
ip a
```

Muestra las interfaces de red y sus direcciones IP. En Metasploitable también puedes utilizar:

```bash
ifconfig
```

## 2. Consultar la tabla de rutas

```bash
ip route
```

Muestra las rutas de red configuradas en el sistema.

## 3. Comprobar conectividad

Desde Kali Linux:

```bash
ping -c 4 DIRECCION_IP_METASPLOITABLE
```

Envía cuatro paquetes para comprobar si existe comunicación con Metasploitable.

## 4. Identificar los equipos activos

```bash
nmap -sn RANGO_DE_RED
```

Descubre los hosts activos dentro del rango (por ejemplo, `192.168.56.0/24`).

## 5. Escanear puertos

```bash
nmap DIRECCION_IP_METASPLOITABLE
```

Identifica los puertos TCP abiertos (por defecto revisa los 1000 más comunes).

## 6. Detectar servicios y versiones

```bash
nmap -sV DIRECCION_IP_METASPLOITABLE
```

Intenta identificar los servicios y sus versiones.

## 7. Identificar el sistema operativo

```bash
sudo nmap -O DIRECCION_IP_METASPLOITABLE
```

Intenta detectar el sistema operativo del objetivo.

## 8. Otros comandos de Nmap

Sustituye `IP` por la dirección de Metasploitable.

| Comando | Para qué sirve |
|---|---|
| `nmap -p- IP` | Escanear todos los puertos TCP |
| `nmap -p 21,22,80 IP` | Escanear puertos concretos |
| `nmap -sC IP` | Ejecutar los scripts básicos |
| `sudo nmap -sS IP` | Escaneo SYN, sin completar la conexión |
| `sudo nmap -sU --top-ports 20 IP` | Revisar los 20 puertos UDP más comunes |
| `nmap -Pn IP` | Escanear aunque no responda al descubrimiento |
| `nmap -sV --reason IP` | Ver por qué se asigna cada estado |
| `nmap -sV -oA evidencia_01 IP` | Guardar los resultados en tres formatos |

## 9. Verificar la integridad de los resultados

```bash
sha256sum evidencia_01.* > hashes.txt
```

---

> **Nota:** ejecuta los escaneos únicamente en máquinas propias o entornos autorizados.
