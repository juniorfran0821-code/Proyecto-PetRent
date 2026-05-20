# Nombre del proyecto
PetRent — Alquiler de perros para paseos

# Descripción de la idea
PetRent es una aplicación web que permite a los usuarios poder explorar un catálogo de perros disponibles para alquilar por horas y acompañarlos en paseos. El usuario puede ver la información de cada perro, elegir cuántas horas lo quiere y hacer una reserva desde el navegador.

# Problema que resuelve
Creo que hay muchas personas que les gustaria tener una perro como mascota, y mediante eso se propone esta pagina web que trata de cumplir que esas personas puedan tener un momento con una mascota y tener la experiencia de pasear con un perro, ya que no pueden tener una mascota por restricciones de vivienda, tiempo o responsabilidad. PetRent trata de resolver esto ofreciendo una solución que es disfrutar de la compañía de un perro durante el tiempo que el usuario elija, sin compromisos a largo plazo.

# Público objetivo
Personas adultas que viven en zonas urbanas, amantes de los animales, que quieren compañía en sus caminatas o simplemente pasar un rato agradable con un perro sin necesidad de adoptarlo. También aplica para quienes están considerando tener una mascota y quieren probar la experiencia primero.

# Framework seleccionado
Svelte, Framework de compilación para interfaces web reactivas.

# Tecnologías utilizadas

Svelte
Vite 5
JavaScript (ES Modules)
HTML5
CSS
Node.js (entorno de desarrollo)


# Pasos de instalación o ejecución

# Primero creamos una carpeta donde vamos a crear el proyecto

# Como segundo paso es abrir Visual Studio Code y abrir una Terminal de CMD

# Como tercer paso ejecutamos el comando "cd nombrecarpeta" para ingresar a la carpeta donde vamos a crear el proyecto

cd "nombrecarpeta"

# Como cuarto paso tenemos el comando para crea el proyecto con Vite
npm create vite@latest nombreproyecto -- --template svelte

# Con este comando entramos a la carpeta del proyecto
cd "nombreproyecto"

# Instalamos las dependencias con este comando
npm install

# Vamos a la carpeta del proyecto y en la ruta colocamos cmd y ejecutamos este comando para abrir el proyecto en VSCode
code .

# Ejecutamos este comando para poder ver nuestro proyecto
npm run dev

# Al ejecutar el comando anterior nos va a aparecer este link que debemos copiar y abrir en navegador
Local: http://localhost:5173/

# Estructura básica del proyecto
petrent/
   public/
      inicio.jpg       # Imagen del hero de la portada
      max.jpg
      luna.jpg
      coco.jpg
      bella.jpg
      rocky.jpg
      mia.jpg
   src/
      App.svelte        # Componente principal donde esta toda la lógica y vistas
      main.js           # Punto de entrada, monta App en el DOM
      index.html        # HTML base de la SPA 
      vite.config.js    # Configuración de Vite con plugin de Svelte
   package.json         # Dependencias y scripts

# Integrantes
Jean Pierre Cedeño Intriago - Aplicaciones de Sistemas Web