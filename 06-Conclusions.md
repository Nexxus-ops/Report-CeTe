## Conclusiones

### Conclusiones y recomendaciones

CeTe integra inventario, compras, ventas, boletas y despachos mediante una aplicación Vue, una API en C# y PostgreSQL. El Sprint 4 añade el filtro de ventas por fecha y la confirmación del saldo de recepción, verificados localmente. [Pruebas del Sprint 4](05-Chapter-5.md#5245-execution-evidence-for-sprint-review).

#### Resultados técnicos del incremento

1. **Trazabilidad operativa.** La orden de compra y la recepción física están separadas. La venta confirma conjuntamente detalle, stock, pago registrado y boleta académica. La consulta conserva nombres y precios históricos; no existe emisión fiscal ni cobro electrónico integrado.
2. **Protección de las operaciones.** Las pruebas cubren aislamiento por empresa, permisos, reintentos, recepción parcial, anulación y concurrencia sobre la última unidad.
3. **Arquitectura.** El monolito modular aplica DDD en Identidad, Inventario, Abastecimiento, Ventas y Logística. Los contextos comparten una base de datos y una unidad de trabajo.
4. **Diseño y experiencia.** La landing ofrece navegación bilingüe y accesos por segmento. La prueba a 390 px confirmó que el botón de boleta queda accesible en el historial de ventas.
5. **Evolución del modelo.** Lotes, vencimientos, variantes, ubicaciones avanzadas, devoluciones y suscripciones se incluyen en el roadmap.

#### Contraste con Lean UX y los segmentos

| Planteamiento de los capítulos I y III | Evidencia disponible | Conclusión y siguiente comprobación |
| :--- | :--- | :--- |
| Problem Statement: seguimiento disperso mediante cuadernos y hojas de cálculo. | La ficha de Raúl relaciona el producto con su registro en cuadernos; Carmen valora reunir compras y ventas y explica sus dificultades con el ingreso manual. | Existe una señal cualitativa de relevancia para dueños y administradores. No demuestra reemplazo de sus herramientas ni adopción diaria. Observar el uso repetido y registrar una línea base. |
| Hypothesis 1: reducir el tiempo y esfuerzo del registro y control operativo. | Luis evaluó Figma; Carmen y Luis solicitaron escaneo y Carmen señaló vencimientos y alertas. Jaime valoró el saldo pendiente en una recepción parcial y describió dificultad para ubicar el flujo y confirmar el stock resultante. El registro continúa siendo manual. | La hipótesis no está validada. No hay comparación de tiempos con la aplicación AV2; las sugerencias identifican fricción y oportunidades que deben priorizarse antes de prometer ahorro. |
| Hypothesis 2: aumentar confianza y retención mediante visibilidad del negocio. | Raúl, Carmen y Nicol valoran las ventas del día y el dashboard. Nicol encontró fricción al abrir una boleta y propuso un acceso directo desde el indicador. Persisten solicitudes sobre navegación, notificaciones y registro de mercancía. | La utilidad percibida del panel es una señal inicial. No se midieron retención, confianza sostenida ni disposición a pagar; la propuesta de S/80 mensuales continúa siendo una hipótesis comercial. |
| G1: reducir 30% el tiempo de una venta. | El flujo con boleta cuenta con una prueba técnica. | Falta comparar el tiempo de la misma tarea antes y con CeTe. |
| G2: lograr 90% de coincidencia del stock. | Jaime evaluó la recepción parcial de cuatro de diez unidades. Las pruebas técnicas cubren recepciones, ventas y anulaciones. | La sesión aporta evidencia cualitativa. Queda por medir la coincidencia del stock. |
| G3: lograr 80% de éxito sin ayuda al consultar boleta y cambiar idioma. | Nicol señaló una dificultad para ubicar la boleta. El navegador comprobó el acceso, el cambio de idioma y la navegación por teclado. | Queda por medir la tasa de éxito sin ayuda por segmento. |

La validación reúne **ocho registros**. En el segmento operativo, dos sesiones corresponden a CeTe y una al prototipo de Figma. [Registro por segmento](05-Chapter-5.md#5321-cobertura-de-la-ronda-de-validación).

#### Recomendaciones y roadmap

| Prioridad | Próximo resultado | Criterio para considerarlo cerrado |
| :--- | :--- | :--- |
| Publicación audiovisual | Completar la retrospectiva y la distribución de los videos. | About-the-Team en YouTube, Stream y la landing. Publicar en Stream el [About-the-Product disponible en YouTube](https://youtu.be/V49TZ5P5Rsk). |
| Siguiente iteración | Evaluar la navegación móvil, el ingreso manual y las alertas priorizadas por usuarios. | Prototipar y validar una solución, vincularla al backlog y medir si disminuye la dificultad observada. |
| Siguiente iteración | Evolucionar agregados, integridad y mantenimiento de datos. | Aplicar los criterios del capítulo IV: migraciones ensayadas, restricciones consistentes, referencias de origen y responsabilidades de contexto verificadas. |

## Video About-the-Team

El contenido del About-the-Team abarca el proceso de trabajo de Nexxus, las decisiones de diseño con DDD, la retrospectiva y los aportes de los cinco integrantes.

**Edición en curso.** [Montaje en Canva](https://www.canva.com/d/mA3bW8S9nOk7TK0) · [Carpeta de evidencias](https://drive.google.com/drive/folders/1xVEEo9wgbIuEtw1UIYaJLxzBtxMa2upI?usp=sharing).
