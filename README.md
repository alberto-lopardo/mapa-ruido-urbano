# Mapa de ruido ambiental urbano: propagación ISO 9613-2

> **Aviso:** proyecto de portafolio con escenario **100 % sintético** (trama urbana, fuentes y coordenadas de ejemplo). No representa un lugar, cliente ni medición reales.

![Isófonas](mapa_ruido_fig1_isofonas.png)

## Resumen
Mapa de ruido de un escenario urbano con **una fuente vial (línea)** y **una fuente industrial (puntual)**, calculado con el método de propagación de **ISO 9613-2**. Entrega isófonas (líneas y polígonos), zonas de excedencia frente a un límite de referencia y un ráster de Leq.

## Escenario modelado
| Elemento | Dato (según `fuentes_acusticas.geojson`) |
|---|---|
| Carretera principal | Fuente lineal, Lw' = 88 dB/m, altura de emisión 0,5 m |
| Foco industrial | Fuente puntual, Lw = 115 dB, altura de emisión 5 m |
| Edificios | `edificios.geojson` ([COMPLETAR: nº de edificios y alturas; si actúan como apantallamiento o solo como receptores]) |

## Método
Propagación según ISO 9613-2 con: [COMPLETAR: divergencia geométrica, absorción atmosférica (temperatura/humedad), efecto del suelo (factor G), apantallamiento, ponderación A / bandas de octava usadas].
- Resolución de la malla de receptores: [COMPLETAR: p. ej. X m]
- Altura del receptor: [COMPLETAR: p. ej. 4 m]
- Condiciones meteorológicas: ISO 9613-2 asume propagación favorable (a sotavento). [Confirmar si aplicaste el término Cmet]
- Límite usado para la zona de excedencia: [COMPLETAR valor, período y **fuente normativa**]. Es solo de ejemplo si no corresponde a una ordenanza real.

## Archivos
| Archivo | Contenido |
|---|---|
| `mapa_ruido_Leq.tif` | Ráster de Leq (dBA) |
| `isofonas_lineas.geojson` / `isofonas_poligonos.geojson` | Curvas y áreas de igual nivel |
| `zonas_excedencia.geojson` | Áreas que superan el límite de referencia |
| `edificios.geojson`, `fuentes_acusticas.geojson` | Datos de entrada |
| `mapa_ruido.geolibre.json` | Proyecto de visualización |
| `mapa_ruido_fig1_isofonas.png`, `mapa_ruido_fig2_analisis.png` | Figuras |
| `[COMPLETAR: mapa_ruido.py]` | **Script que genera todo lo anterior** (súbelo: es lo que prueba que el trabajo es tuyo) |

## Cómo reproducirlo
```bash
git clone https://github.com/alberto-lopardo/mapa-ruido-urbano.git
cd mapa-ruido-urbano
pip install [COMPLETAR: numpy shapely geopandas rasterio matplotlib ...]
python [COMPLETAR: mapa_ruido.py]
```

## Limitaciones
- Escenario simplificado, sin validación con mediciones.
- ISO 9613-2 estima niveles de largo plazo en condiciones favorables; no sustituye un modelo con tráfico real ni mediciones de contraste.
- [COMPLETAR: otras suposiciones, p. ej. terreno plano, sin reflexiones múltiples].

## Normas de referencia
- ISO 9613-2: Atenuación del sonido durante la propagación en exteriores, Parte 2 (método general de cálculo).
- ISO 1996-1/-2: Descripción, medición y evaluación del ruido ambiental.

## Autor
Alberto Lopardo · Especialista en Acústica y Análisis de Señales · [LinkedIn](https://www.linkedin.com/in/alberto-lopardo-acustica)
