# 🛒 Food Store Front Admin — Guía de Defensa

> Aplicación **React + TypeScript** para administrar un e-commerce de comida.
> Panel de gestión con autenticación, CRUD de entidades y Kanban de pedidos.

---

## 📌 Stack Tecnológico

| Tecnología | Propósito |
|-----------|-----------|
| **React 19** | UI |
| **TypeScript** | Tipado estático |
| **Vite** | Build tool / dev server |
| **Tailwind CSS v4** | Estilos (utility-first) |
| **React Router v7** | Ruteo |
| **TanStack React Query** | Data fetching / caché |
| **TanStack React Table** | Tablas headless |
| **TanStack React Form** | Formularios headless |
| **Zustand** | Estado global |
| **Axios** | HTTP client |
| **JWT** | Autenticación |

---

## 🏗️ Estructura General del Proyecto

```
front-parcial-admin/
├── src/
│   ├── api/                        ← Capa HTTP
│   ├── router/                     ← Rutas
│   ├── shared/                     ← Componentes compartidos
│   ├── features/                   ← Módulos del dominio
│   │   ├── categorias/
│   │   ├── productos/
│   │   ├── ingredientes/
│   │   ├── ordenes/
│   │   └── users/
│   ├── App.tsx                     ← Punto de entrada
│   └── main.tsx                    ← Mount
```

> **Patrón Feature-First**: cada feature vive en su propia carpeta con `types/`, `services/`, `components/`, `pages/` y opcionalmente `store/`. Esto permite escalar sin pisar lógica.

---

## 🧩 Módulo por Módulo

### 1. `src/api/` — Capa HTTP

Archivos: `config.ts`, `axiosInstance.ts`, `authApi.ts`

| Archivo | Qué hace |
|---------|----------|
| `config.ts` | Exporta `API_BASE_URL` desde variable de entorno `VITE_API_BASE_URL` |
| `axiosInstance.ts` | Crea `apiClient` con Axios, con **interceptor de request** que inyecta `Bearer token` automáticamente desde Zustand, y **interceptor de response** que captura 401 y refresca el token automáticamente (o cierra sesión si falla) |
| `authApi.ts` | Funciones de autenticación: login, register, refresh, logout, y decode de JWT |

**💡 Para defender**: El interceptor de Axios es clave — **ningún componente necesita saber del token**. El interceptor lo inyecta y maneja el refresh automáticamente. El patrón de `axiosInstance` como singleton es una buena práctica de separación de concerns.

---

### 2. `src/router/` — Navegación

Archivos: `AppRouter.tsx`, `ProtectedRoutes.tsx`, `HomePage.tsx`

| Ruta | Página | Protegida |
|------|--------|-----------|
| `/` | HomePage (cards de acceso) | ❌ |
| `/login` | LoginPage | ❌ |
| `/productos` | ProductosPage | ✅ |
| `/categorias` | CategoriasPage | ✅ |
| `/ingredientes` | IngredientesPage | ✅ |
| `/pedidos` | PedidosKanbanPage | ✅ |
| `/usuarios` | UsersPage | ✅ |

**`ProtectedRoutes.tsx`**: Layout route que verifica `isAuthenticated` del store. Si no está autenticado, redirige a `/login`. Mientras verifica, muestra "Verificando sesión...".

**💡 Para defender**: Usamos **React Router v7 con layout routes** (`<Route element={<ProtectedRoute />}>`). El `ProtectedRoute` renderiza un `<Outlet />` si está autenticado, o redirige a `/login`. Esto evita repetir la lógica de protección en cada página.

---

### 3. `src/shared/` — Componentes Compartidos

Archivos: `AdminLayout.tsx`, `SideBar.tsx`, `Modal.tsx`

| Componente | Función |
|------------|---------|
| `AdminLayout` | Layout con **Sidebar fijo + contenido dinámico** |
| `SideBar` | Menú lateral con links, nombre de usuario, y botón de cerrar sesión |
| `Modal` | Modal genérico usando la etiqueta nativa `<dialog>` de HTML |

**💡 Para defender**: El Modal usa `<dialog>` nativo y `showModal()`/`close()` — **no depende de ninguna librería de terceros** para modales. Es accesible por defecto y manejable con CSS (`::backdrop`).

---

### 4. `src/features/` — Features del Dominio

Cada feature sigue la misma arquitectura interna:

```
types/    → Interfaces TypeScript
services/ → Llamadas HTTP (get, create, update, delete)
store/    → Estado global (Zustand) — opcional
components/ → Componentes visuales (Tabla + Form + Modales)
pages/    → Página que se monta en la ruta
```

---

### 4a. 🏷️ **categorias/** — CRUD de Categorías

| Archivo | Rol |
|---------|-----|
| `categorias.types.ts` | Interfaces `ICategoria`, `ICategoriaCreate`, `ICategoriaUpdate`, `ICategoriaPaginado` |
| `categorias.services.ts` | `getCategorias(offset, limit, nombre)`, `getCategoriaById`, `createCategoria`, `updateCategoria`, `deleteCategoria` |
| `CategoriasTable.tsx` | Tabla con TanStack Table + buscador + Modal inline + CRUD completo |
| `CategoriasForm.tsx` | Formulario con TanStack Form, campos: nombre, descripción, imagen_url, parent_id |
| `CategoriaPage.tsx` | Página wrapper |

**Modelo de datos**:
```
ICategoria { id, nombre, descripcion, imagen_url, parent_id }
```

**💡 Para defender**:
- **La tabla maneja CRUD completo en un solo componente** con estado `editing: ICategoria | null` — si es `null` → crear, si tiene datos → editar.
- **El buscador no busca mientras escribís** — solo al clickear "Buscar". Se almacena en `appliedSearch` para no hacer llamadas innecesarias.
- **Código muerto**: los archivos `modal/CategoriasCreateModal.tsx` y `CategoriasUpdateModal.tsx` **no se usan**. La tabla tiene su propio `<Modal>` inline.
- **Key forcing**: `key={editing?.id ?? "new"}` en el Modal fuerza a React a montar un formulario limpio cada vez.

---

### 4b. 📦 **productos/** — CRUD de Productos

| Archivo | Rol |
|---------|-----|
| `productos.type.ts` | Interfaces `Producto`, `CreateProductoDTO`, `UpdateProductoDTO`, `ProductoFilters`, etc. |
| `productos.service.tsx` | `getProducts`, `getProductById`, `createProduct`, `updateProduct`, `updateProductDisponibilidad`, `deleteProduct` |
| `ProductoTable.tsx` | Tabla con TanStack Table + búsqueda + **paginación manual** + Modal inline |
| `ProductosForm.tsx` | Formulario con TanStack Form, **carga categorías e ingredientes** para selectores |
| `catalogos.store.ts` | Store Zustand que **precarga catálogos de categorías e ingredientes** |
| `ProductoPage.tsx` | Página wrapper |

**Modelo de datos** (el más complejo):
```
Producto {
  id, nombre, descripcion, precio_base, stock_cantidad,
  disponible, activo,
  imagenes_url: string[],
  unidad_medida: UnidadMedida { nombre, simbolo, tipo },
  categorias: CategoriaBasic[],
  ingredientes: IngredienteBasic[],
  created_at, updated_at
}
```

**💡 Para defender**:
- **Es el feature más complejo** porque tiene relaciones N:M con categorías e ingredientes.
- **Tiene paginación manual** implementada con `offset/limit` — no todo en una página.
- **El formulario carga categorías e ingredientes vía React Query** para mostrarlos como checkboxes con toggles de "principal" y "removible".
- **Tiene código muerto**: `modals/ProductosCreateModal.tsx`, `modals/ProductosUpdateModal.tsx`, `modals/ProductosDetalleModal.tsx` — la tabla usa su propio Modal inline.
- **Los checkboxes de categorías e ingredientes en el formulario son interactivos**: podés marcar/desmarcar y establecer flags como "es_principal" o "es_removible".

---

### 4c. 🥘 **ingredientes/** — CRUD de Ingredientes

| Archivo | Rol |
|---------|-----|
| `ingredientes.type.ts` | Interfaces `IIngrediente`, `IIngredienteCreate`, `IIngredienteUpdate`, `IIngredientePaginado` |
| `ingredientes.service.ts` | `getIngredientes`, `getIngredienteById`, `createIngrediente`, `updateIngrediente`, `deleteIngrediente` |
| `IngredientesTable.tsx` | Tabla (estructura similar a categorías) |
| `IngredienteForm.tsx` | Formulario |
| `IngredientePage.tsx` | Página wrapper |

**Modelo de datos**:
```
IIngrediente {
  id, nombre, descripcion, es_alergeno, activo,
  producto_links: IIngredienteProductoBasic[],
  created_at, updated_at
}
```

**💡 Para defender**: Sigue exactamente el mismo patrón que categorías. Tiene un campo `es_alergeno` booleano y `producto_links` que muestra en qué productos se usa ese ingrediente (relación inversa).

---

### 4d. 📋 **ordenes/** — Kanban de Pedidos

| Archivo | Rol |
|---------|-----|
| `pedidos.type.ts` | Interfaces `IPedido`, `IPedidoCreate`, `IDetallePedido`, `IHistorialEstadoPedido`, `EstadoPedido`, `FormaPago`, `KanbanColumnProps`, `PedidoCardProps`, etc. |
| `pedidos.service.tsx` | `getPedidos`, `getPedidoById`, `createPedido`, `updatePedidoEstado`, `deletePedido` |
| `pedidos.store.tsx` | Store Zustand — estado global de pedidos: `loadPedidos`, `advancePedido`, `cancelPedido`, `setSelectedPedido` |
| `PedidosKanbanPage.tsx` | **Vista Kanban** (tablero de columnas) |

**Modelo de datos**:
```
IPedido {
  id, usuario_id, estado_codigo, forma_pago_codigo,
  subtotal, descuento, costo_envio, total,
  usuario: { nombre, apellido, email, celular },
  detalle_pedidos: IDetallePedido[],
  historial_estado: IHistorialEstadoPedido[],
  direccion, notas, activo,
  created_at, updated_at
}

EstadoPedido: "PENDIENTE" | "CONFIRMADO" | "EN_PREPARACION" | "EN_CAMINO" | "ENTREGADO" | "CANCELADO"
```

**💡 Para defender**:
- **Es el único feature que NO usa React Query para data fetching** — usa un **store Zustand** con `loadPedidos()` que se llama en un `useEffect`.
- **Usa `useMemo`** para agrupar los pedidos por estado (`groupedPedidos`), en vez de hacer un filtro por cada columna por separado (más eficiente).
- **Es el único feature con vista Kanban**: tablero visual con columnas por estado, tarjetas de pedido, y botón "Avanzar estado" para mover pedidos.
- **Muestra solo los primeros 2 productos** de cada pedido en la card, con `"+ N más"` si hay más, para no saturar visualmente.
- **No tiene formularios ni modales** — la interacción principal es avanzar/cancelar pedidos.

---

### 4e. 👥 **users/** — Autenticación y Gestión de Usuarios

| Archivo | Rol |
|---------|-----|
| `users.types.ts` | Interfaces `UserPublic`, `LoginUserDto`, `RegisterUserDto`, `IUserCreate`, `IUserUpdate`, `IUserPaginado`, `UserRole` (`ADMIN` | `STOCK` | `PEDIDOS` | `CLIENT`) |
| `useAuthStore.ts` | Store Zustand **con persistencia** — `login`, `logout`, `checkAuth`, `clearSession`, `hasRole` |
| `auth.service.ts` | Wrapper sobre `authApi.ts` (login, refresh) |
| `users.service.ts` | CRUD de usuarios: `getUsers`, `createUser`, `updateUser`, `deleteUser`, `assignRole`, `removeRole` |
| `LoginPage.tsx` | Página de login — redirige a `/` si ya autenticado |
| `UsersTable.tsx` | Tabla de usuarios con TanStack Table + **filtro por rol** + CRUD completo |
| `UsersForm.tsx` | Formulario con checkboxes de roles, campos según modo crear/editar |

**💡 Para defender**:
- **El store usa `zustand/persist`** para mantener el `accessToken` en `localStorage`. Al recargar la página, `checkAuth()` en `App.tsx` verifica si el token sigue siendo válido.
- **El formulario de usuarios es inteligente**: en modo crear pide contraseña; en modo editar no la pide y en cambio muestra checkbox de "Activo/Inactivo".
- **La gestión de roles es un CRUD separado**: al editar un usuario, se hace un **diff de roles** (calcula qué roles agregar y cuáles quitar) y se ejecutan `assignRole`/`removeRole` secuencialmente.
- **El ProtectedRoute** en el router se basa en `useAuthStore.isAuthenticated`.

---

## 🔁 Patrón Común en Todos los Features CRUD

Cada tabla (`*Table.tsx`) sigue esta estructura idéntica:

```
Estado local:
  - modalOpen
  - editing (T | null)  ← mismo tipo, cambia el rol
  - mutError
  - searchTerm / appliedSearch

React Query:
  - useQuery(['entidad', filtros], fetchFn)  ← obtiene datos
  - useMutation(create...)                    ← POST
  - useMutation(update...)                    ← PATCH
  - useMutation(delete...)                    ← DELETE
    onSuccess → invalidateQueries → closeModal

TanStack Table:
  - createColumnHelper<T>()
  - getColumns(openEdit, deleteMut)  ← closure pattern
  - useReactTable({ data, columns, getCoreRowModel })

Submit:
  - if (editing) → updateMut
  - else → createMut

Modal:
  - key={editing?.id ?? "new"}
  - <CategoriaForm initial={editing} onSubmit={handleSubmit} />
```

---

## ⚠️ Código Muerto Identificado

Estos archivos existen pero **no se usan en ningún lado**:

| Archivo | Motivo |
|---------|--------|
| `categorias/components/modal/CategoriasCreateModal.tsx` | Reemplazado por Modal inline en CategoriasTable |
| `categorias/components/modal/CategoriasUpdateModal.tsx` | Ídem |
| `productos/components/modals/ProductosCreateModal.tsx` | Reemplazado por Modal inline en ProductoTable |
| `productos/components/modals/ProductosUpdateModal.tsx` | Ídem |
| `productos/components/modals/ProductosDetalleModal.tsx` | Ídem |

---

## ⚠️ Deuda Técnica / Bugs Conocidos

1. **Interceptor duplicado**: `axiosInstance.ts` registra **dos interceptors de response** que ambos capturan 401 — el segundo es redundante y podría sobrescribir el comportamiento del primero.
2. **`ingresar` vs `ingredientes`**: `useAuthStore` importa de `"../services/auth.service"` que no existe (se llama `auth.service.ts`). Posible error de importación.
3. **`unidad_medida_id` hardcodeado a `1`**: en `ProductosForm.tsx`, línea 66, se envía `unidad_medida_id: 1` sin selector de unidad de medida en el formulario.

---

## 🎯 Preguntas Frecuentes de Defensa

### ¿Por qué TanStack Table y no una tabla de Material UI o Ant Design?

Porque TanStack Table es **headless** — no impone estilos. Con Tailwind CSS tenemos control total del diseño. Además es más liviana y flexible para personalizar cada celda con JSX.

### ¿Por qué Zustand y no Redux?

Zustand es más simple, tiene menos boilerplate, y se integra nativamente con React 19. Se usa solo para autenticación y pedidos (estado global que realmente necesita ser compartido). Para datos de API usamos React Query.

### ¿Por qué React Query y no fetch + useState?

React Query maneja automáticamente: caché, refetch, stale times, loading/error states, invalidación tras mutaciones, y evita race conditions. Reduce drásticamente el código boilerplate.

### ¿Por qué dos interceptors de Axios?

Error de implementación. Debería haber solo uno que maneje 401 → refresh → retry.

### ¿Cómo se maneja la autenticación?

Login → JWT → store en Zustand (persistido en localStorage) → interceptor de Axios inyecta Bearer token → si 401, intenta refresh → si falla, cierra sesión.
