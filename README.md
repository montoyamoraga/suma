# suma

## About

suma is an open source hardware Eurorack mixer module by [piruetas](https://piruetas.xyz), part of popusintes. It sums three inputs, each with its own potentiometer, into one output, using a TL072 dual op amp (rev-a also had an inverted output, removed in rev-b). The board is made in KiCad 10 with its own local symbol, footprint and 3D model libraries, included in each revision's `bibliotecas/` folder, and the panel is made in OpenSCAD with the shared modules from [popusintes-cajas-paneles](https://github.com/piruetasxyz/popusintes-cajas-paneles), included as a git submodule in `terceros/`. Hardware is licensed under CERN-OHL-P-2.0, and the panel and documentation under CC-BY-SA-4.0 (see [LICENSE.md](./LICENSE.md)). Documentation, schematic, board render and bill of materials (in Spanish): <https://piruetas.xyz/suma/>.

## Acerca de

Mezclador eurorack de [piruetas](https://piruetas.xyz), parte de popusintes, hecho en KiCad y publicado como hardware de código abierto.

Documentación, esquemático, placa y Bill of materials: <https://piruetas.xyz/suma/>.

## Características

- 3 entradas (jacks de 3.5 mm), cada una con su potenciómetro.
- 1 salida: la suma de las entradas (rev-a tenía además una salida con la suma invertida, que rev-b ya no lleva).
- Amplificador operacional dual TL072.
- Alimentación por header Eurorack de 10 pines (2x05), ±12V, con diodos Schottky de protección contra polaridad inversa.
- Placa de 25 × 100 mm, 2 capas.

## Revisiones

- `v0.1 rev-b`: fabricada y probada en noviembre 2026. Corrige las huellas de los diodos y de los potenciómetros (en sentido horario sube el volumen), quita la salida invertida (J6 y R8), tiene la placa ruteada de nuevo y agrega el panel.
- `v0.1 rev-a`: fabricada en octubre 2026 en JLCPCB. No funciona tal como viene armada (ver errores abajo).

### Errores conocidos de rev-a

El esquemático está bien; los errores están en las huellas.

- **Diodos D1 y D2 montados al revés.** El símbolo tiene el cátodo (K) en el pin 1, pero la serigrafía de la huella `SOD-123FL_L2.8-W1.8-LS3.7-R-RD` marca el cátodo en el pad 2, y JLCPCB los montó siguiendo la serigrafía. Los diodos quedan en inverso, el TL072 solo recibe la corriente de fuga de los Schottky y los rieles caen a unos ±1.5 V en vez de ±11.7 V. Resultado: la salida sale muy baja (~1 Vpp en vez de 5 Vpp) y deformada.
- **Potenciómetros al revés.** La huella `POT_TH_Alps_RK09K_Single_Vertical` tiene los pads 1 y 3 intercambiados respecto a la huella estándar de KiCad. Girando en sentido horario el cursor va hacia GND (silencio), y en antihorario hacia la entrada (volumen máximo).

Para comprobarlo en una placa: con el módulo alimentado, medir el pin 8 y el pin 4 de U1 (o C1 y C2) respecto a GND. Si da ~±1-2 V en vez de ~±11.7 V, los diodos están al revés.

Arreglo de las placas rev-a ya armadas:

- Desoldar D1 y D2 y soldarlos girados 180°. Para probar rápido, también se pueden puentear con un cable (se pierde la protección contra polaridad inversa).
- Los potenciómetros no tienen arreglo limpio: esas placas funcionan al revés (antihorario = más volumen).

### Simulación

rev-a y rev-b se pueden simular en KiCad (Inspeccionar → Simulador → Ejecutar). Los modelos están en el submódulo [popusintes-spice](https://github.com/piruetasxyz/popusintes-spice), compartido entre los módulos de popusintes: el TL072 y el 1N5817W (modelos propios, escritos a partir de sus hojas de datos; cada archivo explica de dónde sale cada parámetro), y modelos de los conectores para no agregar fuentes al esquemático. J4 se comporta como una fuente de ±12 V, J1-J3 como osciladores senoidales (J1: 5 Vpp a 220 Hz; J2 y J3 en 0 V; se cambian con `amplitud` y `frecuencia` en Sim.Params) y las salidas (J5 y J6 en rev-a, solo J5 en rev-b) como la entrada de 100k de otro módulo. La posición de cada potenciómetro se cambia con `pos` en Sim.Params (1 = horario completo, según el esquemático).

La simulación muestra el circuito tal como está en el esquemático (que funciona: 4.95 Vpp con el potenciómetro al máximo). Para reproducir cómo quedó armada rev-a, cambiar Sim.Pins de D1 y D2 a `1=A 2=K` e invertir `pos` en los potenciómetros.

El PCB de rev-a no se actualizó con los campos de simulación, para que siga siendo igual a lo fabricado. Por eso el DRC con paridad de esquemático muestra 12 avisos de campos `Sim.*` faltantes, que no afectan al circuito.

### Cambios en rev-b

En [hardware/suma-v-0-rev-b](./hardware/suma-v-0-rev-b):

- Biblioteca propia `popusintes` ([bibliotecas/popusintes.pretty](./hardware/suma-v-0-rev-b/bibliotecas/popusintes.pretty) y [bibliotecas/popusintes.3dshapes](./hardware/suma-v-0-rev-b/bibliotecas/popusintes.3dshapes)), autocontenida con sus modelos 3D, con dos huellas corregidas:
  - `Diodo_SOD-123FL`: mismos pads que la huella de EasyEDA de rev-a, con los pads 1 y 2 intercambiados para que el pad 1 (cátodo, K) quede del lado de la barra de la serigrafía. Así la serigrafía, los números de pad y la huella de JLCPCB coinciden, y la rotación en el CPL sigue en 0.
  - `Potenciometro_Alpha_RD901F_Vertical`: misma geometría que la huella BYOM (que calza bien con los potenciómetros), con los pads 1 y 3 intercambiados: visto de frente con las patas hacia abajo, pad 1 = pata izquierda (antihorario), pad 3 = pata derecha (horario).
- Sin salida invertida: se quitaron J6 y R8.
- Placa ruteada de nuevo: DRC sin errores, sin conexiones pendientes y sin diferencias con el esquemático.
- Todo renombrado de rev-a a rev-b, incluida la carpeta de los gerbers ([hardware/suma-v-0-rev-b-fab](./hardware/suma-v-0-rev-b-fab)), para no pisar los archivos de rev-a.
- Panel en [panel/suma-v-0-rev-b](./panel/suma-v-0-rev-b), con los agujeros de los potenciómetros y jacks en las mismas posiciones que la placa.
- Simulada antes de fabricar (ngspice, 2026-11-11, con el netlist exportado del esquemático): rieles en ±11.84 V, consumo de 2.6 mA por riel; con J1 a 5 Vpp la salida da 4.95 Vpp con RV1 al máximo, 1.98 Vpp a la mitad y 0 V al mínimo; con las tres entradas a 5 Vpp, 13.6 Vpp sin recortar; con las tres a 10 Vpp recorta en ±10.1 V, como es de esperar del TL072 con ±12 V. Con D1 y D2 invertidos se reproduce la falla de rev-a (rieles en ±1.5 V, 0.59 Vpp de salida).
- Simulada de nuevo en diciembre 2026, con los modelos propios del TL072 y del 1N5817W que reemplazaron a los anteriores: rieles en ±11.80 V, consumo de 2.7 mA por riel; 4.95 Vpp, 1.98 Vpp y 0 V con RV1 al máximo, a la mitad y al mínimo; 13.6 Vpp con las tres entradas a 5 Vpp; recorte en ±10.3 V con las tres a 10 Vpp. Con D1 y D2 invertidos los rieles caen a ±1.4 V, como en la placa medida, pero la salida da 0.25 Vpp en vez del ~1 Vpp medido: bajo ±2.25 V el TL072 está fuera de su rango de operación y la hoja de datos no dice cómo se comporta, así que el modelo de ese tramo está calibrado con la medición de los rieles y no reproduce la salida.
- BOM y CPL generados con [pcba-jlcpcb](https://github.com/piruetasxyz/pcba-jlcpcb), corriendo `generar_pcba.py --output ../suma-v-0-rev-b-pcba/suma-v-0-rev-b` desde `hardware/suma-v-0-rev-b`.

### Pendiente para una próxima revisión

- [ ] Opcional: acercar C2 al pin 4 de U1 (−12 V); hoy está a unos 10 mm.

## Estructura del repositorio

- [hardware/suma-v-0-rev-b](./hardware/suma-v-0-rev-b): proyecto de KiCad (esquemático y placa) de la revisión actual, los archivos fuente del diseño. Sus [bibliotecas](./hardware/suma-v-0-rev-b/bibliotecas) incluyen símbolos, huellas y modelos 3D, la biblioteca propia `popusintes` con las huellas corregidas del diodo y del potenciómetro. Van en el repositorio para que el proyecto de KiCad se abra sin instalar bibliotecas adicionales.
- [hardware/suma-v-0-rev-b-fab](./hardware/suma-v-0-rev-b-fab): gerbers y archivos de taladrado para fabricar la placa de la revisión actual.
- [hardware/suma-v-0-rev-b-pcba](./hardware/suma-v-0-rev-b-pcba): lista de componentes y archivo de posiciones para armado en JLCPCB de la revisión actual.
- [hardware/suma-v-0-rev-a](./hardware/suma-v-0-rev-a), [hardware/suma-v-0-rev-a-fab](./hardware/suma-v-0-rev-a-fab) y [hardware/suma-v-0-rev-a-pcba](./hardware/suma-v-0-rev-a-pcba): revisión anterior, con los diodos y los potenciómetros al revés.
- [panel/suma-v-0-rev-b](./panel/suma-v-0-rev-b): archivos fuente de OpenSCAD del panel, con los agujeros de los potenciómetros y jacks de la placa rev-b. Se abre [suma.scad](./panel/suma-v-0-rev-b/suma.scad); la versión grabada en el panel está en [versiones.scad](./panel/suma-v-0-rev-b/versiones.scad).
- [terceros/popusintes-cajas-paneles](https://github.com/piruetasxyz/popusintes-cajas-paneles): submódulo de git con las constantes eurorack y las funciones y módulos de OpenSCAD compartidos entre las cajas y paneles de popusintes. Para clonar el repositorio con el submódulo: `git clone --recursive https://github.com/piruetasxyz/suma.git`, o `git submodule update --init` si ya estaba clonado.
- [terceros/popusintes-spice](https://github.com/piruetasxyz/popusintes-spice): submódulo de git con los modelos SPICE compartidos entre los módulos de popusintes, que usan los campos `Sim.Library` del esquemático (con la ruta `../../terceros/popusintes-spice/`). Se clona junto con el otro submódulo.
- [docs](./docs): documentación, publicada en <https://piruetas.xyz/suma/>. Las capturas del esquemático y de la placa, y la tabla de Bill of materials, las genera [kicad-retrata](https://github.com/piruetasxyz/kicad-retrata) en cada push (ver [kicad-retrata.yml](./kicad-retrata.yml)).
- [LICENSES](./LICENSES): textos completos de las licencias.

## Fabricación

Como es hardware de código abierto, los archivos fuente de KiCad, los archivos de fabricación de [hardware/suma-v-0-rev-b-fab](./hardware/suma-v-0-rev-b-fab), los de armado de [hardware/suma-v-0-rev-b-pcba](./hardware/suma-v-0-rev-b-pcba) y la [Bill of materials](https://piruetas.xyz/suma/#bill-of-materials-v01-rev-b) están publicados para que cualquiera pueda estudiar, modificar y fabricar el diseño. piruetas no da soporte para unidades fabricadas o armadas por terceros.

## Créditos

- Aarón Montoya-Moraga: investigación, esquemático, PCB, fabricación y documentación.

### Modelos y huellas de terceros

- Huella `Jack_3.5mm_QingPu_WQP-PJ398SM_Vertical` y modelo 3D `PJ398SM.step` del jack de 3.5 mm: de [clacktronics/AudioJacks](https://github.com/clacktronics/AudioJacks), (c) 2021 Barwise, licencia [MIT](./LICENSES/MIT.txt). La huella está convertida al formato nuevo de KiCad; el modelo 3D está sin cambios.
- Modelo 3D `ALPHA-RD901F-40.step` del potenciómetro, con su fuente de FreeCAD `ALPHA-RD901F-40.fcstd`: de [dhaillant/kicad-3dmodels](https://github.com/dhaillant/kicad-3dmodels) (commit `e87a021`), (c) 2018 David Haillant, licencia [GPL-3.0](./LICENSES/GPL-3.0-only.txt). Sin cambios. Solo se usa para la vista 3D y los renders: no afecta los archivos de fabricación ni la licencia de la placa.
- Huella del potenciómetro (`POT_TH_Alps_RK09K_Single_Vertical` en rev-a, `Potenciometro_Alpha_RD901F_Vertical` en rev-b): basada en `Potentiometer_Alps_RK09K_Single_Vertical` de la [biblioteca de huellas de KiCad](https://gitlab.com/kicad/libraries/kicad-footprints) 5/6, rotada 90° y con pads de 2 mm; en rev-b además con los pads 1 y 3 intercambiados. Licencia [CC-BY-SA-4.0](./LICENSES/CC-BY-SA-4.0.txt) con la [excepción de la biblioteca de KiCad](./LICENSES/LicenseRef-KiCad-library-exception.txt), que deja usar la huella en diseños sin que el diseño quede bajo CC-BY-SA.
- Símbolos de la biblioteca local (`suma-v-0-rev-a.kicad_sym`, `suma-v-0-rev-b.kicad_sym`): TL072, AudioJack2_SwitchT, Conn_02x05_Odd_Even, C, D_Schottky, R, R_Potentiometer y los de alimentación, de la [biblioteca de símbolos de KiCad](https://gitlab.com/kicad/libraries/kicad-symbols), sin cambios. Misma licencia que la huella del potenciómetro.
- Header de alimentación `IDC-Header_2x05_P2.54mm_Vertical`: huella de la [biblioteca de huellas de KiCad](https://gitlab.com/kicad/libraries/kicad-footprints) con los pads agrandados a 2.3 × 2 mm, y su modelo 3D de la [biblioteca de modelos 3D de KiCad](https://gitlab.com/kicad/libraries/kicad-packages3D), sin cambios. Misma licencia que la huella del potenciómetro.
- Modelos 3D de los componentes SMD (`C_0805_2012Metric`, `R_0805_2012Metric`, `SOIC-8_3.9x4.9mm_P1.27mm` y `D_SOD-123F`): de la [biblioteca de modelos 3D de KiCad](https://gitlab.com/kicad/libraries/kicad-packages3D), sin cambios. Reemplazan a los modelos de EasyEDA/LCSC, que no tienen licencia abierta; solo se usan para la vista 3D y los renders, y los archivos de fabricación quedan iguales. Misma licencia que la huella del potenciómetro.
- Huellas de los componentes SMD (`C0805`, `R0805`, `SOIC-8_L4.9-W3.9-P1.27-LS6.0-BL` y `SOD-123FL_L2.8-W1.8-LS3.7-R-RD` en rev-a; `C0805`, `R0805`, `SOIC-8_L4.9-W3.9-P1.27-LS6.0-BL` y `Diodo_SOD-123FL` en rev-b): no son de terceros. Las placas se fabricaron con huellas de la biblioteca de EasyEDA/LCSC, que no tiene licencia abierta, y en diciembre 2026 se dibujaron de nuevo como huellas propias: los pads tienen las mismas posiciones y tamaños (son las medidas funcionales del encapsulado), y la serigrafía, la capa Fab y el courtyard son nuevos. Cobre, pasta, máscara, taladros y CPL siguen idénticos a lo fabricado; solo la serigrafía de los archivos fuente ya no es igual a la de los gerbers de `suma-v-0-rev-a-fab` y `suma-v-0-rev-b-fab`, que se dejaron como se fabricaron. Los nombres de las huellas se mantuvieron para no cambiar el esquemático. Licencia CERN-OHL-P-2.0, como el resto del hardware.

## Licencia

suma es (c) 2026 piruetas SpA / Aarón Montoya-Moraga.

- Hardware (`hardware/`): [CERN-OHL-P-2.0](./LICENSES/CERN-OHL-P-2.0.txt).
- Panel (`panel/`): [CC-BY-SA-4.0](./LICENSES/CC-BY-SA-4.0.txt).
- Documentación (`docs/`): [CC-BY-SA-4.0](./LICENSES/CC-BY-SA-4.0.txt).
- Biblioteca compartida (`terceros/popusintes-cajas-paneles`): submódulo con su propia licencia, MIT.
- Modelos SPICE (`terceros/popusintes-spice`): submódulo con su propia licencia, CERN-OHL-P-2.0.
- El nombre, logo y marca de piruetas no están cubiertos por estas licencias: ver [LicenseRef-piruetas-branding](./LICENSES/LicenseRef-piruetas-branding.txt).

Ver [LICENSE.md](./LICENSE.md) para los detalles. El repositorio sigue la especificación [REUSE](https://reuse.software/).
