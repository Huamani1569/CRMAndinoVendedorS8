# CRM Andino Perú · App Vendedor 💼

App Android para los **vendedores (empleados)**: cartera de leads, visitas con GPS, cotizaciones y **trabajo sin señal**.

**Proyecto Final · Caso 07 "CRM Andino Perú"** — Desarrollo de Aplicaciones Móviles · Universidad Continental · 2026-II
**Integrantes:** Jean Piero Huamani Rodriguez · Anghelina Porras Torres  ·  **Docente:** Ing. Guillermo Eduardo Peña García

> CRM Andino Perú es una empresa de software que vende su CRM y módulos (facturación, inventario, planillas, chatbot, página web…) a bodegas, ferreterías y restaurantes, y les da soporte.

## Qué hace (rúbrica · App Empleado)
| Requisito | Dónde en la app | Código |
|---|---|---|
| **Ingreso por rol** (solo vendedores; JWT) | Login | `ui/screens/LoginScreen.kt`, `data/repository/AuthRepository.kt` |
| **Bandeja**: cartera de leads con puntaje de ML y nuevos pedidos del Portal | Cartera · Inicio | `ui/screens/HomeScreen.kt`, `viewmodel/LeadViewModel.kt` |
| Registrar interacciones y avanzar el embudo | Detalle del lead | `data/repository/LeadRepository.kt` |
| Cotizar con el catálogo (descuento > 10 % pide aprobación) | Cotizar | `VentasRepository.kt` |
| **Modo offline**: todo se guarda en Room y una cola con UUID; se envía al volver la señal | Sincronización | `ColaOperaciones.kt`, `worker/SyncWorker.kt`, `SyncRepository.kt` |
| **GPS**: check-in de visita a ≤ 300 m del cliente (Haversine) y mapa de ruta | Ruta | `util/Ubicacion.kt`, `ui/screens/CheckinFlujo.kt`, `RutaScreen.kt` |
| Notificaciones del sistema (pago recibido, lead asignado) | 🔔 | `util/Notificador.kt` |
| Tema claro / oscuro | ☀/🌙 | `ui/theme/` |

## Arquitectura de la app (MVVM + offline first)
```
ui/screens → viewmodel → data/repository → Room (leads, tareas, operaciones_pendientes)
                                         → Retrofit + OkHttp (JWT) → API REST en Render
WorkManager (SyncWorker, cada 15 min y al volver la red) envía la cola con X-Operacion-UUID → el servidor no duplica.
```

## Arquitectura del sistema
```mermaid
flowchart LR
    subgraph Celular["📱 Apps Android (Kotlin · Compose · Material 3 · MVVM)"]
        P["Portal del Cliente"]
        V["App Vendedor<br/>(empleado)"]
        S["App Supervisor<br/>(administrador / agente)"]
    end
    subgraph Local["En cada app"]
        R[("Room / SQLite<br/>caché + cola offline")]
        W["WorkManager<br/>SyncWorker"]
    end
    API["🌐 API REST Node + Express<br/>JWT · roles · reglas de estado<br/>Render: crm-andino-api.onrender.com"]
    DB[("🐘 PostgreSQL en Neon")]
    ML["🤖 ML (JS): lead scoring, churn,<br/>valor RFM, Apriori · reentrena 1 vez al día"]
    G["Google Identity<br/>(login externo)"]
    P & V & S <--> R
    R <--> W
    W -- "HTTPS + JWT + X-Operacion-UUID" --> API
    P & V & S -- "HTTPS + JWT" --> API
    API <--> DB
    API --> ML --> DB
    P -. "ID token" .-> G -. "verificación" .-> API
```

**Flujo de un pedido (el que se muestra en la demo):**
1. **Portal (cliente)** → pide una cotización eligiendo módulos del catálogo (lead canal PORTAL).
2. **API** → crea el lead y lo asigna al vendedor de la cuenta o del territorio con menos carga.
3. **Vendedor** → sincroniza, contacta, registra la visita con GPS y envía la cotización (si el descuento > 10 % pasa por el supervisor).
4. **Supervisor** → aprueba el descuento; ve el embudo, los clientes en riesgo y el catálogo (CRUD de productos con foto).
5. **Portal** → el cliente acepta la cotización y **paga con QR** (Yape / Plin, simulado) → el lead queda **GANADO** y el pedido **listo**.
6. **Vendedor y supervisor** reciben la notificación "Pago recibido".

## Los 4 repositorios
| Repositorio | Contenido |
|---|---|
| [CRMAndinoPortal](https://github.com/Huamani1569/CRMAndinoPortal) | App del cliente |
| [crmandinovendedors8](https://github.com/Huamani1569/crmandinovendedors8) | App del vendedor (empleado) |
| [crmandinosupervisors8](https://github.com/Huamani1569/crmandinosupervisors8) | App del supervisor (administrador) y agente |
| [CRMAndinoAPI](https://github.com/Huamani1569/CRMAndinoAPI) | API REST Node + Neon, publicada en Render |

## Cuentas de prueba
| Rol | Correo | Clave | App |
|---|---|---|---|
| Cliente | rosa@ferreteriaeltambo.pe | cliente123 | Portal |
| Vendedor | carlos@crmandino.pe | vendedor123 | Vendedor |
| Supervisor (administrador) | supervisor@crmandino.pe | super123 | Supervisor |
| Agente de servicio | sofia@crmandino.pe | agente123 | Supervisor |

*Son cuentas de prueba de la base de demostración, no claves reales.*

## Seguridad
- Sin `.env` ni claves en el repositorio (`.gitignore`). La API lee `DATABASE_URL`, `JWT_SECRET` y `GOOGLE_CLIENT_IDS` de las variables de entorno de Render.
- La firma del APK (`keystore`) se guarda fuera del repositorio (`../_firma/keystore.properties`).
- Token JWT en `EncryptedSharedPreferences`; nunca se guarda la contraseña.

## Cómo ejecutarlo
1. Abrir en **Android Studio** (JDK 17) → *Gradle Sync* → ejecutar en celular o emulador.
2. La app usa `https://crm-andino-api.onrender.com/` (se puede cambiar en el login).
3. Ingresar con `carlos@crmandino.pe` / `vendedor123`.
4. Probar el modo offline: activar **modo avión**, registrar una interacción (queda *pendiente*), quitar el modo avión → se sincroniza sola.

## Capturas
<p>
<img src="docs/capturas/v01_login.jpg" width="200" alt="Login" title="Login">
<img src="docs/capturas/v02_inicio.jpg" width="200" alt="Inicio" title="Inicio">
<img src="docs/capturas/v04_cartera.jpg" width="200" alt="Bandeja / cartera" title="Bandeja / cartera">
<img src="docs/capturas/v09_cotizar_catalogo.jpg" width="200" alt="Cotizar" title="Cotizar">
<img src="docs/capturas/v12_checkin_gps.jpg" width="200" alt="Check-in GPS" title="Check-in GPS">
<img src="docs/capturas/v14_ruta_mapa.jpg" width="200" alt="Ruta" title="Ruta">
<img src="docs/capturas/v19_sin_conexion_pendiente.jpg" width="200" alt="Sin señal: pendiente" title="Sin señal: pendiente">
<img src="docs/capturas/v21_sincronizado.jpg" width="200" alt="Sincronizado" title="Sincronizado">
<img src="docs/capturas/v22_inicio_oscuro.jpg" width="200" alt="Modo oscuro" title="Modo oscuro">
</p>

**1.** Login · **2.** Inicio · **3.** Bandeja / cartera · **4.** Cotizar · **5.** Check-in GPS · **6.** Ruta · **7.** Sin señal: pendiente · **8.** Sincronizado · **9.** Modo oscuro
