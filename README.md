# Cuenta Clara

Tu jornada. Tus cuentas. Todo claro.

Aplicación web móvil para vendedores de la ONCE orientada al control personal de:
- jornadas
- cupones
- activos
- rascas
- extras
- liquidaciones
- comisiones estimadas
- calendario e historial
- copias de seguridad

Los datos se guardan localmente en el navegador del dispositivo.

## Versión
v0.87.0


### Nuevo en v0.22
- Comparativa de ventas por día de la semana.
- Promedio, último resultado, variación y tendencia.
- Solo cuenta jornadas realmente trabajadas con ventas.


### Nuevo en v0.22
- Ayudas contextuales con botón ? en conceptos clave.
- Guía completa 'Cómo usar Cuenta Clara' dentro de Ajustes.
- Manual PDF para entregar a otros vendedores.


### Nuevo en v0.22
- Diferencia claramente la comisión estimada de la jornada anterior y la comisión estimada acumulada del mes.
- La comisión mensual aparece en la tarjeta principal de Inicio.
- La comisión de extras, si existe, aparece aparte.


### Nuevo en v0.22
- Tarjeta de comisión mensual más compacta.
- Texto simplificado a “Comisión estimada del mes”.
- Ayuda y cantidad alineadas en la misma fila.


## v0.28
- Nueva identidad visual definitiva: Cuenta Clara.
- Paleta verde petróleo/menta.
- Icono de app renovado.
- Iconos visuales y variaciones suaves de color en tarjetas principales.


## v0.33
- Acabado final de la pantalla principal.
- Iconos integrados sin aumentar la altura de las tarjetas.
- Ayuda (?) alineada arriba a la derecha en comisión, tramo y proyección.
- Comisión mensual simplificada: el desglose interno no ocupa espacio en Inicio.
- Espaciados compactados manteniendo legibilidad.


## v0.37
- Aviso automático al abrir cuando hay una versión nueva publicada.
- Botones Actualizar ahora / Más tarde.
- Se mantiene la actualización manual en Ajustes.


## v0.38
- Introducción automática la primera vez que se abre Cuenta Clara.
- Explica instalación, configuración inicial y uso diario.
- Botón para repetir la introducción desde Ajustes.


## v0.41.0 — revisión integral
- Auditoría completa de coherencia visual, textos, móvil y cálculos.
- La comparativa por día de la semana ya no necesita desplazamiento horizontal.
- Tramo y comisión ordinaria usan el mismo objetivo mensual previsto.
- Nueva jornada abre por defecto la jornada anterior.
- Se impiden jornadas duplicadas del mismo día.
- Validaciones reforzadas en cupones, extras, tarjeta e ingresos a cuenta.
- Campos numéricos manuales vuelven a quedar vacíos, nunca con un 0 forzado.
- Identidad verde unificada y limpieza de restos azules/morados.
- Versión interna actualizada para que los avisos automáticos de nuevas versiones funcionen.
- Copias de seguridad exportadas como cuenta-clara-copia.json.


## v0.44.0 — Otros productos
- Nuevo bloque “Otros” dentro de Añadir jornada.
- Productos: Paysafecard, Amazon, Google, Topii y Otro.
- Permite añadir varios productos e importes en una misma jornada.
- “Otros” se suma exclusivamente a la liquidación.
- No se añade a Venta ONCE, tramos ni comisión.
- Los importes quedan visibles en el detalle de la jornada y en la liquidación.


## v0.45.0 — Piloto de foto para Activos
- Nuevo botón “📷 Leer cierre de ventas” en Añadir jornada.
- Esta primera prueba no necesita API, clave ni servidor.
- Usa OCR en el propio navegador; requiere conexión a internet para cargar el lector.
- Reconoce inicialmente EUJ, TRI, MID, DUP y SUP.
- ORD se marca como pendiente de identificar y nunca se añade automáticamente.
- Siempre muestra una revisión antes de añadir los datos a Activos.
- Si la fiabilidad no es suficiente, el siguiente paso será probar una API de visión desde servidor.


## v0.46.0 — Tarjetas de jornada en una sola columna
- En móvil, cada tarjeta de “Tu jornada anterior” ocupa una fila completa.
- Vendido, comisión estimada, comisión por extras y pendiente de liquidar ya no comparten fila.
- Se mejora la legibilidad y se evita que títulos o textos queden apretados.


## v0.48.0 — Rascas con liquidación aplazada
- Opción visible dentro de Rascas por paquetes.
- Fecha de liquidación futura.
- Cuenta en venta/tramo/comisión desde hoy, pero no en pendiente de liquidar hasta confirmación.
- Tarjeta de Rascas aplazados en Inicio.


## v0.49.0 — Actualización del catálogo de rascas
- “7 de la Suerte 2025” se sustituye por “7 de la Suerte 2026” para nuevas jornadas.
- “Millonario 2024” se sustituye por “Millonario 2026” para nuevas jornadas.
- “Rasca de Verano 2026” se retira del catálogo vigente.
- Los registros históricos de los modelos antiguos se conservan sin cambios.


## v0.50.0 — Primer paquete del nuevo modelo no computable
- Nueva opción dentro de Rascas: “Primer paquete del nuevo modelo · no computable”.
- Se registra para el control de paquetes.
- No suma a venta ONCE, liquidación, tramo ni comisión.
- Queda identificado en la jornada con una etiqueta.
- No puede combinarse con “liquidación aplazada”.


## v0.51.0 — Puntos colaboradores
- Nuevo control para bares, cafeterías, peluquerías, tiendas y otros establecimientos que ayudan a vender cupones.
- Se pueden guardar varios puntos y seleccionarlos desde Nueva jornada.
- Por entrega: cupón, fecha de sorteo, llevados y devueltos.
- Vendidos = llevados − devueltos.
- Este control no vuelve a sumar venta ni liquidación, evitando duplicados.
- Resumen mensual e histórico por establecimiento.
- Gestión de puntos colaboradores desde Ajustes.


## v0.52.0 — Nuevo rasca Halloween
- Se añade Halloween al catálogo vigente.
- Precio: 3 €.
- Porcentaje de premios: 65,50 %.
- Categoría interna: Alto.
- La categoría se determina por el porcentaje de premios, no por el precio del rasca.


## v0.53.0 — Corrección de escritorio
- Nueva jornada se abre más ancha en ordenador.
- Se corrige el contenido cortado y el desbordamiento lateral.
- Los bloques se reorganizan para aprovechar el ancho de pantalla.
- El diseño móvil se mantiene sin cambios.
- No se modifica ninguna lógica ni cálculo.


## v0.54.0 — Ajuste de venta acumulada y proyección
- La cifra de “Venta acumulada” se adapta mejor al ancho del móvil y el símbolo € ya no debe salirse de la tarjeta.
- Se corrige el mensaje de proyección del tramo.
- Si la proyección todavía no alcanza matemáticamente el siguiente tramo, la app indica cuánto faltaría exactamente.
- Ejemplo: si proyecta 10.982,49 € y el 15 % empieza en 10.983,00 €, mostrará que faltan solo 0,51 € para el 15 %, en vez de limitarse a decir que llegará al 14 %.
- No se modifican los umbrales ni los cálculos de comisión: solo se mejora la lectura y la explicación de la proyección.


## v0.55.0 — Cambiar / crear mes
- Nuevo botón visible en Inicio: “Cambiar / crear mes”.
- Permite pasar fácilmente de septiembre a octubre o volver a cualquier mes ya creado.
- Si eliges un mes existente, conserva todos sus datos y recupera sus jornadas previstas.
- Si eliges un mes nuevo, se crea sin borrar el histórico anterior.
- El formulario explica claramente si estás abriendo un mes existente o creando uno nuevo.


## v0.56.0 — Días festivos
- Nuevo tipo “Festivo”, separado de Médico/Ausencia.
- Nuevo botón “Añadir festivo” en Incidencias y festivos.
- Al guardar un festivo, ese día se marca automáticamente como no laborable.
- En el calendario los festivos aparecen en rojo/rosa con icono 🎉 y texto “Festivo”.
- También puede añadirse “Día festivo” desde Ajustes > Excepciones del calendario.
- Un festivo ya no aparece como si hubieras ido al médico.


## v0.57.0 — Cierre de liquidaciones negativas o a cero
- Cuando toca liquidar y el pendiente es 0 € o negativo, aparece “✅ Entendido · cerrar liquidación”.
- Al cerrar, la jornada queda marcada como liquidada aunque no haya importe positivo que pagar.
- El saldo negativo no desaparece: queda registrado como saldo a favor para compensar en la siguiente liquidación.
- En el calendario, una liquidación cerrada con saldo negativo se muestra como liquidada en verde con un indicador rojo 🔴.
- Amarillo queda reservado para movimientos realmente pendientes de cerrar.


## v0.58.0 — Saldo a favor anterior
- Nuevo campo en Ajustes para introducir un saldo a favor que ya existía antes de empezar a usar Cuenta Clara.
- El saldo se muestra claramente en Inicio.
- Se descuenta automáticamente de las siguientes liquidaciones.
- Si una liquidación queda totalmente cubierta por ese saldo, puede cerrarse y el resto continúa guardado.
- Si una jornada genera un nuevo saldo negativo, se suma al saldo a favor existente.
- El histórico de liquidaciones indica cuánto saldo se aplicó y cuánto queda pendiente de compensar.


## v0.59.0 — Saldo pendiente permanente
- El saldo ya no es solo “inicial” ni solo a favor.
- En Ajustes puedes introducir un saldo anterior “A mi favor” o “Pendiente de pagar” al empezar a usar la app.
- Si el saldo se genera dentro de Cuenta Clara, se arrastra automáticamente aunque cambies de mes o estés de vacaciones.
- Saldo a favor: se descuenta de las siguientes liquidaciones.
- Saldo pendiente de pagar: se añade a la siguiente liquidación.
- Cuando el saldo queda compensado, vuelve automáticamente a 0 €.
- La tarjeta de Inicio cambia de color y texto según sea saldo a favor o saldo pendiente de pagar.


## v0.61.0 — Saldo pendiente permanente sobre la v60
- Mantiene el acceso por código y el panel de administración de la v60.
- Nuevo “Saldo pendiente anterior” en Ajustes.
- Permite saldo 💚 a favor o 🔴 pendiente de pagar.
- Si el saldo nace dentro de Cuenta Clara, se arrastra automáticamente entre meses y vacaciones.
- El saldo a favor se descuenta de siguientes liquidaciones.
- El saldo pendiente de pagar se suma a la siguiente liquidación.


## v0.62.0 — 2 dispositivos + ORD/VIE por fecha
- El panel de administración permite cambiar una licencia ya creada de 1 a 2 dispositivos (y viceversa) sin liberar el dispositivo existente.
- El mismo código puede activarse en el segundo dispositivo cuando la licencia tenga límite 2.
- El lector de cierre reconoce ORD como Cupón Ordinario (lunes-jueves) y VIE como Cupón Viernes.
- Los cupones TPV leídos se guardan por la fecha que aparece en el ticket.
- Cuando se abre la jornada de esa fecha, el TPV aparece ya precargado en Control de cupones.
- Se evita volver a guardar exactamente la misma línea OCR si ya estaba pendiente o guardada.
- Los activos EUJ/TRI/MID/DUP/SUP continúan funcionando como antes.


## v0.63.0 — Acumulación real de cupones TPV por fecha
- Parte de la v0.62.0 sin cambiar el resto.
- ORD/VIE siguen leyéndose desde la foto.
- Si lunes vendes 2 del miércoles y martes vendes otros 3, el miércoles aparecerá TPV 5.
- Ya no se descarta una venta válida solo porque tenga las mismas unidades e importe que otra anterior.
- Se evita contar dos veces la misma foto completa si se vuelve a escanear por error.


## v0.64.0 — Saldo a favor actualizado en tiempo real
- Parte de la v0.63.0 sin cambiar el resto de funciones.
- La tarjeta de saldo ya refleja las jornadas pendientes antes de cerrar la liquidación.
- Ejemplo: 243 € a favor + 70 € nuevos a favor = 313 € mostrados.
- Al cerrar la liquidación se conserva la lógica anterior y no se duplica ningún importe.


## v0.65.0 — Restaurado Rasca de Navidad
- Parte de la v0.64.0 sin cambiar ninguna otra función.
- Se restaura “Rasca de Navidad”.
- Precio: 5 €.
- Porcentaje de premios: 69,5 %.
- Categoría interna: Muy alto % de premios.


## v0.66.0 — Extras más seguros + desplegable + tarjeta sin bloqueo
- Parte de la v0.65.0 y conserva el resto de funciones.
- “Nombre del extra” pasa a ser un desplegable:
  - Extra Navidad
  - 11/11
  - Día del Padre
  - Día de la Madre
  - Extra Verano
- Se refuerza el guardado de Extras y se verifica que queden realmente persistidos antes de cerrar la ventana.
- Se conservan nombres de extras antiguos si ya estaban guardados.
- La jornada ya no se bloquea cuando Tarjeta supera la venta ONCE del día.
- Tarjeta sigue restando normalmente en la liquidación, ya que puede incluir ventas de cupones para fechas futuras.


## v0.67.0 — Sumar ventas de Extras + dinero pendiente visible
- Parte de la v0.66.0 y conserva el resto de funciones.
- Nuevo botón “➕ Sumar ventas” en cada extra.
- Permite sumar físicos vendidos y TPV vendidos sin recalcular manualmente el total.
- Ejemplo: 15 vendidos + 5 nuevos = 20 automáticamente.
- La tarjeta del extra muestra claramente:
  - Venta acumulada del extra.
  - Ingresado a cuenta.
  - Te queda por ingresar.
  - Comisión estimada.
- Los ingresos a cuenta asociados a un extra reducen automáticamente “Te queda por ingresar” sin afectar la comisión estimada.


## v0.68.0 — Ingresos a cuenta asociados obligatoriamente a Extras
- Parte de la v0.67.0 y conserva el resto de funciones.
- Se elimina “General / sin asociar”.
- El desplegable muestra los Extras que ya existen en el mes.
- Es obligatorio elegir un Extra para guardar el ingreso.
- Si no hay Extras creados, Cuenta Clara avisa antes de abrir el ingreso.
- El importe ingresado sigue descontando automáticamente del dinero pendiente de ese Extra.


## v0.69.0 — Extras continuos entre meses
- Los Extras pasan a tratarse como campañas que pueden durar varios meses.
- Al cambiar de mes, un Extra activo continúa automáticamente con existencias, ventas físicas, TPV, precio, comisión e ingresos acumulados.
- No hay que volver a introducir los datos al crear o abrir el mes siguiente.
- Nuevo botón “✅ Finalizar extra”: cierra la campaña al terminar su venta y evita que pase a meses posteriores, conservando todo el historial.
- “Borrar” queda reservado para eliminar definitivamente la campaña de todos los meses.
- Los ingresos a cuenta se acumulan durante toda la vida del Extra, aunque se hayan hecho en meses distintos.
- Migración automática de los Extras ya existentes de versiones anteriores.


## v0.70.0 — Liquidación normal + liquidación de Extras + total
- Parte de la v0.69.0 y conserva el resto de funciones.
- Los ingresos a cuenta de Extras aparecen identificados dentro de la liquidación.
- Al finalizar un Extra, se calcula automáticamente: venta total del Extra − ingresos a cuenta realizados.
- Solo la diferencia pendiente se añade como “Cierre Extra [nombre]”.
- La liquidación muestra por separado:
  - Liquidación normal.
  - Liquidación por Extras.
  - Ingresos a cuenta de Extras.
  - Cierres de Extras.
  - Saldo a favor aplicado, cuando proceda.
  - TOTAL A LIQUIDAR.
- Los Extras ya finalizados en v69 se migran automáticamente y generan su cierre pendiente si quedaba dinero por ingresar.
- Las liquidaciones cerradas guardan también el desglose normal/Extras en el histórico.


## v0.71.0 — Cierres de Extras solo hacia adelante
- Parte de la v0.70.0 y conserva el desglose de liquidación normal + Extras + total.
- No se generan cierres retroactivos para Extras que ya estaban finalizados antes de instalar esta versión.
- Se evita que un Extra ya liquidado manualmente vuelva a aparecer al día siguiente como pendiente.
- A partir de ahora, cada Extra que se finalice sí generará automáticamente su cierre pendiente:
  venta total − ingresos a cuenta realizados.
- Los cierres ya incluidos en liquidaciones cerradas se conservan en el histórico.


## v0.72.0 — Control TPV vs Cuenta Clara
- Parte de la v0.71.0 y conserva el resto de funciones.
- Nuevo control junto a Venta acumulada.
- Introduces la venta acumulada del TPV y Cuenta Clara calcula automáticamente la diferencia.
- Estados:
  - 🔎 Pendiente de revisar
  - ✅ Diferencia aclarada
  - ➖ No revisar
- Nota opcional para explicar la diferencia.
- El control es informativo y no modifica las ventas de la app.
- Se conserva un histórico por mes.


## v0.73.0 — Cierre mensual con venta oficial TPV
- Parte de la v0.72.0 y conserva el control de diferencias.
- Nuevo cierre mensual con TPV.
- La venta calculada por Cuenta Clara nunca se borra ni se sustituye.
- Al cerrar el mes se guardan:
  - Venta acumulada Cuenta Clara.
  - Venta final oficial TPV.
  - Diferencia de cierre.
  - Nota opcional.
- Para los resúmenes mensuales de un mes cerrado, prima la venta oficial del TPV.
- Sigue mostrándose siempre la venta de Cuenta Clara para poder comparar ambas cifras.
- El cierre mensual se puede editar si se necesita corregir la cifra oficial.


## v0.74.0 — Inicio ordenado
- Recoloca Control TPV y Cierre mensual debajo de los indicadores principales.
- Ambos quedan compactos y desplegables.
- No cambia cálculos ni datos.


## v0.75.0 — Controles TPV fuera de la cuadrícula
- Parte de la v0.74.0.
- Corrige el problema visual en móvil donde Control TPV y Cierre mensual quedaban comprimidos en columnas estrechas.
- Ambos controles salen completamente de la cuadrícula de indicadores.
- Ahora aparecen como tarjetas de ancho completo, una debajo de otra.
- Se mantiene el formato compacto/desplegable.
- No cambia ningún cálculo ni dato guardado.


## v0.76.0 — Posición definitiva de controles TPV
- Parte de la v0.75.0.
- Control TPV y Cierre mensual dejan de aparecer antes del encabezado de Cuenta Clara.
- Se colocan definitivamente después de los cuatro indicadores principales:
  Venta acumulada, Comisión estimada, Tramo actual y Proyección fin de mes.
- Mantienen ancho completo y formato desplegable.
- No cambia ningún cálculo ni dato.


## v0.77.0 — Recalcular saldo al editar jornadas liquidadas
- Parte de la v0.76.0.
- Corrige el caso en que una jornada se cerraba con un saldo a favor (ej. 67 €), luego se editaba a un valor correcto (ej. 61 €), pero el saldo anterior seguía guardado.
- Al editar o borrar una jornada incluida en una liquidación cerrada:
  - se recalcula la liquidación;
  - se reconstruye el saldo a favor desde esa liquidación hacia adelante;
  - se actualiza `carryBalance` con el resultado correcto.
- La misma protección se aplica a ingresos a cuenta de Extras editados o borrados después de estar liquidados.
- Incluye una reparación única al abrir v77 para corregir saldos históricos incoherentes de versiones anteriores.


## v0.78.0 — Extras activos y finalizados separados
- Parte de la v0.77.0.
- Los Extras finalizados dejan de aparecer mezclados con los activos.
- La sección Extras se divide en:
  - Extras activos.
  - Extras finalizados.
- Cada Extra muestra su propia comisión por separado.
- Los finalizados muestran:
  - Venta total.
  - Comisión final cerrada.
  - Estado: pendiente de cobrar en nómina.
- En Inicio, “Comisiones de Extras” muestra una línea por cada campaña, diferenciando Activo y Finalizado.
- El total general queda solo como referencia secundaria.


## v0.79.0 — Panel de licencias compacto + eliminación real
- Parte de la v0.78.0.
- Las licencias activas aparecen en filas compactas.
- Al tocar una fila se despliegan sus datos y acciones.
- Los bloqueados/caducados quedan en un apartado plegado y separado.
- Nuevo “Eliminar acceso”: borra definitivamente la licencia y sus dispositivos asociados.
- La licencia de administradora está protegida y no puede eliminarse.
- “Bloquear” pasa a ser explícitamente temporal.


## v0.80.0 — Comisión mensual de Extras separada por campaña
- Parte de la v0.79.0.
- Corrige el bloque mensual que seguía mostrando una única suma de comisiones de Extras.
- Ahora muestra una línea por cada Extra:
  - nombre;
  - comisión;
  - estado Activo o Finalizado · pendiente de cobrar en nómina.
- El total general queda solo como referencia secundaria.
- No se cambia ningún cálculo.


## v0.81.0 — Comisión de Extras sin duplicar
- Se mantiene solo el bloque mensual junto a la proyección.
- Se elimina la copia dentro de “Tu jornada anterior”.
- No cambia ningún cálculo ni dato.


## v82
Comisiones dentro de Extras.
## v83
Rascas aplazados incorporados hoy entran en la liquidación de hoy; jornadas ordinarias conservan su corte anterior. Detalle en histórico.

## v84 — Comisión especial del Extra de Navidad
- Navidad: 0–134 = 12 %, 135–199 = 13 %, 200–264 = 14 %, 265–334 = 15 %, 335–399 = 16,5 %, desde 400 = 17,5 %.
- Los demás sorteos extraordinarios conservan los umbrales generales.
- Se suman ventas físicas y TPV; el porcentaje alcanzado se aplica a toda la venta.
- Se corrige automáticamente la comisión de las campañas de Navidad guardadas, conservando los porcentajes manuales y todos los datos de ventas, existencias, ingresos y liquidaciones.
- Rascas sin cambios. Se incluye el manifest para instalación.

## v85 — Estadísticas históricas de rascas
- En Inicio > Cupones, rascas y activos > Rascas: nuevo resumen de solo lectura por mes seleccionado, año del mes seleccionado o desde siempre.
- Filtro por producto, con Rasca de Navidad al principio. Total de paquetes registrados y rascas equivalentes según el valor y precio del paquete; no representa ventas individuales comprobadas.
- Se distinguen paquetes computables, no computables y aplazados pendientes. Los aplazados se cuentan únicamente en su jornada original, no al liberarlos ni al liquidarlos.
- Los registros antiguos sin detalle de paquetes se indican como incompletos; no se inventan cantidades.
- Sin cambios en los cálculos de comisiones, ventas ni liquidaciones o en los datos guardados. ZIP con manifest e iconos originales.

## v86 — Fechas Ganadoras
- Nuevo rasca de 1 € por unidad, 59 % de premios (Resto de productos); paquete de 100 €, conforme a la regla existente del catálogo.
- Carácter obligatorio o voluntario sin confirmar.
- Disponible en el registro de jornadas y estadísticas históricas. Sin cambios en los tramos, los datos anteriores ni las liquidaciones.
- Para GitHub, extraer el ZIP y subir sus seis archivos sueltos a la raíz del repositorio, no la carpeta.

## v87 — Catálogo de rascas personalizable
- Ajustes > Gestionar catálogo de rascas: finalizar venta y reactivar. Los finalizados desaparecen de nuevas jornadas, pero se mantienen sus registros, liquidaciones y estadísticas, incluidos los aplazados. Al editar una jornada antigua se permite corregir los finalizados que ya figuran en ella.
- Añadir rasca con nombre, precio, porcentaje de premios, grupo de comisión, unidades del paquete y tipo; las unidades se proponen según la regla existente, pero pueden ajustarse. También se puede cambiar el tipo de un rasca.
- Fechas Ganadoras: voluntario. Las Mil y Una Noches sigue activo hasta que decidas finalizarlo.
- Preferencias locales guardadas automáticamente e incluidas en la copia de seguridad; no se modifican jornadas ni comisiones previas.
- Publicación: descomprimir y subir los seis archivos sueltos (incluido manifest.webmanifest) a la raíz del repositorio.
