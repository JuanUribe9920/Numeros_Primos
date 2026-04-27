Verificador de Números Primos Interactivo

Este es un aplicativo web moderno y minimalista diseñado para identificar si un número entero positivo es primo o no. El proyecto destaca por su interfaz reactiva que utiliza animaciones visuales y cambios de estado en el fondo para comunicar el resultado de la validación.

🚀 Funcionalidades

Validación Instantánea: Comprueba si un número es primo con un solo clic o presionando la tecla "Enter".

Interfaz Visual Dinámica: - Estado Neutro: Fondo en escala de grises con figuras vectoriales abstractas.

Modo Celebración (Primo): El fondo se ilumina con degradados vibrantes, la tarjeta rebota y una estrella animada aparece en pantalla.

Modo Denegación (No Primo): El fondo cambia a tonos rojizos y oscuros, la tarjeta tiembla y aparece un vector en forma de "X".

Diseño Responsivo: Optimizado para funcionar correctamente en dispositivos móviles, tablets y computadoras de escritorio.

Validación de Entradas: Maneja errores de entrada, números negativos y casos especiales como el 0 y el 1.

🛠️ Tecnologías Utilizadas

HTML5: Estructura semántica del aplicativo.

JavaScript (Vanilla): Lógica de cálculo matemático y manipulación dinámica del DOM/CSS.

Tailwind CSS: Framework de estilos utilizado para el diseño moderno, espaciado y tipografía.

CSS3 Animations: Implementación de los efectos de shake, bounce y transiciones de degradados.

🧠 Lógica Matemática

Para garantizar la eficiencia, el algoritmo de verificación de primos no recorre todos los números hasta el valor ingresado. En su lugar, utiliza la propiedad matemática de que si un número $n$ tiene un divisor, este debe ser menor o igual a su raíz cuadrada ($\sqrt{n}$).

Esto reduce drásticamente el tiempo de procesamiento para números grandes, manteniendo la aplicación fluida.

✍️ Créditos

Desarrollador: Juan Uribe

Asistencia: Inteligencia Artificial (IA)

Este proyecto fue diseñado para demostrar la integración de lógica algorítmica con diseño de experiencia de usuario (UX) interactivo.