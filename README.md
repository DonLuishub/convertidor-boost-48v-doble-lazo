# Convertidor Boost síncrono 24 V → 48 V con control en doble lazo

Proyecto integrador de **Electrónica de Potencia** — Ingeniería Electrónica, Institución Universitaria ITM (2026-2).

Convertidor DC-DC elevador síncrono montado sobre el PCB estandarizado del curso (`Boost_Converter v4`), con control en cascada (lazo interno de corriente del inductor + lazo externo de tensión), pensado para el **bus DC de 48 V de sistemas solares aislados en sedes educativas rurales de Zonas No Interconectadas (ZNI)** de Colombia.

> **Estado:** diseño, modelado, auditoría del PCB y memoria de cálculo completos. La validación experimental (lazo abierto y cerrado) está en curso; los resultados medidos se agregarán al informe.

---

## Descripción y objetivo

En una sede rural con un sistema fotovoltaico aislado, el banco de baterías de 24 V varía entre ≈18 V y ≈30 V según su estado de carga. Los equipos de red (router, antena, PoE) y la iluminación LED necesitan un bus estable. Se eligió **48 V** porque:

- a igual potencia, la corriente se reduce a la mitad y las pérdidas en el cableado a la cuarta parte;
- es el nivel normalizado para telecomunicaciones (ETSI EN 300 132-2);
- con su máximo de 57 V se mantiene dentro de la clase ES1 (≤ 60 V DC) de la IEC 62368-1, segura para un entorno con niños.

**Objetivo general:** diseñar, calcular e implementar en laboratorio un convertidor Boost síncrono con control en doble lazo sobre el PCB del curso, que eleve 18–30 V a un bus regulado de **48 V / 60 W**, mediante el dimensionamiento de componentes, el modelado promediado y de pequeña señal, la evaluación de la fuente de entrada y un protocolo de energización gradual.

### Hoja de requerimientos

| Parámetro | Valor |
| --- | --- |
| Tensión de entrada | 24 V nominal (18–30 V) |
| Tensión de salida | 48 V (protección por sobretensión en 57 V) |
| Potencia / corriente nominal | 60 W / 1,25 A (R = 38,4 Ω) |
| Frecuencia de conmutación | 60 kHz |
| Rizado de corriente ΔI<sub>L</sub> | 20–40 % de I<sub>in</sub> (36 % en el punto nominal) |
| Rizado de tensión ΔV<sub>o</sub>/V<sub>o</sub> | ≤ 1–2 % (0,99 % nominal) |
| Topología | Boost síncrono (Q1 bajo, Q2 alto, IRF540N) |

---

## Arquitectura

```mermaid
flowchart LR
    subgraph Potencia
        VIN["Fuente DC 18–30 V<br/>(emula banco 24 V)"] --> ACS["ACS712-30A<br/>sensor de i_L"] --> L1["L1 220 µH"] --> SW["Celda síncrona<br/>Q1 (bajo) / Q2 (alto)"] --> C2["C2 22 µF"] --> CARGA["Bus 48 V<br/>carga 38,4 Ω"]
    end
    subgraph Control["MCU (STM32G474 / ESP32)"]
        VREF["V_ref = 48 V"] --> CV["PI de tensión<br/>6 kHz"] -->|"i_L* ≤ 5 A"| CI["PI de corriente<br/>60 kHz"] --> PWM["PWM<br/>d = 1 − D"]
    end
    PWM --> LS["Adaptación de nivel<br/>2N7000 (Q4, Q5)"] --> DRV["IR2110<br/>bootstrap"] --> SW
    EN["LM555 biestable<br/>PULL_ON / PULL_OFF"] -->|SD| DRV
    ACS -->|OUT_I| CI
    C2 -->|"DIV_OUT (R3/R4)"| CV
    VIN -->|"DIV_IN (R1/R2)"| Control
```

El PCB se divide en seis etapas: **potencia**, **disparo y adaptación de nivel**, **habilitación (SD)**, **sensado**, **alimentación auxiliar** (7815/7805) e **interfaz digital** (conector J2).

| Modelo 3D del PCB | Esquemático |
| --- | --- |
| ![Modelo 3D](hardware/render/Boost_Converter_3D.png) | ![Esquemático](docs/img/esquematico.png) |

### Control en cascada

| Especificación | Lazo de corriente | Lazo de tensión |
| --- | --- | --- |
| Frecuencia de cruce | 6 kHz (f<sub>sw</sub>/10) | 500 Hz (< f<sub>RHPZ,min</sub>/3 = 1,3 kHz) |
| Margen de fase | ≥ 60° | ≥ 60° |
| Controlador | PI incremental + anti-windup | PI incremental + anti-windup, i<sub>L</sub>* ≤ 5 A |
| Discretización | Tustin con prewarping | Tustin con prewarping |
| Desempeño | e<sub>ss</sub> ≈ 0 | M<sub>p</sub> ≤ 5 %, t<sub>s</sub> ≤ 20 ms, e<sub>ss</sub> ≤ 0,5 % |

El cero en el semiplano derecho (RHPZ) baja a **3,9 kHz** en el peor caso (V<sub>in</sub> = 18 V a plena carga), y eso es lo que limita el ancho de banda del lazo de tensión.

---

## Requisitos previos

**Hardware**
- PCB `Boost_Converter v4` del curso, con las modificaciones de la auditoría (ver más abajo).
- Microcontrolador con ADC de 12 bits sincronizable con el PWM: STM32 Nucleo-G474RE (alternativa: ESP32).
- Fuente DC regulada 0–30 V / 5 A con límite de corriente y fuente auxiliar de 18–20 V para `V_INSTRUMENTACION`.
- Carga electrónica DC (≥ 100 W, ≥ 60 V) o banco resistivo de 38,4 Ω.
- Osciloscopio de 4 canales ≥ 100 MHz, sonda diferencial, pinza de corriente DC, multímetros y medidor LCR.
- EPP: gafas de seguridad y tapete aislante.

**Software**
- MATLAB/Simulink con Control System Toolbox (modelado, `sisotool`, `c2d` Tustin).
- PSIM (simulación del doble lazo).
- STM32CubeIDE (firmware).
- Autodesk Eagle/Fusion (opcional, para abrir el diseño del PCB).
- Microsoft Word o LibreOffice para el informe.

---

## Instrucciones paso a paso

### 1. Clonar el repositorio

```bash
git clone https://github.com/DonLuishub/convertidor-boost-48v-doble-lazo.git
cd convertidor-boost-48v-doble-lazo
```

### 2. Revisar el diseño

1. Lee el informe en [`docs/informe/`](docs/informe/): requerimientos, modelo promediado, funciones de transferencia, auditoría del PCB y memoria de cálculo.
2. Abre el esquemático [`hardware/Boost_Converter_sch_v4.pdf`](hardware/Boost_Converter_sch_v4.pdf) y el plano [`hardware/Boost_Converter_bdr_v3.pdf`](hardware/Boost_Converter_bdr_v3.pdf).
3. Consulta la lista de materiales en [`hardware/BOM.csv`](hardware/BOM.csv) (o `BOM.xlsx`).

### 3. Aplicar las modificaciones al PCB antes de energizar

La auditoría encontró defectos que pueden dañar la tarjeta o anular la parada segura:

| Componente | Valor del BOM | Valor de diseño | Motivo |
| --- | --- | --- | --- |
| C23, C27 (snubbers) | 0,47 µF | **No montar**; si hace falta, 1 nF / 100 V | Con 0,47 µF cada snubber disiparía ≈ 65 W |
| R30, R31 | sin valor | **15 Ω, ½ W** no inductiva | R<sub>s</sub> = √(L<sub>σ</sub>/C<sub>p</sub>), método de Todd; disipa 0,14 W |
| R13 | sin valor | **470 Ω, 1 W** | Con 1 kΩ, SD quedaría en 8,5 V < V<sub>IH</sub> = 9,5 V y el driver no se bloquea |
| R1 / R2 | sin valor | **100 kΩ / 8,2 kΩ**, 1 % | 36 V → 2,73 V en el ADC |
| R3 / R4 | sin valor | **100 kΩ / 5,1 kΩ**, 1 % | 60 V → 2,91 V en el ADC |
| Entrada PWM | — | **Pull-up de 10 kΩ** | Con el PWM en bajo, Q1 queda encendido y cortocircuita la entrada |
| Entradas ADC | — | 2,2 nF | Filtro antialias |

### 4. Configurar el firmware

Puntos clave (pseudocódigo completo en el informe, sección *Implementación*):

- **Inversión del PWM:** la cadena Q4–Q5 hace que el ciclo útil de Q1 sea `D = 1 − d_PWM`. Calcular `CCR = (1 − D) · ARR`.
- **Arranque seguro:** poner el pin PWM en alto (Q1 apagado) **antes** de habilitar SD.
- **Muestreo:** el ADC se dispara en el centro del periodo PWM; lazo de corriente a 60 kHz y lazo de tensión cada 10 periodos (6 kHz).
- **Protecciones:** `i_L > 5,5 A`, `V_o > 57 V` o `V_in < 17 V` → PWM en alto y SD apagado.
- **Calibración:** ajustar la ganancia de los divisores en dos puntos (24 V y 48 V) con un multímetro de 4½ dígitos; la tolerancia del 1 % introduce hasta ±1,9 % de error.

### 5. Ejecutar el protocolo de energización gradual

Siempre con dos personas presentes, gafas de seguridad y límite de corriente en la fuente.

| Paso | Prueba |
| --- | --- |
| 0 | Preparación: fuente de potencia en 0 V / 0,5 A, auxiliar en 18 V / 150 mA |
| 1 | Inspección sin energía: medir R1–R4, R13, R30, R31; continuidad; L1 con LCR |
| 2 | Solo alimentación auxiliar: verificar +15 V y +5 V |
| 3 | Habilitación: SD ≈ 10,8 V con PULL_OFF y < 1 V con PULL_ON |
| 4 | Señales de mando sin potencia: PWM, HIN/LIN, V<sub>GS</sub> y tiempo muerto |
| 5–6 | Lazo abierto a 5 V y subida por escalones a 12, 18 y 24 V |
| 7 | Captura de V<sub>DS</sub> y ajuste del snubber |
| 8–9 | Mediciones en el punto nominal y barrido de M(D) |
| 10–12 | Lazo cerrado, escalones de carga/referencia/entrada y curva de eficiencia |
| 13 | Apagado seguro |

**Criterios de aborto:** límite de corriente sin causa, olor o humo, V<sub>DS</sub> > 80 V, temperatura > 80 °C o V<sub>o</sub> > 57 V → pulsar `PULL_OFF` y apagar la fuente.

---

## Evidencias y resultados

### Resultados de diseño

**Punto de operación** (L = 220 µH, C<sub>o</sub> = 22 µF, f<sub>sw</sub> = 60 kHz, P<sub>o</sub> = 60 W)

| Variable | V<sub>in</sub> = 18 V | V<sub>in</sub> = 24 V | V<sub>in</sub> = 30 V |
| --- | --- | --- | --- |
| Ciclo de trabajo D | 0,625 | 0,500 | 0,375 |
| Rizado ΔI<sub>L</sub> | 0,85 A | 0,91 A | 0,85 A |
| Corriente pico I<sub>L,pk</sub> | 4,13 A | 3,23 A | 2,65 A |
| Rizado ΔV<sub>o</sub>/V<sub>o</sub> | 1,23 % | 0,99 % | 0,74 % |
| f<sub>RHPZ</sub> | 3,91 kHz | 6,95 kHz | 10,85 kHz |

**Funciones de transferencia** (punto nominal, R = 38,4 Ω, D = 0,5)

```
G_id(s) = 10 (1 + s/2367) / (1 + s/43640 + s²/7187²)
G_vd(s) = 96 (1 − s/43636) / (1 + s/43640 + s²/7187²)
ω_RHPZ  = R(1 − D)² / L = 43 636 rad/s  (6,95 kHz)
```

**Fuente de entrada:** se evaluó alimentar el convertidor desde un panel FV en lugar de una fuente DC. Con panel cambian el ciclo de trabajo (lo fija el MPPT, D = 0,604), la corriente pico (6,43 A), el capacitor de entrada (≥ 9,5 µF) y la planta de control. Para el prototipo se mantiene la **fuente DC regulada**, porque en la aplicación real el convertidor se alimenta del banco de baterías y la fuente da repetibilidad y límite de corriente.

### Resultados experimentales

Pendientes. Se registrarán en el informe: oscilogramas de V<sub>GS</sub>, V<sub>DS</sub>, i<sub>L</sub> y rizado de v<sub>o</sub>; curvas M(D) y η(P<sub>o</sub>) experimentales; y M<sub>p</sub>, t<sub>s</sub> y e<sub>ss</sub> en lazo cerrado.

---

## Estructura del repositorio

```
convertidor-boost-48v-doble-lazo/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── img/                         # Imágenes usadas en este README
│   │   ├── esquematico.png
│   │   └── plano_pcb.png
│   └── informe/
│       └── Informe_Boost_final.docx # Informe en la plantilla institucional RA
└── hardware/
    ├── Boost_Converter_sch_v4.pdf   # Esquemático (Eagle 9.7)
    ├── Boost_Converter_bdr_v3.pdf   # Plano de la tarjeta
    ├── BOM.csv                      # Lista de materiales (legible en GitHub)
    ├── BOM.xlsx
    └── render/                      # Modelo 3D del PCB
        ├── Boost_Converter_3D.png
        └── Boost_Converter_3D_2.png
```

---

## Autoría

- **Luis Alberto Restrepo Bedoya** — líder de proyecto; aplicación, normatividad, control digital y firmware.
- **Brayan** — etapa de potencia, dimensionamiento y modelado.

**Docente:** Juan Pablo Villegas Ceballos
Institución Universitaria ITM · Facultad de Ingenierías · Departamento de Electrónica y Telecomunicaciones · Medellín, 2026

## Licencia

La documentación y los análisis propios de este repositorio se publican bajo [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](LICENSE). El diseño del PCB (esquemático, plano, BOM y modelo 3D) es material suministrado por el curso de Electrónica de Potencia del ITM y conserva la autoría de sus creadores.
