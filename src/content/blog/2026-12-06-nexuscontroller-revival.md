---
title: "nexusController revivido: por qué el input vive en el host y no en la VM"
description: "Passthrough USB en una VM de gaming no escala: un mando vale, dos molestan, tres ya no. Cómo nexusController ha vuelto para poner los mandos en el host y repartirlos por WebSocket, en conversación."
pubDate: "2026-12-06"
tags: ["nexuscontroller", "gamedev", "hardware"]
draft: false
---

# nexusController revivido: por qué el input vive en el host y no en la VM

En una VM de gaming con passthrough USB, un mando se apaña, dos empiezan a molestar y tres ya no hay manera. Esta semana he devuelto a la vida nexusController, el daemon de input que llevaba meses aparcado, con una topología distinta: los mandos viven en el host y quien los consume se conecta por WebSocket. Por qué lo he revivido, qué ha cambiado en el repo y qué queda por delante, en conversación.

## **El repo llevaba meses parado y el 2 de diciembre caen dos PRs mergeadas y un issue nuevo sobre el viewer. ¿Qué ha pasado esta semana para devolverle la vida a nexusController?**

En mi casa se corre un cluster de Proxmox. Y en ese cluster hay una máquina de gaming. Tras concienzudos experimentos con el passthrough USB, he llegado a determinar que nunca tendré una estabilidad plug and play.

Y entonces me acordé de nexus. Empecé a reflexionar que su sistema, si puede encararse con la gestión nativa de mandos de Windows, podría ser una solución. Los mandos corren en el host de Proxmox, sólidos ante cambios de ID, desconexiones, hipos. Y la máquina virtual accede a ese servicio web.

Así que... hubo que darle trabajo a ese port a Rust abandonado.

## **Vale, pero ¿qué pasó exactamente con el passthrough en esos experimentos? ¿Cuál fue el que colmó el vaso?**

Un mando, con sus quirks de conexión y reconexión. Vale.

Dos mandos, con sus quirks de conexión y reconexión. Empieza a ser molesto.

Tres. No no.

## **¿Por qué una capa intermedia de input en vez de leer el mando directamente donde se usa?**

El ejemplo de la VM que te acabo de dar es la prueba viviente de por qué. O el control de robots, cámaras.

## **El readme advierte de una regresión: el rewrite en Rust perdió el «Scientific Mapper» de la versión Python y, sin él, el daemon exige mandos estándar con sticks sanos. Esta semana el mapper ha vuelto al repo. ¿Qué se perdía exactamente sin él y qué cambia ahora que está de vuelta?**

Pues esto permite calibrar y crear perfiles de mandos para el sistema, que además se autodescubren en el inicio de la aplicación. Cosa que viene muy bien para la increíble falta de estándares en cómo se comunican los mandos.

## **En la PR #16 se documenta un caso curioso: un mando que reporta cada gatillo por dos canales, uno de ellos invisible para gilrs, y el wizard de calibración colgado esperando un eje que nunca llega. ¿Cómo se apaña un daemon de input con hardware que no está en ninguna base de datos?**

Es algo que hasta los fabricantes saben y programan en hardware. Sabían que existen esas dos posibilidades (eje y botón) y pusieron las dos de una manera muy compatible y abierta, pero también poco ortodoxa. En el caso de uso de nexus, si los gatillos no son reconocidos formalmente como eje, se busca la interrupción. He detectado que ambos métodos existen en muchos, muchos mandos y fue hace poco cuando vi ambos juntos.

## **Con el canal digital solo hay 0 o 1: ¿pierdes el recorrido analógico del gatillo, o en tu caso de uso da igual?**

Desgraciadamente, como otras características como la vibración, se pierde. Realmente me queda por explorar si puedo registrar esos ejes (unknown para gilrs, pero visibles en los eventos crudos) y características, o si hay limitaciones inamovibles que me obligarían a bajar al nivel de gilrs.

## **La PR #17 saca el remapeo del código a un JSON externo (`controller_config.json` / `NEXUS_CONFIG`). ¿Qué compra eso frente a tener el mapeo hardcodeado?**

Flexibilidad y configuraciones individuales.

## **De acuerdo, pero ¿por qué un fallo de configuración debe matar el proceso en vez de avisar y arrancar en modo directo?**

Porque el caso de uso principal de nexus es abstraer todos esos quirks antes mencionados. Un mando oficial de PS/Xbox tiene que mapear igual que uno chino.

## **El issue #18 habla de un viewer atado a localhost, que hoy necesita servidor local y parchear la IP a mano, y descarta alojarlo en GitHub Pages. ¿Por qué un viewer alojado no puede funcionar y qué tiene que tener el archivo para ser portátil de verdad?**

Pages no permite conexiones WS. Y me niego a que nexus monte un servidor para servir esa clase de diagnóstico básico.

Así que la mejor opción es un viewer descargable con un selector de IP para que se pruebe en los clientes directamente.

## **El proof of concept del repo es el ejemplo de Cybermaze, que ya tiene repo propio. ¿Qué consume nexusController hoy más allá del ejemplo?**

De momento nada. Pero el motivo del revival es precisamente un pequeño pegamento de Windows para conectar nexus con ViGEmBus y sortear los problemas de conexión de los mandos.

## **La roadmap deja la Fase 3 pendiente: bit-packing, broadcast serie para microcontroladores (ESP-NOW) y registro multi-mando. Cuando cierre la Fase 2 del Smart Driver, ¿hacia dónde tira nexus?**

La idea es que nexus pueda ser los cimientos de cualquier estación de control genérica, extensible y configurable. Pretende reducir la barrera de entrada económica y reducir la dependencia de ecosistemas cerrados en ámbitos como el RC, drones o controles de flota.

## **¿Qué le falta hoy a nexus para ser esos cimientos?**

Aún queda introducir muchos protocolos de comunicación. El desarrollo WebSocket es la vertical que ha demostrado el concepto, pero nexus se extiende mucho más allá de los casos de uso con WebSocket.

**La historia en el repo:** [nexusController](https://github.com/DavidGCalles/nexusController) · [issue #18: viewer standalone con selector visual de IP](https://github.com/DavidGCalles/nexusController/issues/18) · [PR #16: Scientific Mapper portado a Rust](https://github.com/DavidGCalles/nexusController/pull/16) · [PR #17: configuración data-driven](https://github.com/DavidGCalles/nexusController/pull/17).