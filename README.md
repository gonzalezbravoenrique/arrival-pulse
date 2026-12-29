# Arrival Pulse

**Cada vuelo suma.** Un observatorio educativo del impacto turístico estimado a partir de las llegadas aéreas.

[![Ver observatorio](https://img.shields.io/badge/OBSERVATORIO-ARRIVALPULSE.OBSERVER-FF6900?style=for-the-badge)](https://arrivalpulse.observer/) [![Proyecto educativo](https://img.shields.io/badge/PROYECTO-EDUCATIVO%20%C2%B7%20NO%20COMERCIAL-263746?style=for-the-badge)](#acerca-del-proyecto) [![Primer aeropuerto](https://img.shields.io/badge/MVP-AGP%20%C2%B7%20M%C3%81LAGA-263746?style=for-the-badge)](#qué-muestra-el-observatorio)

![Portada de Arrival Pulse, Cada vuelo suma](assets/arrival-pulse-share.jpg)

*Imagen de terminal ilustrativa, no corresponde a una vista en directo de Málaga.*

**[Explorar Arrival Pulse →](https://arrivalpulse.observer/)**

> [!IMPORTANT]
> Arrival Pulse ofrece estimaciones económicas, no ingresos comprobados ni estadísticas oficiales de ocupación de vuelos. La cobertura de las llegadas puede ser parcial.

## La idea

Cuando un avión aterriza, sus pasajeros pueden generar actividad económica durante su estancia en el destino. Arrival Pulse explora cómo convertir datos de aviación y estadísticas públicas de turismo en una aproximación visual y comprensible de esa actividad.

El primer aeropuerto del proyecto es **Málaga–Costa del Sol (AGP)**. El diseño conceptual permite incorporar otros aeropuertos en el futuro, siempre con fuentes, parámetros locales y derechos de uso adecuados.

## Qué muestra el observatorio

| Indicador | Qué representa |
|:--|:--|
| ✈️ Vuelos aterrizados | Llegadas de pasajeros confirmadas dentro de los datos disponibles. |
| 👥 Pasajeros estimados | Capacidad del avión y ocupación de referencia; no manifiestos reales. |
| 🧳 Turistas estimados | Aproximación basada en la proporción de pasajeros no residentes. |
| 💶 Ingresos turísticos estimados | Gasto asociado a la estancia completa de esa cohorte, no al momento del aterrizaje. |
| 📅 Histórico | Consulta por fecha de las estimaciones disponibles, con detalle temporal cuando procede. |

La interfaz combina un contador inspirado en los paneles de aeropuerto, indicadores relacionados entre sí, un listado de llegadas disponibles y enlaces al número comercial de vuelo en Flightradar24. El objetivo es que cada persona pueda entender el cálculo y sus fuentes, sin presentar una estimación como un hecho observado.

## Metodología: del vuelo a la estimación

![Infografía conceptual de Arrival Pulse: llegadas confirmadas, pasajeros estimados, turistas estimados y gasto durante la estancia](assets/arrival-pulse.png)

| Paso | Operación | Parámetro de referencia |
|:--|:--|:--|
| 01 · Capacidad | Plazas del avión según tipo y, si está disponible, configuración de la compañía. | Fuentes de fabricantes y operadores |
| 02 · Pasajeros | Plazas × factor de ocupación | **86,9 %** · IATA, mercado europeo, octubre de 2026 |
| 03 · Turismo | Pasajeros estimados × proporción de no residentes | **81 %** · Aena, perfil de pasajeros de salida de AGP, 2025 |
| 04 · Estancia | Gasto diario por turista × estancia media | **97,20 € × 7,4 días = 719,28 €** · IECA, Málaga, tercer trimestre de 2026 |
| 05 · Impacto | Turistas estimados × gasto medio por estancia | Estimación económica propia |

Si la configuración de plazas no está disponible, el modelo puede recurrir a una referencia histórica del aeropuerto e identificar esa aproximación. La residencia fuera de Málaga es una variable aproximada: no todos los no residentes son turistas ni todos gastan lo mismo. Los parámetros corresponden a periodos y poblaciones diferentes y no deben interpretarse como una medición individual.

### Un ejemplo ilustrativo, paso a paso

| | Cálculo | Resultado redondeado |
|:--|:--|--:|
| Capacidad hipotética | 189 plazas | 189 |
| Pasajeros | 189 × 86,9 % | **164** |
| Turistas | 164 × 81 % | **133** |
| Gasto durante la estancia | 133 × 719,28 € | **95.664,24 €** |

Este ejemplo emplea redondeos intermedios para explicar el método; **no corresponde a un vuelo observado**. El cálculo automatizado puede mantener mayor precisión intermedia y producir un importe ligeramente diferente.

## Fuentes y trazabilidad

| Fuente pública | Papel en el modelo |
|:--|:--|
| [Flightradar24 · Llegadas AGP](https://www.flightradar24.com/airport/AGP/arrivals) | Referencia de las llegadas y contextualización de vuelos. |
| [IATA · Air Passenger Demand Falls 0.3% in October (30/11/2026)](https://www.iata.org/en/pressroom/2026-releases/11-30-air-passenger-falls-october) | Factor de ocupación del mercado europeo (86,9 %); aproximación, no dato específico de AGP. |
| [Aena · Málaga–Costa del Sol 2025, perfil de pasajeros (p. 14)](https://www.aena.es/sites/Satellite?blobcol=urldata&blobkey=id&blobtable=MungoBlobs&blobwhere=1576873814491&ssbinary=true#page=14) | Un 19 % residía en Málaga, un 19 % en el resto de España y un 62 % en el extranjero. La muestra corresponde a pasajeros de salida (4.054 viajeros), extrapolada a 2025. |
| [IECA · Boletín de Coyuntura Provincial, Málaga](https://www.juntadeandalucia.es/institutodeestadisticaycartografia/institutodeestadisticaycartografia/boletincoyuntura/boletin.htm?p=29) | Gasto diario y estancia media de turistas en la provincia, 2026-T3. |
| [Airbus · Familia A320](https://www.airbus.com/en/products-services/commercial-aircraft/passenger-aircraft/a320-family), [Boeing · 737NG](https://www.boeing.com/Commercial/737ng), [Ryanair · Flota](https://corporate.ryanair.com/about-us/our-fleet/) | Referencias de capacidad y configuración, cuando son pertinentes. |

### Arquitectura conceptual

La adquisición periódica de información está separada de las visitas al observatorio. Tras validar y normalizar las llegadas disponibles, el modelo calcula los indicadores y prepara las estimaciones que consume la web. La presentación consulta información almacenada; una visita no necesita solicitar directamente datos al proveedor de vuelos.

El histórico conserva estimaciones económicas agregadas según los derechos y condiciones de las fuentes. El detalle de llegada es temporal. No se ofrece una descarga pública de datos originales del proveedor ni se presenta la cobertura parcial como el total del aeropuerto. Véanse las [condiciones de almacenamiento de Flightradar24](https://fr24api.flightradar24.com/docs/storage-rules/) y sus [términos de servicio](https://www.flightradar24.com/terms-of-service).

## Qué no mide

- El número real de personas embarcadas o el gasto individual de cada pasajero.
- Ingresos fiscales, PIB, facturación comprobada de empresas o beneficio neto municipal.
- El gasto de turistas que llegan por carretera, ferrocarril u otros medios.
- El gasto efectivo de un día concreto: la estimación se atribuye a la cohorte que aterriza.
- Cobertura completa, cuando la fuente no permite observar todas las llegadas.

El proyecto no sustituye a las estadísticas oficiales. Su valor es explorar un modelo reproducible de análisis y comunicación visual, manteniendo explícitas las hipótesis y limitaciones.

## Acerca del proyecto

**Arrival Pulse** es un proyecto personal, educativo y no comercial de [Enrique González Bravo](https://egbravo.com/), que combina producto digital, visualización de datos y análisis económico aplicado al turismo.

Este repositorio es exclusivamente documental. No contiene el código de la aplicación, configuración interna, credenciales ni datos de vuelos originales. Es una iniciativa independiente; las marcas y fuentes citadas pertenecen a sus titulares y no implican respaldo al proyecto.

🌐 [Observatorio](https://arrivalpulse.observer/) · [Portfolio del autor](https://egbravo.com/) · [LinkedIn](https://www.linkedin.com/in/enriquegonzalezbravo/)

*Documentación actualizada: 29 de diciembre de 2026.*
