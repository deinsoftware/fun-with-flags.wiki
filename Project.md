# Descripción del proyecto

El proyecto consiste en crear una utilidad web que permita a los usuarios compartir fácilmente sus eventos en redes sociales, indicando la fecha y hora del evento y escogiendo las diferentes zonas horarias o países, para que la aplicación automáticamente calcule los horarios y fechas para las locaciones seleccionadas. 

Al finalizar la configuración del evento, podrá compartirlo directamente a redes sociales o copiar la información. Todo esto sin la necesidad de que se registre como usuario.

Sin embargo, para los usuarios que se registre, tendrán beneficios adicionales:
- Guardar el evento y obtener un enlace único
- Las personas que visiten el enlace, podrán ver la información de la fecha y hora convertido automáticamente a su locación, inclusive si no hace parte de las seleccionadas en la configuración adicional
- Editar y/o eliminar sus eventos

---
 
# El problema que se quiere solucionar con ejemplos

La conversión de fechas y horas pueden llegar a ser bastante complejas. Cuando necesitas compartir un evento o una transmisión en vivo quieres que las personas de diferente locación a la tuya puedan asistir sin la necesidad de que hagan la conversion manualmente.

Con nuestra aplicación los usuarios pueden configurar un evento con los datos de su país y luego puede proceder a seleccionar una lista de países y zonas horarias que le gustaría incluir al compartir su mensaje en redes sociales. La aplicación le entregara como resultado un template que puede usar como post para compartir su evento de forma rápida y amigable.

```
Título del evento

Una corta descripción del evento o detalles.  
📅 19:22 (GMT-5) 🇨🇴

🔗 https://twitch.tv/evento

2023-08-05
14:22 (GMT-10) 🇨🇰
15:22 (HADT) 🇺🇸
17:22 (PDT) 🇺🇸🇨🇦
19:22 (GMT-5) 🇨🇴🇪🇨
20:22 (GMT-4) 🇨🇱

2023-08-06
02:22 (GMT+2) 🇪🇸
09:22 (GMT+9) 🇯🇵

#tag-evento #programacion #paises
```

---

# El alcance del proyecto: Minimun Viable Product (MVP)

Nuestro proyecto contará con varias etapas que se describen a profundidad en la lista de [Features](https://github.com/deinsoftware/fun-with-flags/wiki/Features) que hemos establecido como ruta de trabajo. Sin embargo, el alcance como MVP debe incluir las siguientes características.

- Pagina web
- Opción para crear y configurar un evento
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

- Figma (mockups/diseño)
- Mongo (Base de Datos)
- Prisma (ORM)
- Next.js (Full stack Framework)
- CSS Vanilla (con PostCSS)