# Interacción entre servicios
El progrma se divide en frontend, backend y tres funciones separadas en cloud functions, estas son el sistema de reserva, recomendación y feedback. Las tres funciones principales no interacionan entre si, sino que son accedidas a través del backend. El backend es el encargado de hacer las solicitudes al resto de funciones, interpretar respuestas y errores y enviar los resultados al frontend para ser desplegados al usuario.

![Blank diagram](https://github.com/Yorbre25/P2SOA_MY_RESTaurant/assets/62673860/2be1fca8-d87d-434b-ba4d-5ef672eeab8e)

## Protocolos y estándares
Para la comunicación entre los componentes del sistema se utilizo el protocolo HTTP, todas las solicitudes fueron asíncronas y los únicos métodos utilizados fueron GET y POST. Además, se utiliza el mecanismo CORS para permitir el acceso a recursos de otro dominio de manera segura.