# MODEPSA · Sistema de Gestión de Ventas y Logística

MODEPSA es una empresa peruana dedicada a la fabricación y venta de pernos, tuercas y otros productos de sujeción. Hasta ahora, sus áreas de Ventas y Logística trabajaban por separado: para saber si un producto estaba disponible había que consultar manualmente al almacén, y los despachos y el inventario se anotaban en cuadernos.

Este proyecto es una aplicación web distribuida que conecta ambas áreas. Los vendedores consultan el stock de su sucursal en tiempo real y emiten comprobantes al instante, mientras que el almacén controla el inventario y los despachos desde el mismo sistema.

🔗 **Página:** https://modepsa.netlify.app

## ¿Qué hace el sistema?

Cada usuario accede según su rol y solo ve las funciones que le corresponden.

**Vendedor.** Desde su panel revisa las ventas del día y los pedidos pendientes. Puede buscar productos y conocer su stock disponible en la sucursal, registrar clientes con DNI o RUC y emitir boletas y facturas.

**Almacenero.** Su panel le muestra los productos que llegaron al stock mínimo. Se encarga de registrar entradas y ajustes de inventario, atender los despachos de los pedidos y mantener actualizados los productos y el transporte.

**Administrador.** Gestiona los usuarios del sistema, sus roles y su acceso.

## ¿Cómo está construido?

El sistema se divide en dos partes que se comunican a través de una API REST:

```mermaid
flowchart LR
    U(["👤 Usuario<br/>Navegador"])
    F["🖥️ Frontend<br/>Angular · Netlify"]
    B["⚙️ API REST<br/>Spring Boot · Render"]
    D[("🗄️ Base de datos")]

    U --> F
    F -- "HTTP + JWT" --> B
    B -- "JPA" --> D
```

El **frontend** está desarrollado en Angular 21 con Bootstrap y se publica en Netlify. El **backend** está desarrollado en Java 21 con Spring Boot y JPA, y se publica en Render.

El acceso está protegido con JWT y permisos por rol, las contraseñas se guardan cifradas con BCrypt y la sesión se cierra automáticamente tras un periodo de inactividad.

## Repositorios

| Repositorio | Contenido |
|---|---|
| [modepsa-frontend](https://github.com/modepsa/modepsa-frontend) | Interfaz web en Angular |
| [modepsa-api](https://github.com/calledmeDiego/modepsa-api) | API REST en Spring Boot |

## Equipo

Proyecto desarrollado por el **Grupo 3** para el curso *Soluciones Web y Aplicaciones Distribuidas* de la carrera de Ingeniería de Sistemas Computacionales, Universidad Privada del Norte:

- Cáceres Anculle, Milagros Nancy
- Cárdenas Luna, Diego Gabriel
- Robles Cisneros, Dominik André
- Zabaleta Espinoza, Jesús Orlando

Organización administrada por [@mila266](https://github.com/mila266).

