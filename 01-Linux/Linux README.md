# Linux Command Toolkit

Manual de consulta para Kali Linux, Ubuntu, Debian y Linux en general.

## 1. Información y navegación

| Comando | Descripción |
|---|---|
| `pwd` | Muestra la ruta del directorio actual |
| `ls` / `ls -l` / `ls -a` / `ls -la` | Lista: simple, detallada, con ocultos, ambas |
| `cd carpeta` | Cambia de directorio |
| `cd ..` / `cd ~` / `cd /` | Directorio padre, personal o raíz |
| `clear` | Limpia la terminal |
| `whoami` / `id` | Usuario actual / UID, GID y grupos |
| `hostname` | Nombre del equipo |
| `uname -a` / `uname -r` | Información del sistema / versión del kernel |
| `date` / `uptime` | Fecha y hora / tiempo encendido y carga |
| `history` | Historial de comandos |

## 2. Archivos y directorios

| Comando | Descripción |
|---|---|
| `mkdir carpeta` / `mkdir -p a/b/c` | Crea directorios |
| `touch archivo.txt` | Crea un archivo vacío o actualiza sus fechas |
| `cp archivo destino` / `cp -r carpeta destino` | Copia archivos o carpetas |
| `mv origen destino` | Mueve o renombra |
| `rm archivo` | ⚠️ Elimina un archivo |
| `rmdir carpeta` | Elimina un directorio vacío |
| `rm -r carpeta` | ⚠️ Elimina un directorio y su contenido |
| `file archivo` / `stat archivo` | Tipo de archivo / metadatos |
| `basename ruta` / `dirname ruta` | Nombre final / directorio de una ruta |
| `tree` | Estructura en forma de árbol |
| `ln archivo enlace` / `ln -s origen enlace` | Enlace físico / simbólico |

## 3. Lectura de archivos

| Comando | Descripción |
|---|---|
| `cat archivo` | Muestra todo el contenido |
| `less archivo` / `more archivo` | Lectura por páginas |
| `head -n 20 archivo` | Primeras 20 líneas (10 sin `-n`) |
| `tail -n 20 archivo` | Últimas 20 líneas (10 sin `-n`) |
| `tail -f archivo.log` | Sigue los cambios en tiempo real |
| `nl archivo` | Numera las líneas |
| `wc archivo` / `wc -l archivo` | Cuenta líneas, palabras y bytes / solo líneas |
| `cut -d: -f1 archivo` | Extrae campos por delimitador |
| `sort archivo` | Ordena líneas |
| `uniq archivo` | Quita duplicados consecutivos |
| `diff archivo1 archivo2` | Compara dos archivos |

## 4. Búsqueda

| Comando | Descripción |
|---|---|
| `find /ruta -name archivo` | Busca por nombre |
| `find . -type f` / `find . -type d` | Busca archivos / directorios |
| `find . -name "*.txt"` | Busca por extensión |
| `find . -type f -size +10M` | Archivos de más de 10 MB |
| `locate archivo` | Busca usando una base de datos |
| `which comando` / `whereis comando` | Ubica ejecutables y manuales |
| `grep "texto" archivo` | Busca texto |
| `grep -i` / `-r` / `-n` / `-v` | Ignora mayúsculas / recursivo / numera / invierte |
| `awk '{print $1}' archivo` | Extrae campos |
| `sed 's/viejo/nuevo/g' archivo` | Sustituye texto en la salida |

## 5. Permisos y propietarios

| Comando | Descripción |
|---|---|
| `chmod 755 archivo` | Propietario: todo; demás: leer y ejecutar |
| `chmod 644 archivo` | Todos leen; solo el propietario escribe |
| `chmod +x` / `chmod -x` / `chmod u+w` | Añade o quita permisos |
| `chown usuario:grupo archivo` | Cambia propietario y grupo |
| `chgrp grupo archivo` | Cambia el grupo |
| `umask` | Máscara de permisos predeterminada |
| `getfacl archivo` | Consulta las ACL |
| `setfacl -m u:usuario:r archivo` | Da lectura a un usuario por ACL |

`r` = lectura, `w` = escritura, `x` = ejecución, `u` = propietario, `g` = grupo, `o` = otros.

## 6. Usuarios y grupos

| Comando | Descripción |
|---|---|
| `who` / `w` / `users` | Usuarios conectados y su actividad |
| `id usuario` / `groups usuario` | Identificadores y grupos |
| `getent passwd` / `getent group` | Cuentas y grupos disponibles |
| `sudo comando` | Ejecuta como administrador |
| `su usuario` | Cambia de cuenta |
| `sudo adduser usuario` | Crea usuario (Debian y derivados) |
| `sudo useradd usuario` | Crea usuario (herramienta básica) |
| `sudo passwd usuario` | Cambia la contraseña |
| `sudo usermod -aG grupo usuario` | Añade a un grupo |
| `sudo deluser usuario` / `sudo userdel usuario` | ⚠️ Elimina una cuenta |
| `sudo groupadd grupo` / `sudo groupdel grupo` | Crea / elimina un grupo |

## 7. Procesos y recursos

| Comando | Descripción |
|---|---|
| `ps` / `ps aux` | Procesos de la sesión / de todo el sistema |
| `top` / `htop` | Monitor en tiempo real |
| `pgrep nombre` / `pidof programa` | Busca el PID |
| `kill PID` / `pkill nombre` | Envía una señal para terminar |
| `kill -9 PID` | ⚠️ Fuerza la terminación |
| `jobs` / `bg` / `fg` | Trabajos de la terminal |
| `free -h` | Memoria RAM y swap |
| `lscpu` / `lspci` / `lsusb` / `lsblk` | CPU, PCI, USB y discos |

## 8. Servicios

| Comando | Descripción |
|---|---|
| `systemctl status servicio` | Estado |
| `sudo systemctl start` / `stop` / `restart` / `reload servicio` | Controla el servicio |
| `sudo systemctl enable` / `disable servicio` | Activa o desactiva el inicio automático |
| `systemctl list-units --type=service` | Servicios cargados |
| `systemctl --failed` | Unidades con fallos |
| `service --status-all` | Lista servicios (sistemas compatibles) |

## 9. Redes

| Comando | Descripción |
|---|---|
| `ip addr` / `ip link` | Direcciones IP / interfaces |
| `ip route` / `ip route get IP` | Rutas / ruta hacia una IP |
| `ip neigh` | Tabla de vecinos |
| `ping destino` | Comprueba conectividad |
| `traceroute destino` / `tracepath destino` | Recorrido de los paquetes |
| `ss -tuln` / `ss -tunap` | Puertos en escucha / conexiones y procesos |
| `netstat -tuln` | Puertos (herramienta antigua) |
| `dig` / `nslookup` / `host dominio.com` | Consultas DNS |
| `curl URL` / `wget URL` | Solicitudes y descargas |
| `nmcli device status` | Estado de dispositivos de red |

## 10. Almacenamiento

| Comando | Descripción |
|---|---|
| `df -h` | Espacio disponible |
| `du -sh carpeta` / `du -h archivo` | Espacio utilizado |
| `lsblk` / `blkid` | Dispositivos y sistemas de archivos |
| `sudo fdisk -l` | Lista particiones |
| `mount` / `findmnt` | Sistemas montados |
| `sudo mount dispositivo /mnt` / `sudo umount /mnt` | Monta / desmonta |
| `sudo file -s dispositivo` | Examina un dispositivo |
| `fsck` | ⚠️ Repara sistemas de archivos; usar desmontados |

## 11. Logs

| Comando | Descripción |
|---|---|
| `journalctl` / `journalctl -xe` | Registros de systemd / errores recientes |
| `journalctl -b` / `-b -1` | Arranque actual / anterior |
| `journalctl -u servicio` / `-f` | De un servicio / en tiempo real |
| `dmesg` / `dmesg -T` | Mensajes del kernel |
| `last` / `lastb` / `lastlog` | Inicios de sesión, fallidos y último acceso |

Rutas importantes (según la configuración): `/var/log/`, `/var/log/auth.log`, `/var/log/syslog`, `/var/log/kern.log`, `/var/log/dpkg.log`, `/var/log/apt/`.

## 12. Paquetes

| Comando | Descripción |
|---|---|
| `sudo apt update` / `sudo apt upgrade` | Actualiza la lista / los paquetes |
| `sudo apt full-upgrade` | Actualiza pudiendo añadir o quitar dependencias |
| `sudo apt install paquete` | Instala |
| `sudo apt remove paquete` / `purge paquete` | Desinstala / desinstala con configuración |
| `sudo apt autoremove` | Quita dependencias sobrantes |
| `apt search paquete` / `apt show paquete` | Busca / muestra información |
| `dpkg -l` / `-L paquete` / `-S archivo` | Instalados / sus archivos / a qué paquete pertenece |

## 13. Compresión

| Comando | Descripción |
|---|---|
| `tar -cvf archivo.tar carpeta/` / `tar -xvf archivo.tar` | Crea / extrae TAR |
| `tar -czvf archivo.tar.gz carpeta/` / `tar -xzvf archivo.tar.gz` | Crea / extrae TAR.GZ |
| `gzip archivo` / `gunzip archivo.gz` | Comprime / descomprime |
| `zip -r archivo.zip carpeta/` / `unzip archivo.zip` | Crea / extrae ZIP |

## 14. Seguridad e integridad

| Comando | Descripción |
|---|---|
| `sha256sum archivo` | Hash SHA-256 |
| `md5sum` / `sha1sum archivo` | Hashes antiguos, débiles ante colisiones |
| `strings archivo` | Texto legible dentro de binarios |
| `xxd archivo` / `hexdump -C archivo` | Vista hexadecimal |
| `base64 archivo` / `base64 -d archivo` | Codifica / decodifica |
| `openssl version` / `openssl dgst -sha256 archivo` | Versión / hash |
| `getcap -r / 2>/dev/null` | Busca capacidades especiales |
| `sudo ufw status` | Estado del firewall |
| `sudo ufw enable` | ⚠️ Activa el firewall (por SSH, permite antes el puerto) |
| `sudo ufw disable` | ⚠️ Desactiva el firewall |

## 15. Variables y redirecciones

| Comando u operador | Descripción |
|---|---|
| `echo "texto"` | Imprime texto |
| `env` / `printenv` | Variables de entorno |
| `export VARIABLE=valor` / `unset VARIABLE` | Define / elimina una variable |
| `echo $HOME` / `echo $PATH` | Carpeta personal / rutas de ejecutables |
| `>` / `>>` | Sobrescribe / añade a un archivo |
| `2>` / `&>` | Redirige errores / todo |
| `\|` | Pasa la salida a otro comando |
| `&&` / `\|\|` | Ejecuta el siguiente si hubo éxito / si falló |

## 16. Ayuda

| Comando | Descripción |
|---|---|
| `man comando` / `comando --help` | Manual / ayuda |
| `apropos palabra` / `whatis comando` | Busca / describe comandos |
| `type comando` | Cómo interpreta Bash un nombre |
| `alias` / `alias nombre='comando'` | Muestra / crea alias |

## Buenas prácticas

1. Consulta `man` o `--help` antes de usar opciones desconocidas.
2. Usa `sudo` solo cuando sea necesario.
3. Verifica la ubicación antes de borrar.
4. Documenta los comandos de tus laboratorios.
5. En análisis forense, no modifiques el original: trabaja con copias verificadas y conserva los hashes.

## Ruta de aprendizaje

1. **Fundamentos:** `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cp`, `mv`, `rm`, `cat`, `less`, `find`, `grep`
2. **Administración:** `chmod`, `chown`, `id`, `groups`, `useradd`, `usermod`, `passwd`, `ps`, `top`, `systemctl`
3. **Sistemas y redes:** `ip`, `ss`, `ping`, `dig`, `df`, `du`, `lsblk`, `mount`, `journalctl`
4. **Seguridad:** `sha256sum`, `strings`, `xxd`, `hexdump`, `file`, `getfacl`, `getcap`

## Práctica 01

```bash
mkdir -p ~/Linux-Labs/Practica01/{documentos,evidencias}
cd ~/Linux-Labs/Practica01
echo "Mi primera practica de Linux" > documentos/notas.txt
cp documentos/notas.txt evidencias/
ls -la
tree
stat documentos/notas.txt
sha256sum documentos/notas.txt evidencias/notas.txt
find . -type f
```

Si `tree` no está instalado: `sudo apt install tree`.

## Recursos oficiales

- [Linux man-pages](https://man7.org/linux/man-pages/)
- [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/)
- [Debian](https://www.debian.org/doc/)
- [Ubuntu](https://help.ubuntu.com/)
- [Kali Linux](https://www.kali.org/docs/)
