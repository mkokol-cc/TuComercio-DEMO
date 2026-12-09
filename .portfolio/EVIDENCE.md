# EVIDENCE — TuComercio-DEMO

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `angular.json` — Archivo relevante de implementación/configuración.
- `package.json` — Manifiesto Node/Angular: dependencias y scripts.
- `tsconfig.json` — Archivo relevante de implementación/configuración.
- `README.md` — Archivo relevante de implementación/configuración.
- `src/app/model/Cheque.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/CierreCaja.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Cliente.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Compra.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/CuentaCorriente.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/DetalleCompra.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/DetalleVenta.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Factura.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Ingreso.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/MovimientoCuentaCorriente.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/MovimientoStock.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Pago.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Producto.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Proveedor.ts` — Archivo relevante de implementación/configuración.
- `src/app/model/Venta.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/categorias.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/cierres-caja.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/clientes.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/compras.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/in-memory-data.service.ts` — Archivo relevante de implementación/configuración.
- `src/app/services/ingresos.service.ts` — Archivo relevante de implementación/configuración.

## Rutas frontend detectadas (muestra)
- `` (src/app/app.routes.ts)
- `home` (src/app/app.routes.ts)
- `stock` (src/app/app.routes.ts)
- `remitos` (src/app/app.routes.ts)
- `proveedores` (src/app/app.routes.ts)
- `clientes` (src/app/app.routes.ts)
- `ventas` (src/app/app.routes.ts)
- `caja` (src/app/app.routes.ts)
- `reportes` (src/app/app.routes.ts)

## Señales técnicas (búsqueda en código)
- **Testing:**
  - `src/app/components/buscador-categoria/buscador-categoria.component.ts:44` — `ngOnInit(): void {`
  - `src/app/components/buscador-categoria/buscador-categoria.component.ts:54` — `this.categoriaSelected.emit(cat);`
  - `src/app/components/buscador-categoria/buscador-categoria.component.ts:63` — `this.categoriaCreated.emit(result);`
  - `src/app/components/buscador-categoria/buscador-categoria.component.ts:64` — `this.categoriaSelected.emit(result);`
  - `src/app/components/buscador-cliente/buscador-cliente.component.ts:44` — `ngOnInit(): void {`
- **CI/CD:**
  - `src/app/components/buscador-producto/buscador-producto.component.ts:76` — `private _filter(name: string): Producto[] {`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
