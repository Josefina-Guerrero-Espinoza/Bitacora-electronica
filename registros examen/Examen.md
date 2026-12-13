# descripción 
Para el examen, propongo realizar una especie de cadáver exquisito a través de tres pantallas. 
Mediante un sensor de color RGB, al espectador acercarse y posicionar su mano donde esté ubicado el sensor, este pueda reconocer de su mano los tres canales de color: el rojo (R), el verde (G) y el azul(B). En el Arduino estará almacenado un código que contendrá cierta cantidad de palabras, divididas en: sujeto/ verbo/ adjetivo designando una categoría por color. De esta manera, cada canal mostrara una palabra, formando una oración personalizada por los colores del espectador.
Las palabras a utilizar serán recolectadas de otras personas. 


Me interesa trabajar con pantallas pequeñas porque considero atractiva la idea de limitación, ser pequeña la pantalla el contenido que puede almacenar es reducido.
Otro tema que me gustaría vincular es la sensibilidad de una persona a través del contener, lo pienso más como conservar un fragmento de una persona en un espacio pequeño.



<img width="1973" height="1404" alt="190 sin título_20261202153859" src="https://github.com/user-attachments/assets/4a774b80-c258-46c9-8f0f-587facd08dc1" />




<img width="1973" height="1404" alt="191 sin título_20261202155349" src="https://github.com/user-attachments/assets/37e77f45-0813-4354-8fa4-1e852628e9c2" />
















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
         
