<span style="color:Orange" >
<H1> Extension GP - Facturacion </H1>
</span>

<span style="color:Orange" >
<H2> Extender pagina configuracion ventas y cobros (nativa) </H2>
</span>
Agregar un campo para seleccionar la serie que se estará utilizando en las pantallas de Facturacion y Proforma.


<span style="color:Orange" >
<H2> Tablas Nuevas </H2>
</span>

### Fact Header
Campo | Tipo de campo | Etiqueta | Referencia | Logica 
------|---------------|----------|------------|----------
No | Code[20] |N° Proforma |Tabla: N° Series 
Invoice Type |Options:Estimación,Proforma,Chatarra,Otros Ingresos,Nota de Credito,Tipo de Factura 
Customer No |Code[20]| N° de Cliente |Tabla: Clientes
Job No. |Code[20]|N° de Proyecto|Tabla:Proyectos 
Document Date |Date |Fecha de Documento 
Document Type |Options:Factura,Nota de Credito |Tipo de Documento 
Status |Options:Abierto,En Aprobacion,Aprobado,Rechazado,Registrado,Estado 
Payment Terms |Code[10]| |Condiciones de Pago |Clientes 
Invoice No |Code[20] |N° de Factura|Historico de Facturas de Venta / Historico de Notas de Credito de Venta 
Global Dimension 1 Code |Code[20]| Codigo Entidad |Valores de Dimensiones 
Fiscal Doc |Boolean |Documento Fiscal 
Currency Code |Code[10] |Cod. Divisa |Divisas 

### Fact Lines

Campo |Tipo de Campo |Etiqueta |Referencia |Logica 
------|--------------|---------|-----------|--------
Proforma No. |Code[20]|N° Proforma |Cabecera de Proforma 
Line No.|Interger |N° de Linea 
Line Type|Options:Estimacion,Chatarra,Otros Ingresos,Comentario|Partida 
Account Subcategory |Text[80] |Subcategoria de Cuenta |Categorias de Cuenta |Filtrar solo las que tengan Indentacion 1 y Categoria de Cuenta Ingresos 
G/L Account |Code [20] |Cuenta Contable |Catalogo de Cuentas 
Estimate No. |  Code [20] |N° de Estimación |Estimaciones y producciones 
Quantity | Decimal (4) |Cantidad 
Unit Price |Decimal (2)|Precio unitario 
Amount |Decimal (2) flowfield |Monto | |Quantity * Unit Price 
Proyect No. |Code[20]|N° de Proyecto |Proyecto 
Global Dimension 1 Code|Code[20] |Codigo Entidad |Valores de Dimensiones 
Status | Options:Abierto,En Aprobacion,Aprobado,Rechazado,Registrado|Estado 

 

 



 



