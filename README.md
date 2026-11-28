# Simulador de ventiladores mecánicos

Aplicación web de una sola página (SPA) para **practicar la programación de ventiladores mecánicos** con alumnos: encendido, ajuste del paciente, selección de modo, parámetros (Vt, frecuencia, PEEP, FiO₂, ΔPsoporte…), alarmas y respuesta de un **pulmón de prueba conectado**.

Es un archivo único (`HTML + JS + CSS`) que se abre directamente en el navegador. No requiere instalación, servidor ni compilación.

> ⚠️ **Uso exclusivamente educativo.** Es una simulación con un modelo pulmonar simplificado. No es un dispositivo médico, no sustituye el manual del fabricante ni la capacitación con el equipo real, y no debe usarse para decisiones clínicas.

## Características

- **Selector de carcasas** para cambiar de modelo de ventilador sobre el mismo motor de simulación.
- **Motor de ventilación** con modelo pulmonar de un compartimento (compliance, resistencia, esfuerzo inspiratorio, PEEP intrínseca).
- **Pulmón de prueba conectado**: circuito con ramas inspiratoria y espiratoria, manómetro, pieza en Y, tubo endotraqueal, pulmones, tórax y diafragma que se mueven con el volumen y el esfuerzo del paciente.
- **Alarmas** por prioridad (presión alta/baja, Vt, VolMinEsp, fTotal, apnea, desconexión, batería) con sonidos según prioridad y silencio de 2 min.
- **Panel de instructor** con escenarios de paciente, sliders de mecánica pulmonar y fallas simuladas.
- **Casos de práctica** con objetivos que se marcan al cumplirse.
- **Sonidos**: alarmas, teclas, mando, encendido y un sonido de flujo de aire opcional; volumen general y silencio.
- **Responsivo** con modo de pantalla completa para proyectar en clase.

## Carcasas disponibles

| Carcasa | Fabricante | Tipo de interfaz | Fidelidad |
|---|---|---|---|
| Hamilton-T1 | Hamilton Medical | Pantalla táctil con curvas | Basada en fotos del equipo |
| LTV 1200 | CareFusion / Vyaire | Panel de LEDs y displays de 7 segmentos | Basada en foto del panel |
| Oxylog 3000 plus | Dräger | Pantalla táctil | Aproximación |
| SV300 | Mindray | Pantalla táctil | Aproximación |
| PB980 | Puritan Bennett | Pantalla táctil | Aproximación |
| Servo-i | Maquet / Getinge | Pantalla táctil | Aproximación |

Las carcasas marcadas como *aproximación* copian nombres de modos, parámetros y colores de forma orientativa; **no se basaron en el manual del fabricante**. Verifica rangos y nomenclatura antes de usarlas para enseñar.

## Modos de ventilación

(S)CMV / VC-CMV, APVcmv, PCV+, SIMV, APVsimv, PSIMV, ESPONT (SPONT/PSV), NIV y NIV-ST. Cada carcasa expone los modos que le corresponden, con su propia nomenclatura (por ejemplo VC-AC y PC-BIPAP en Oxylog, PRVC en SV300 y Servo-i, A/C VC+ en PB980, VC/VAC y CPAP/PSV en LTV 1200).

## Uso rápido

1. Abre `simulador-hamilton-t1.html` en un navegador moderno (Chrome, Edge, Firefox o Safari). **Se necesita conexión a internet** para cargar Bootstrap, los iconos y la tipografía desde CDN.
2. Elige la **carcasa** en la barra superior del equipo.
3. Programa el equipo:
   - **Pantalla táctil (T1, Oxylog, SV300, PB980, Servo-i):** mantén pulsado el botón de encendido, espera el autochequeo, en *Standby* elige sexo y altura (se calcula el peso corporal ideal), realiza *Compr. Prev*, elige el modo en **Modos**, ajusta valores en **Controles** y pulsa **Comenzar ventilación**.
   - **LTV 1200:** pulsa el botón bajo un control (su display parpadea), gira el mando o usa −/+ y confirma; elige modo con **Volumen/Presión** y **Selec.**; **Marcha/Paro** inicia la ventilación (para detener, púlsalo dos veces en 3 s).
4. Ajusta la mecánica del paciente en el **panel de instructor** o carga un escenario.
5. Toca la **pieza en Y** del pulmón para desconectar o reconectar el circuito.

### Cómo se ajusta un valor

Toca el parámetro, gira el mando (arrastrando, con la rueda del ratón o con los botones −/+) y púlsalo (o ✓) para confirmar.

| Tecla | Acción |
|---|---|
| ← → / ↑ ↓ | Ajustar el valor seleccionado |
| Enter | Confirmar |
| Esc | Cancelar / cerrar ventana |

## Panel de instructor

- **Escenarios:** paciente sano sedado, espontáneo estable, SDRA, EPOC (sedado y espontáneo), broncoespasmo severo y apnea.
- **Sliders:** compliance, resistencia, frecuencia espontánea y esfuerzo inspiratorio.
- **Fallas:** desconexión del circuito y alarma técnica de batería.

## Casos de práctica

1. SDRA sedado: ventilación protectora.
2. Paciente espontáneo estable.
3. EPOC sedado: evitar PEEP intrínseca.
4. Apnea en modo espontáneo.
5. Desconexión del circuito.

Cada caso lista objetivos (modo, Vt ≈ 6 ml/kg de PCI, frecuencia, PEEP, FiO₂, ausencia de alarmas…) que se marcan ✔ automáticamente.

## Tecnología

- HTML, JavaScript y CSS en un solo archivo, sin framework ni paso de compilación.
- [Bootstrap 5.3.3](https://getbootstrap.com/) para el layout y componentes.
- [Flaticon UIcons](https://www.flaticon.com/uicons) para iconos (CDN).
- Tipografía Noto Sans (Google Fonts).
- Canvas 2D para las curvas, SVG para el pulmón y los displays de 7 segmentos, y Web Audio API para los sonidos.

## Estructura del proyecto

```
.
├── simulador-hamilton-t1.html   # La aplicación completa
└── README.md
```

Dentro del HTML, el motor de simulación (`Engine`) está delimitado por los comentarios `ENGINE START` y `ENGINE END`, lo que facilita probarlo de forma aislada en Node.js.

## Limitaciones conocidas

- Modelo pulmonar de **un solo compartimento**; no simula intercambio gaseoso, hemodinamia ni fugas.
- Valores por defecto y límites de alarma **no provienen** de los manuales oficiales.
- Faltan modos como ASV o APRV y la mayoría de las funciones avanzadas de cada equipo.
- Las carcasas distintas de T1 y LTV 1200 son aproximaciones.
- Requiere internet para cargar las librerías por CDN.

## Hoja de ruta

- [ ] Acercar las carcasas Oxylog, SV300, PB980 y Servo-i a sus manuales con fotos de referencia.
- [ ] Modos ASV, APRV y ventilación con O₂ de alto flujo.
- [ ] Exportar un reporte de práctica por alumno.
- [ ] Modo sin conexión (librerías incluidas localmente).

## Créditos y marcas

Hamilton-T1 y Hamilton Medical son marcas de Hamilton Medical AG. LTV 1200 y CareFusion son marcas de sus respectivos titulares (Vyaire Medical). Dräger, Mindray, Puritan Bennett (Medtronic) y Servo-i (Getinge/Maquet) son marcas de sus propietarios. Este proyecto es independiente, no está afiliado ni respaldado por ninguno de ellos, y los nombres se usan únicamente para identificar el equipo que se busca emular con fines educativos.

## Licencia

Pendiente de definir. Si lo vas a publicar, agrega un archivo `LICENSE` (por ejemplo MIT para código abierto).
