# ARP en escena

Guía interactiva de **ARP**: dos role plays y un homenaje a su autor, Rafael San José Tovar.

**Ver la página:** https://g3a.github.io/arp-en-escena/

> **No es documentación oficial.** Este material lo escribió un lector del código de ARP, no su autor.
> Para la fuente original, consulta los repositorios de [Alxarafe](https://github.com/alxarafe).

## Qué contiene

La página tiene un selector arriba con tres entradas:

| Entrada | De qué trata |
|---|---|
| **Obra 1 · Un requisito de negocio (front + back)** | Una semana de trabajo con un requisito real de negocio: permisos por zona de venta. Cada escena muestra quién hace qué, la herramienta que usa, el código que escribe y las decisiones explícitas e implícitas. |
| **Obra 2 · La arquitectura en C4** | Un arquitecto explica el sistema de afuera hacia adentro, con diagramas C4: contexto, contenedores, especificación YAML, motor, políticas, pantallas, seguridad, despliegue, escalamiento y mantenibilidad. |
| **Blog · Homenaje al autor** | Por qué tiene sentido sacar las reglas de datos del código y de la base de datos, y cómo se viviría una semana con ARP, paso a paso. |

## Qué es verificado y qué es ilustrativo

- **Verificado en los repositorios:** nombres de clases, rutas de archivos, líneas de código citadas, códigos de error del motor, esquemas YAML, versiones y limitaciones actuales.
- **Ilustrativo:** el caso de negocio (VEN-230 y las demás tarjetas), las cifras, las herramientas de trabajo del equipo y los diffs propuestos. Cada pieza ilustrativa está marcada en la página.
- **Homenaje:** las razones que se atribuyen al autor son una interpretación de su código y su documentación, no palabras suyas.

## Repositorios analizados

- [alxarafe/arp-php](https://github.com/alxarafe/arp-php)
- [alxarafe/arp-java](https://github.com/alxarafe/arp-java)
- [alxarafe/angular-ui-runtime](https://github.com/alxarafe/angular-ui-runtime)

Autor: Rafael San José Tovar · [LinkedIn](https://www.linkedin.com/in/rsanjose/) · [GitHub](https://github.com/rsanjoseo)

## Verlo en local

Es un único archivo HTML sin dependencias de compilación. Ábrelo directamente en el navegador:

```bash
git clone https://github.com/G3A/arp-en-escena.git
cd arp-en-escena
# abre index.html en tu navegador
```

Las fuentes tipográficas se cargan desde Google Fonts; sin conexión, la página usa las fuentes del sistema.
