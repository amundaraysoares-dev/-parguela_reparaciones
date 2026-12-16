# 🛠️ Documentación del Proyecto — Módulo de Reparaciones en Odoo

---

## 🎯 Hito 1

### 📁 Bind mount

En las siguientes capturas podemos ver la configuración del `.yml` y del `odoo.conf` agregándole el `extra-addons`.

#### `odoo.conf`

![Captura de pantalla 2026-12-16 191131.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20191131.png)

#### `.yml`

![Captura de pantalla 2026-12-16 191143.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20191143.png)

### 💻 Salida de `cat /etc/odoo/odoo.conf`

Salida por terminal para la comprobación de que Odoo lee mi fichero.

![Captura de pantalla 2026-12-16 191152.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20191152.png)

### 🔐 Salida de `ls -l`

Revisión de los permisos de los ficheros a nombre de mi usuario (al hacer esto en casa uso la máquina virtual de AD; por esa razón es que se ve que el usuario se llama `accesodatos`).

![Captura de pantalla 2026-12-16 192600.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20192600.png)

### 📦 Módulo instalado

Comprobación de la instalación del nuevo módulo con los datos de descripción y de nombre pedidos.

![Captura de pantalla 2026-12-16 192346.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20192346.png)

---

## 🗄️ Hito 2

### 📊 Tabla con sus columnas en pgAdmin

Aquí podemos ver las columnas que contiene la tabla de `parguela_reparaciones`.

![Captura de pantalla 2026-12-16 194730.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20194730.png)

### 🧩 Estructura de la base de datos

Captura de comprobación del modelo de `parguela_reparaciones` con todos sus campos.

![Captura de pantalla 2026-12-16 194912.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20194912.png)
![Captura de pantalla 2026-12-16 195620.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20195620.png)

---

## 🖥️ Hito 3

### 📌 Captura del menú Taller en el menú

![Captura de pantalla 2026-12-16 201310.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20201310.png)

### 📋 Lista con las tres reparaciones

Reparaciones:

![Captura de pantalla 2026-12-16 201330.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20201330.png)

### 📝 formulario de REP-001

![Captura de pantalla 2026-12-16 201322.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20201322.png)

### ⚠️ Guardar sin cliente

Captura de comprobación de error por creación de reparación sin cliente.

![Captura de pantalla 2026-12-16 200718.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20200718.png)

---

## 🔄 Hito 4

### 🔍 Captura de la lista filtrada por Pendientes, de la lista agrupada por Estado

![Captura de pantalla 2026-12-16 202350.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20202350.png)

### 🗑️ pgAdmin sin la tabla después de desinstalar

Antes de la desinstalación del módulo:

![Captura de pantalla 2026-12-16 202551.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20202551.png)

Después de desinstalarlo:
![Captura de pantalla 2026-12-16 202621.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20202621.png)
![Captura de pantalla 2026-12-16 202646.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20202646.png)

### 🔁 Módulo instalado otra vez

Módulo nuevamente instalado.

![Captura de pantalla 2026-12-16 202655.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20202655.png)
### ➕ Creación de una nueva reparación
![Captura de pantalla 2026-12-16 204106.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20204106.png)

![Captura de pantalla 2026-12-16 202754.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20202754.png)

### ✅ Comprobación de pgAdmin de la nueva reparación

![Captura de pantalla 2026-12-16 202907.png](parguela_reparaciones/fotos/Captura%20de%20pantalla%202026-12-16%20202907.png)

## ⚠️ Errores

No he tenido ningún error y, siguiendo la práctica, fue bastante fácil de completar.

---

## 🤖 Declaración de IA

No se ha usado IA.

