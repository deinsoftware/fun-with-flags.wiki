# Descripción del proyecto

La conversión de fechas y horas pueden llegar a ser bastante complejas. Cuando necesitas compartir un evento o una transmisión en vivo quieres que las personas de diferentes locaciones a la tuya puedan asistir sin la necesidad de que hagan la conversion manualmente.

El proyecto **Fun with Flags** consiste en crear una utilidad web que permita a los usuarios compartir fácilmente sus eventos en redes sociales, indicando la fecha y hora del evento y escogiendo las diferentes zonas horarias o países, para que la aplicación automáticamente calcule los horarios y fechas para las locaciones seleccionadas. 

Al finalizar la configuración del evento, podrá compartirlo facilmente a redes sociales o copiar la información.

Todo ese proceso se puede realizar sin necesidad de registrarse como usuario, sin embargo, quienes deseen crear uno podrán acceder a funcionalidades adicionales como:

- Guardar el evento y obtener un enlace único (slug)

- Las personas que visiten el enlace, podrán ver la información de la fecha y hora convertido automáticamente a su locación, inclusive si no hace parte de las seleccionadas en la configuración inicial

- Editar y/o eliminar sus eventos

---
 
# El problema que se quiere solucionar con ejemplos

Con nuestra aplicación los usuarios pueden configurar un evento con los datos de su país de origen. Luego puede proceder a seleccionar una lista de países y/o zonas horarias que le gustaría incluir al compartir su mensaje en redes sociales. 

La aplicación le entregará como resultado un mensaje predefinido que puede usar como base para compartir su evento de forma rápida y amigable.

```
Lanzamiento de Fun with Flags

La forma mas fácil y rápida para compartir tus eventos con el mundo.  

📅 2023-08-05 19:22 (GMT-5) 🇨🇴

🔗 https://twitch.tv/evento

2023-08-05
14:22 (GMT-10) 🇨🇰
15:22 (HADT) 🇺🇸
17:22 (PDT) 🇺🇸🇨🇦
19:22 (GMT-5) 🇪🇨
20:22 (GMT-4) 🇨🇱

2023-08-06
02:22 (GMT+2) 🇪🇸
09:22 (GMT+9) 🇯🇵

#evento #paises #redes-sociales #banderas
```

---

# El alcance del proyecto: Minimun Viable Product (MVP)

Nuestro proyecto contará con varias etapas que se describen a profundidad en la lista de [Features](https://github.com/deinsoftware/fun-with-flags/wiki/Features) que hemos establecido como ruta de trabajo. Sin embargo, el alcance como MVP debe incluir las siguientes características.

- Pagina web (responsive design)
- Opción para crear y configurar eventos
- Opción para compartir el evento o copiar la información al portapapeles

Bajo esta premisa la persona que use nuestra aplicación podrá simplificar la divulgación de sus eventos sin importar la zona horaria.

---

# Integrantes del proyecto

| Estudiantes  | Discord          | Nivel      |
| ------------ | ---------------- |----------- |
| Eduardo      | @mrredu#xxxx     | Trainee    | 
| Maickol      | @maikcol#2796    | Trainee    | 
| Camilo       | @equiman#0343    | Senior     | 

--- 

# Stack

- Figma (Mockups / Diseño)
- Mongo (Base de Datos)
- Prisma (ORM)
- Next.js (Full stack Framework)
- CSS Vanilla (con PostCSS)
- Backlog / Kanban (Github Projects)
- CI/CD (Github Actions / Vercel)