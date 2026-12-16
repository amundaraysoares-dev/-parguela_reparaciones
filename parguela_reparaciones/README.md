# 🛠️ Documentación del Proyecto — Módulo de Reparaciones en Odoo

---

## 🎯 Hito 1

### 📁 Bind mount

En las siguientes capturas podemos ver la configuración del `.yml` y del `odoo.conf` agregándole el `extra-addons`.

#### `odoo.conf`

![fichero configurado de odoo.confg](fotos/Captura%20de%20pantalla%202026-12-16%20191131.png)

#### `.yml`

![.yml configurado con extra addons](fotos/Captura%20de%20pantalla%202026-12-16%20191143.png)

### 💻 Salida de `cat /etc/odoo/odoo.conf`

Salida por terminal para la comprobación de que Odoo lee mi fichero.

![terminal con la salida del comando de comprobacion](fotos/Captura%20de%20pantalla%202026-12-16%20191152.png)

### 🔐 Salida de `ls -l`

Revisión de los permisos de los ficheros a nombre de mi usuario (al hacer esto en casa uso la máquina virtual de AD; por esa razón es que se ve que el usuario se llama `accesodatos`).

![terminal con la comprobacion de permisos](fotos/Captura%20de%20pantalla%202026-12-16%20192600.png)

### 📦 Módulo instalado

Comprobación de la instalación del nuevo módulo con los datos de descripción y de nombre pedidos.

![informacion del modulo de repaciones](fotos/Captura%20de%20pantalla%202026-12-16%20192346.png)

---

## 🗄️ Hito 2

### 📊 Tabla con sus columnas en pgAdmin

Aquí podemos ver las columnas que contiene la tabla de `parguela_reparaciones`.

![pgadmin con la tabla de reparaciones](fotos/Captura%20de%20pantalla%202026-12-16%20194730.png)

### 🧩 Estructura de la base de datos

Captura de comprobación del modelo de `parguela_reparaciones` con todos sus campos.

![campos del modelo de reparaciones](fotos/Captura%20de%20pantalla%202026-12-16%20194912.png)
![campos del modelo de reparaciones](fotos/Captura%20de%20pantalla%202026-12-16%20195620.png)

---

## 🖥️ Hito 3

### 📌 Captura del menú Taller en el menú

![desplegable de las aplicaiones instaladas](fotos/Captura%20de%20pantalla%202026-12-16%20201310.png)

### 📋 Lista con las tres reparaciones

Reparaciones:

![lista de reparaciones](fotos/Captura%20de%20pantalla%202026-12-16%20201330.png)

### 📝 formulario de REP-001

![primera reparacion del modulo](fotos/Captura%20de%20pantalla%202026-12-16%20201322.png)

### ⚠️ Guardar sin cliente

Captura de comprobación de error por creación de reparación sin cliente.

![Error por falta de cliente](fotos/Captura%20de%20pantalla%202026-12-16%20200718.png)

---

## 🔄 Hito 4

### 🔍 Captura de la lista filtrada por Pendientes, de la lista agrupada por Estado

![filtrado de reparaciones](fotos/Captura%20de%20pantalla%202026-12-16%20202350.png)

### 🗑️ pgAdmin sin la tabla después de desinstalar

Antes de la desinstalación del módulo:

![pgadmns antes de desinstalar](fotos/Captura%20de%20pantalla%202026-12-16%20202551.png)

Después de desinstalarlo:

![pgadmns despues de desinstalar](fotos/Captura%20de%20pantalla%202026-12-16%20202621.png)
![modulo disponible para reinstalar](fotos/Captura%20de%20pantalla%202026-12-16%20202646.png)

### 🔁 Módulo instalado otra vez

Módulo nuevamente instalado.

![modulo de reparaciones nuevo](fotos/Captura%20de%20pantalla%202026-12-16%20202655.png)

### ➕ Creación de una nueva reparación

![nueva reparacion](fotos/Captura%20de%20pantalla%202026-12-16%20204106.png)

![lista de reparaciones](fotos/Captura%20de%20pantalla%202026-12-16%20202754.png)

### ✅ Comprobación de pgAdmin de la nueva reparación

![pgadmin con modulo reinstalado y tablas](fotos/Captura%20de%20pantalla%202026-12-16%20202907.png)

## ⚠️ Errores

No he tenido ningún error y, siguiendo la práctica, fue bastante fácil de completar.

---

## 🤖 Declaración de IA

No se ha usado IA.

