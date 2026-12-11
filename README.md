# ⚡ Turbo Tablet

Aplicación Android desarrollada en **Android Studio** para optimizar el rendimiento de una tablet con un solo botón (**OPTIMIZAR TODO**). Usa [Shizuku](https://shizuku.rikka.app/) para obtener los permisos necesarios sin necesidad de root.

> ✏️ **Nota:** ajusta las secciones marcadas con `TODO` según las funciones reales de tu app.

---

## 📱 Captura de pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/3b31e24b-5ffa-4471-8731-549dd6be0e1e" width="320" alt="Turbo Tablet">
</p>

---

## ✨ Características

- 🚀 Botón **OPTIMIZAR TODO** para aplicar la optimización en un paso
- 🔐 Funciona con **Shizuku**, sin root
- ✅ Confirmación antes de aplicar los cambios
- 🧹 Qué optimiza exactamente: (TODO: describir, por ejemplo procesos en segundo plano, animaciones, caché)

---

## 📦 Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `TurboTablet_corregido_v3.zip` | Proyecto de Android Studio (versión corregida v3) |
| `app-debug.apk` | Instalador de la app (versión debug) listo para probar |
| `README.md` | Este documento |

---

## 📋 Requisitos

- Tablet o dispositivo Android (TODO: versión mínima de Android)
- App [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api) instalada desde Play Store
- Conexión Wi‑Fi (para la depuración inalámbrica de Shizuku)

---

## 🚀 Guía de uso paso a paso

### 1. Activar las opciones de desarrollador

Ve a **Ajustes → Acerca de la tablet** y toca **7 veces** sobre **"Número de compilación"**.

### 2. Instalar la app

**Opción A: con el APK**
1. Descarga [`app-debug.apk`](./app-debug.apk) en la tablet.
2. Ábrelo y, si Android lo pide, permite instalar desde orígenes desconocidos.

**Opción B: desde Android Studio**
1. Activa la **Depuración USB** en las opciones de desarrollador.
2. Conecta la tablet al computador y acepta el aviso en la pantalla.
3. Elige tu tablet en la lista de dispositivos de Android Studio.
4. Pulsa **Run ▶**.

### 3. Instalar e iniciar Shizuku

1. Instala **Shizuku** desde Play Store.
2. Conéctate a una red **Wi‑Fi**.
3. Activa la **Depuración inalámbrica** en las opciones de desarrollador.
4. En Shizuku, usa la opción de depuración inalámbrica:
   - Primero toca **Emparejar**.
   - Luego toca **Iniciar**.

### 4. Optimizar

1. Abre **Turbo Tablet**.
2. Toca **OPTIMIZAR TODO** y acepta el permiso de Shizuku.
3. Toca el botón otra vez y **confirma**.

> ⚠️ Shizuku debe estar iniciado cada vez que quieras optimizar. Si reinicias la tablet, vuelve a iniciarlo.

---

## 🛠️ Ejecutar el proyecto desde el código fuente

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Aldair-Desarrollador-de-Software/Turbo-Tablet.git
   ```
2. Descomprime `TurboTablet_corregido_v3.zip`.
3. En Android Studio ve a **File → Open** y elige la carpeta descomprimida.
4. Espera a que termine la **sincronización de Gradle**.
5. Pulsa **Run ▶**.

---

## 🧰 Tecnologías

- Android Studio
- Lenguaje: Java / Kotlin (TODO: indicar cuál)
- Gradle
- Shizuku API

---

## 🧩 Solución de problemas

| Problema | Posible solución |
|---|---|
| No aparece la tablet en Android Studio | Revisa el cable, activa la Depuración USB y acepta el aviso en la tablet |
| Shizuku no inicia | Verifica que estés en Wi‑Fi y que la Depuración inalámbrica esté activa; vuelve a **Emparejar** y luego **Iniciar** |
| La app no pide el permiso de Shizuku | Confirma que Shizuku esté en ejecución y vuelve a tocar **OPTIMIZAR TODO** |
| Error de sincronización de Gradle | Usa **File → Invalidate Caches / Restart** y revisa la versión de Gradle |

---

## 🤝 Contribuciones

Haz un *fork*, crea una rama con tu mejora y abre un *Pull Request*.

---

## 👤 Autor

**Aldair** – Desarrollador de Software
GitHub: [@Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software)

---

## 📄 Licencia

Este proyecto aún no tiene licencia definida. (TODO: agregar, por ejemplo MIT)
