# Automatización de Facturación y Recibos — SAP Business One vía DTW

Solución técnica para la **carga masiva automatizada** de datos transaccionales en SAP Business One mediante el Data Transfer Workbench (DTW), integrando archivos planos estructurados y consultas SQL embebidas para eliminar errores manuales y optimizar los tiempos operativos.

---

## Resultados obtenidos

| Métrica | Resultado |
|---|---|
| Reducción en tiempo de procesamiento operativo | **30%** |
| Reducción de errores manuales | **15%** |
| Volumen de documentos por ejecución | **500+** |
| Bases de datos (empresas) en producción | **4** |

---

## Stack tecnológico

![SAP Business One](https://img.shields.io/badge/SAP_Business_One-0FAAFF?style=for-the-badge&logo=sap&logoColor=white)
![SQL](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![XML](https://img.shields.io/badge/XML-FF6600?style=for-the-badge&logo=xml&logoColor=white)

---

## Descripción del proyecto

El sistema automatiza 4 procesos de negocio que se ejecutan como tareas programadas mediante archivos `.bat`. Cada proceso toma datos de archivos de texto estructurados (`.txt`) y los carga masivamente en SAP B1 a través del DTW.

### Flujo completo del proceso

```
Clientes.bat          →  Crea/actualiza socios de negocio + responsabilidades fiscales
EstadoPago.bat        →  Carga estado de entrega y forma de pago (UDO personalizado)
Facturas.bat          →  Crea órdenes de venta (oOrders)
  ↓
[MANUAL] Asistente de creación de documentos en SAP B1
  Convierte órdenes de venta → Facturas (OINV) de forma masiva
  ↓
Recibos.bat           →  Aplica recibos de pago a facturas entregadas (SQL directo a BD)
```

---

## Estructura del repositorio

```
📁 xml/                          → Configuraciones DTW (mapeo de campos)
│   ├── Clientes.xml             → Socios de negocio + direcciones
│   ├── ResponsabilidadesClientes.xml → Responsabilidades fiscales (UDO)
│   ├── EstadoPago.xml           → Estado de entrega y pago (UDO)
│   └── Facturas.xml             → Pedidos de venta
│
📁 data/                         → Archivos de datos de ejemplo (datos ficticios)
│   ├── clientes/
│   │   ├── Datos_Cliente.txt
│   │   ├── Direcciones_Cliente.txt
│   │   ├── Responsabilidades_Cliente.txt
│   │   └── Lineas_Responsabilidades_Cliente.txt
│   ├── estado_pago/
│   │   ├── ESTADO.txt
│   │   └── PAGO.txt
│   └── facturas/
│       ├── ENCABEZADOFR.txt
│       └── LINEASFR.txt
│
📄 Clientes.bat                  → Ejecuta carga de clientes + responsabilidades
📄 EstadoPago.bat                → Ejecuta carga de estado de pago
📄 Facturas.bat                  → Ejecuta carga de facturas
📄 Recibos.bat                   → Ejecuta generación de recibos vía SQL
```

---

## Características técnicas destacadas

### 1. Integración SQL directa en DTW
`Recibos.xml` no usa archivos planos — las consultas SQL están embebidas directamente en el XML (`FilesTypes=3`). Esto permite que el DTW consulte en tiempo real la base de datos SAP HANA y genere los recibos de pago solo para las facturas que cumplan las condiciones:

- Estado `ENTREGADO` (o `PRE` para tarjeta/consignación)
- Sin recibo de pago previo (evita duplicados automáticamente)
- Filtrado por serie de facturación con etiqueta `CALL`
- 5 escenarios de pago: efectivo, tarjeta, consignación, compra por internet, nota crédito

### 2. UDOs personalizados
El proyecto utiliza dos Objetos Definidos por el Usuario (UDO) en SAP B1:
- `UDO_FE_RES_FIS_SN` — Responsabilidades fiscales por socio de negocio
- `UDO_TV_PROK` — Estado de pedido y forma de pago (tabla intermedia para recibos)

### 3. Arquitectura multi-empresa
La misma estructura de archivos funciona en **4 bases de datos** distintas. Para adaptarla a una empresa diferente solo se requiere cambiar 3 parámetros en cada XML: `<Company>`, `<Password>` y las rutas de los archivos.

### 4. Validación y trazabilidad
El DTW genera un log por cada ejecución con estado `Succeeded/Failed`, registros creados y actualizados. Permite auditar cualquier importación desde el Log Manager.

---

## Configuración

### Prerequisitos en SAP Business One

Antes de ejecutar los procesos en una nueva base de datos se deben crear:

**Tablas de usuario (UDT):**
| Tabla | Descripción | Tipo |
|---|---|---|
| `OK1_FE_RES_FIS_SN` | Responsabilidades fiscales | Documento |
| `OK1_FE_RES_FIS_SN_L` | Líneas responsabilidades fiscales | Filas de documento |
| `TV_PROKOMPRA` | Estado de pedido | Datos maestros |
| `TV_PROKOMPRAP` | Forma de pago | Filas de datos maestros |

**Campos de usuario (UDF) requeridos en `OCRD` (Socios de negocio):**
`U_BPCO_Address`, `U_BPCO_City`, `U_BPCO_TP`, `U_BPCO_RTC`, `U_BPCO_TDC`, `U_BPCO_Nombre`, `U_BPCO_1Apellido`, `U_BPCO_2Apellido`, `U_BPCO_CS`, `U_DocFormEnt`, `U_CSS_CCO_AUDP`, `U_Celular`, `U_FechaNac`, `U_Genero`, `U_addInFaElectronica_email_contacto_FE`

### Configuración de los XML

Reemplazar los siguientes valores en cada archivo XML:

```xml
<UserName>YOUR_SAP_USER</UserName>
<Password>YOUR_SAP_PASSWORD</Password>
<Company>YOUR_COMPANY_DB</Company>
<Server>NDB@YOUR_SERVER:30013</Server>
```

Y actualizar las rutas de los archivos `.txt`:
```xml
<Files>
  <BusinessPartners>C:\...\YOUR_COMPANY_DB\Clientes\Datos_Cliente.txt</BusinessPartners>
</Files>
```

> ⚠️ **Importante:** La contraseña debe ser **idéntica** en todos los XML que compartan usuario. Una discrepancia causa fallo silencioso sin mensaje de error visible.

---

## Ejecución

Los procesos se ejecutan en este orden:

```bash
# 1. Cargar clientes y responsabilidades fiscales
Clientes.bat

# 2. Cargar estado de entrega y pago
EstadoPago.bat

# 3. Crear órdenes de venta
Facturas.bat

# 4. [MANUAL en SAP B1]
# Ventas - Clientes → Asistente de creación de documentos
# Convertir órdenes de venta → Facturas (selección masiva)

# 5. Aplicar recibos de pago
Recibos.bat
```

---

## Autor

**Nazly** — [nazly-u-dev.vercel.app](https://nazly-u-dev.vercel.app)

---

*Los datos de ejemplo en `/data` son ficticios y no contienen información real de ninguna empresa.*
