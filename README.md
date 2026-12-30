# PK Buscador Web

Versión web/PWA de **PK Buscador: Localiza la Emergencia**, pensada para
compañeros con iPhone y para abrirse directa en Safari, sin intermediarios.

- PK de carretera con las dos calzadas y su sentido.
- PK ferroviarios diferenciados.
- Nomenclátor comunidad → provincia → municipio, con desplegable de
  lugares de la localidad (IECA en Andalucía, NGBE del IGN en el resto)
  y búsqueda de referencias con CartoCiudad.
- Búsqueda por coordenadas en la pestaña Nomenclátor: latitud/longitud
  (punto o coma decimal), UTM huso 30 y grados/minutos/segundos, con
  mapa, ficha y PK cercanos de carretera y ferrocarril.
- Búsqueda inversa por GPS: PK más cercanos de carretera y ferrocarril.
- Mapa IGN/CNIG (Vías y Satélite) y «Cómo llegar» en Apple Maps,
  Google Maps y Waze.
- Botón de descarga de la app Android solo en Android.
- Instalable en pantalla de inicio (manifest + service worker). La base
  de 222.945 PK se guarda en caché tras la primera visita; el mapa y el
  nomenclátor necesitan conexión. En iOS no es posible el offline total
  de la app Android.

App Android (offline total): https://github.com/TES-JA-NAVARRO/PK-Buscador/releases/latest

Desarrollo conjunto de TES JA NAVARRO SABORIDO & MUSE.
Uso personal gratuito; uso comercial solo con autorización del autor.
Datos: IGN/CNIG CC BY 4.0 e IECA.

Contador de visitas sin cookies (hits.sh): https://hits.sh/tes-ja-navarro.github.io/PK-Buscador-Web/


Aviso legal, descargo de responsabilidad y privacidad: `legal.html`. Contacto: pkbuscador@gmail.com.
