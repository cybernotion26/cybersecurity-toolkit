# Subdomain Enumeration

**Objetivo:** identificar subdominios asociados a un dominio principal.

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

## 2. Knockpy

- **Categoría:** Reconocimiento
- **Función:** Descubrimiento de subdominios mediante diferentes técnicas
- **Repositorio:** https://github.com/guelfoweb/knockpy

**Instalación:**

```bash
git clone https://github.com/guelfoweb/knockpy.git
cd knockpy
python3 -m venv .venv
. .venv/bin/activate
pip install .
```

**Comando básico (búsqueda pasiva):**

```bash
knockpy -d example.com --recon
```

## Uso responsable

Usa estas herramientas solo en dominios propios o con autorización.
