
Para el examen, propongo realizar una especie de cadáver exquisito a través de tres pantallas. 
Mediante un sensor de color RGB, al espectador acercarse y posicionar su mano donde esté ubicado el sensor, este pueda reconocer de su mano los tres canales de color: el rojo (R), el verde (G) y el azul(B). En el Arduino estará almacenado un código que contendrá cierta cantidad de palabras, divididas en: sujeto/ verbo/ adjetivo designando una categoría por color. De esta manera, cada canal mostrara una palabra, formando una oración personalizada por los colores del espectador.


Me interesa trabajar con pantallas pequeñas porque considero atractiva la idea de limitación, la pantalla al ser pequeña posee un espacio es reducido.
Las palabras recolectadas provienen de juegos entre amigos, siendo así la pantalla un pequeño contenedor de fragmentos, al usar el sensor se utiliza el cuerpo para generar oraciones, intentando crear un método distinto de comunicación. Mi intención es contener mínimamente estos fragmentos que nacen de la sensibilidad de cada uno y hacer un contraste con la rigidez y frialdad que puede ser la electrónica
















## Diagrama de flujo


     Espectador acerca
           su mano
                 ↓
     sensor RGB detecta
     la luz reflejada
                 ↓
     lectura de los canales
            R - G - B
                 ↓
     arduino procesa valores
                 ↓
     se asignan palabras por cada canal
                 ↓
        ROJO / VERDE  / AZUL   
     Sujeto / Verbo  / Adjetivo
                 ↓
     se muestran palabras en las 
               pantallas
                 ↓
     oración  personalizada
         
