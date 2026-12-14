# Savora – Sistema web e-commerce para restaurantes

Documentación del análisis de **Savora**, un sistema web de comercio electrónico para un restaurante: catálogo del menú, carrito, pedidos, ventas, entregas, proveedores, comentarios y reportes.

## Estructura del repositorio

```
Savora/
├── README.md
└── docs/
    ├── casos-de-uso/        Casos de uso extendidos en formato CRUD (Excel)
    ├── diagramas/           Diagramas de casos de uso (PDF)
    ├── estimacion-costos/   Estimación de costos del software (Excel)
    └── mockup/              Prototipo visual de la interfaz del cliente (PDF)
     
```

| Carpeta | Archivo | Contenido |
|---|---|---|
| `docs/casos-de-uso` | `Casos_de_uso_extendidos_Savora.xlsx` | Un resumen y una hoja por caso de uso (CU01–CU12) con flujos CRUD y excepciones |
| `docs/diagramas` | `Casos_de_uso_Savora.pdf` | Exportación en PDF de los diagramas (5 páginas) |
| `docs/estimacion-costos` | `Estimacion_de_Costos_del_Software.xlsx` | Infraestructura, proveedores, talento humano y resumen ejecutivo |
| `docs/mockup` | `Mockup_Savora.pdf` | Prototipo de 7 pantallas del Cliente: inicio de sesión, registro, inicio, personalizar plato, checkout, seguimiento del pedido y perfil |

## Actores

- **Administrador**: control total del sistema.
- **Gerente**: supervisa y consulta; modifica y activa o desactiva registros.
- **Auxiliar**: opera pedidos, ventas y entregas.
- **Cliente**: compra en la tienda en línea.

## Requisitos y casos de uso

| ID | Requisito / caso de uso |
|---|---|
| RF01 / CU01 | Iniciar sesión |
| RF02 / CU02 | Administrar usuarios |
| RF03 / CU03 | Gestionar categorías |
| RF04 / CU04 | Gestionar subcategorías |
| RF05 / CU05 | Gestionar productos |
| RF06 / CU06 | Administrar carrito |
| RF07 / CU07 | Gestionar pedidos |
| RF08 / CU08 | Gestionar ventas |
| RF09 / CU09 | Gestionar proveedores |
| RF10 / CU10 | Gestionar entregas |
| RF11 / CU11 | Gestionar comentarios |
| RF12 / CU12 | Generar reportes |

## Mockup

| # | Pantalla | Caso de uso |
|---|---|---|
| 1 | Iniciar sesión | CU01 |
| 2 | Crear cuenta | CU01 (extend: Registrarse) |
| 3 | Inicio: categorías, ofertas y restaurantes | CU03, CU04, CU05 |
| 4 | Personalizar plato | CU05, CU06 |
| 5 | Checkout y confirmación del pedido | CU06, CU07 |
| 6 | Seguimiento del pedido | CU07, CU10 |
| 7 | Perfil del usuario | CU02 |

El mockup cubre solo la vista del Cliente.

## Relaciones entre casos de uso

- **include:** CU07 (pedidos) incluye CU06 (carrito).
- **extend:** Registrarse y Recuperar contraseña (CU01); Subir imagen del producto (CU05); Cancelar pedido (CU07); Notificar al cliente (CU10); Registrar comentario propio y Moderar o responder comentario (CU11); Exportar reporte PDF/Excel (CU12).
