# ESTADOS

# 🔄 Flujos de Estados

## Índice
- [Estados de Paquetes Publicados](#-estados-de-paquetes-publicados)
- [Estados de Pedidos](#-estados-de-pedidos)
- [Flujo de Pago](#-flujo-de-pago)
- [Flujo de Reembolso](#-flujo-de-reembolso)
- [Tareas Programadas](#-tareas-programadas)

---

## 📦 Estados de Paquetes Publicados

### Diagrama de transiciones

```
                    ┌─────────────────────────────────────────────┐
                    │  Cupo lleno (automático) o admin lo cierra   │
          ┌─────────▼─────────┐                                    │
          │      ACTIVO       │ ──────────────────────────────────►│
          └─────────┬─────────┘                          ┌─────────▼─────────┐
                    │ Cupo lleno (auto)                  │     CANCELADO     │
                    │ o admin (manual)                   └───────────────────┘
          ┌─────────▼─────────┐                                    ▲
          │      COMPLETO     │ ───────────────────────────────────┘
          └─────────┬─────────┘  Admin cancela
                    │ Admin confirma con fabricante
          ┌─────────▼─────────┐
          │     CONFIRMADO    │ ───────────────────────────────────┐
          └─────────┬─────────┘  Admin cancela                    │
                    │ Admin marca entregado                        ▼
          ┌─────────▼─────────┐                          ┌─────────────────┐
          │     ENTREGADO     │                          │    CANCELADO    │
          └───────────────────┘                          └─────────────────┘
```

---

### Descripción de cada estado

#### 🟢 Activo
El paquete está abierto y aceptando participantes. Los usuarios pueden sumarse, pagar y también solicitar reembolso mientras el paquete permanezca en este estado.

- **¿Quién lo establece?** Se crea directamente en este estado.
- **¿Cuándo termina?** Cuando se alcanza el cupo máximo (transición automática) o cuando el administrador lo cierra manualmente.
- **Acciones del usuario:** Puede sumarse, pagar y solicitar reembolso.

---

#### 🔵 Completo
El cupo de participantes se alcanzó y el paquete se cerró. El administrador gestiona la compra con el fabricante. Los usuarios ya **no pueden cancelar** su pedido desde este estado.

- **¿Quién lo establece?**
  - **Automáticamente:** cuando el pago de un participante completa el cupo (`cant_productos_reservados >= cant_productos`).
  - **Manualmente:** el administrador desde el dashboard (`POST /api/paquetes-publicados/:id/completar`).
- **¿Cuándo termina?** Cuando el administrador confirma la compra con el fabricante.
- **Notificaciones:** Se envía un email a todos los compradores y al administrador.

---

#### 🟡 Confirmado
El administrador confirmó la compra con el fabricante. El dinero se acredita en la cuenta del vendedor. Los usuarios reciben una notificación de que su pedido está en preparación. En esta etapa el administrador puede marcar pedidos individuales como "En camino" enviando un mail manual a esos compradores.

- **¿Quién lo establece?** El administrador (`POST /api/paquetes-publicados/:id/confirmar`).
- **Condición:** El paquete debe estar en estado **Completo** o **Activo**.
- **¿Cuándo termina?** Cuando el administrador confirma la entrega.
- **Efecto en pedidos:** Todos los pedidos en estado **Pagado** pasan a **En preparación**.
- **Notificaciones:** Email a compradores informando que el pedido está en preparación.

---

#### ✅ Entregado
Los productos fueron entregados. Estado final exitoso.

- **¿Quién lo establece?** El administrador (`POST /api/paquetes-publicados/:id/entregar`).
- **Efecto en pedidos:** Todos los pedidos en **En preparación** o **En camino** pasan a **Recibido**.

---

#### ❌ Cancelado
El paquete fue cancelado. Se emiten reembolsos automáticos para todos los pedidos pagados.

- **¿Quién lo establece?**
  - **Automáticamente:** el cron diario detecta que la `fecha_fin` venció y no se alcanzó el cupo mínimo.
  - **Manualmente:** el administrador desde el dashboard (`POST /api/paquetes-publicados/:id/cancelar`).
- **Efecto en pedidos:** Todos los pedidos en estado **Pagado** o **Pendiente** pasan a **Reembolsado** y se inician los reembolsos vía MercadoPago.
- **Notificaciones:** Email a compradores informando la cancelación y el reembolso.

---

## 🛒 Estados de Pedidos

### Diagrama de transiciones

```
  Usuario se suma al paquete
             │
  ┌──────────▼──────────┐
  │       PENDIENTE     │◄─────────────── Pago rechazado (MercadoPago)
  │   (Pendiente pago)  │
  └──────────┬──────────┘
             │ Pago aprobado (MercadoPago webhook)
  ┌──────────▼──────────┐
  │        PAGADO       │──────────────── Usuario solicita reembolso (solo si paquete ACTIVO)
  └──────────┬──────────┘      │
             │                 ▼
             │         ┌───────────────┐
             │         │  REEMBOLSADO  │◄─── Paquete CANCELADO (automático)
             │         └───────────────┘
             │ Paquete pasa a CONFIRMADO (automático)
  ┌──────────▼──────────┐
  │    EN PREPARACIÓN   │
  └──────────┬──────────┘
             │ Admin marca en camino (manual, por lote)
  ┌──────────▼──────────┐
  │      EN CAMINO      │
  └──────────┬──────────┘
             │ Paquete pasa a ENTREGADO (automático)
  ┌──────────▼──────────┐
  │       RECIBIDO      │
  └─────────────────────┘
```

---

### Descripción de cada estado

#### ⏳ Pendiente *(UI: "Pendiente de pago")*
El usuario se sumó al paquete pero **aún no realizó el pago**. No se lo contabiliza como participante activo del paquete.

- **¿Cuándo ocurre?**
  - Al crear el pedido (`POST /api/pedidos/:paqueteId`).
  - Si MercadoPago devuelve el pago como rechazado o pendiente (permite reintentarlo).
- **¿Cuándo termina?** Cuando el usuario completa el pago correctamente.

---

#### 💰 Pagado
El pago fue aprobado por MercadoPago. El usuario es un participante activo del paquete. Puede solicitar reembolso **solo mientras el paquete esté en estado Activo**.

- **¿Cuándo ocurre?** Automáticamente cuando MercadoPago confirma el pago vía webhook.
- **¿Cuándo termina?**
  - Paquete pasa a **Confirmado** → pedido pasa a **En preparación**.
  - Usuario solicita reembolso → pedido pasa a **Reembolsado**.
  - Paquete es **Cancelado** → pedido pasa a **Reembolsado**.

---

#### 💸 Reembolsado
El dinero fue devuelto al usuario. El usuario deja de ser participante del paquete.

- **¿Cuándo ocurre?**
  - El usuario solicitó el reembolso manualmente (requiere que el paquete esté **Activo**).
  - El paquete fue cancelado (automático o por el administrador).
- **Estado final:** No hay transición desde este estado.

---

#### 🔧 En preparación
El paquete fue confirmado con el fabricante y el pedido está siendo preparado para el envío. Ya **no es posible reembolso**.

- **¿Cuándo ocurre?** Automáticamente cuando el administrador confirma el paquete (pasa a **Confirmado**). Todos los pedidos **Pagados** del paquete transicionan a este estado.
- **¿Cuándo termina?** Cuando el administrador marca el pedido como en camino.

---

#### 🚚 En camino
El pedido fue despachado. El usuario recibe una notificación por email ese mismo día.

- **¿Cuándo ocurre?** El administrador marca uno o varios pedidos de un paquete **Confirmado** como en camino (`POST /api/paquetes-publicados/:id/marcar-en-camino`), enviando un lote con los IDs de pedidos a notificar.
- **¿Cuándo termina?** Cuando el paquete pasa a **Entregado**.
- **Notificaciones:** Email al comprador informando que recibirá el pedido ese día.

---

#### ✅ Recibido
El pedido fue entregado. Estado final exitoso.

- **¿Cuándo ocurre?** Automáticamente cuando el administrador marca el paquete como **Entregado**. Todos los pedidos en **En preparación** o **En camino** transicionan a este estado.
- **Estado final:** No hay transición desde este estado.

---

## 💳 Flujo de Pago

```
Usuario              Frontend             MercadoPago           API (Webhook)
   │                    │                     │                      │
   │ POST /checkout      │                     │                      │
   │────────────────────►│                     │                      │
   │                    │ checkoutUrl          │                      │                    
   │◄────────────────────│                     │                      │
   │                    │                     │                      │
   │ Redirige a MP      │                     │                      │
   │────────────────────────────────────────► │                      │
   │                    │                     │                      │
   │ Pago aprobado      │                     │                      │
   │                    │                     │ POST /pagos/webhook  │
   │                    │                     │─────────────────────►│
   │                    │                     │                      │ Pedido: PENDIENTE → PAGADO
   │                    │                     │                      │ Si cupo completo → PAQUETE_COMPLETO
   │                    │                     │                      │
   │◄─────────────────── Redirige a /mis-pedidos ──────────────────── │
```

**Notas importantes:**
- El pago queda retenido en MercadoPago hasta que el paquete pasa a **Confirmado**.
- El dinero se acredita en la cuenta del vendedor **al confirmar con el fabricante**, no al momento del pago.
- Si el pago es rechazado, el pedido vuelve a **Pendiente** para permitir un reintento.

---

## 💸 Flujo de Reembolso

### Reembolso individual (usuario)

**Condiciones para poder solicitar reembolso:**
- El pedido debe estar en estado **Pagado**.
- El paquete debe estar en estado **Activo**.

```
Usuario solicita reembolso
         │
         ▼
API valida condiciones
         │
    ┌────▼─────────────────────────────────┐
    │  ¿Pedido PAGADO y Paquete ACTIVO?    │
    └────┬────────────────────────────────┘
         │ Sí
         ▼
MercadoPago procesa reembolso
         │
         ▼
Pedido → REEMBOLSADO
Stock restaurado (si aplica)
Cupo del paquete decrementado
```

### Reembolso masivo (cancelación de paquete)

Cuando un paquete es cancelado (manual o automáticamente), se reembolsan **todos** los pedidos en estado **Pagado** o **Pendiente**.

---

## ⏰ Tareas Programadas

El sistema ejecuta un proceso automático **todos los días a las 00:05 UTC** que revisa los paquetes con `fecha_fin` vencida en estado **Activo** y toma una de estas acciones:

| Condición | Acción |
|-----------|--------|
| `cant_productos_reservados >= cant_productos` | Paquete → **Completo** + notificación a compradores |
| `cant_productos_reservados < cant_productos` | Paquete → **Cancelado** + reembolsos automáticos |

---

## 📊 Resumen de transiciones

### Paquetes Publicados

| Desde | Hacia | Disparador |
|-------|-------|------------|
| *(nuevo)* | **Activo** | Creación del paquete |
| Activo | **Completo** | Cupo lleno (automático al pagar) o admin (manual) |
| Activo | **Cancelado** | Admin (manual) o cron (fecha vencida sin cupo) |
| Completo | **Confirmado** | Admin confirma con fabricante |
| Completo | **Cancelado** | Admin (manual) |
| Confirmado | **Entregado** | Admin marca entregado |
| Confirmado | **Cancelado** | Admin (manual) |

### Pedidos

| Desde | Hacia | Disparador |
|-------|-------|------------|
| *(nuevo)* | **Pendiente** | Usuario se suma al paquete |
| Pendiente | **Pagado** | Pago aprobado por MercadoPago (webhook) |
| Pagado | **Pendiente** | Pago rechazado por MercadoPago (permite reintentar) |
| Pagado | **Reembolsado** | Usuario solicita reembolso (paquete ACTIVO) |
| Pagado | **En preparación** | Paquete pasa a CONFIRMADO (automático) |
| Pendiente / Pagado | **Reembolsado** | Paquete CANCELADO (automático) |
| En preparación | **En camino** | Admin marca en camino (por lote) |
| En preparación / En camino | **Recibido** | Paquete pasa a ENTREGADO (automático) |
