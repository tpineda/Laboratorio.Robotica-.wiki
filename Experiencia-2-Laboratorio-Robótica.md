# Resumen
En esta experiencia se pretende, mediante la utilización de una placa arduino, lograr encender en led y posteriormente  la modificación de su ciclo de encendido y apagado mediante la incorporación de un ciclo "for" con la finalidad de modificar su tiempo de encendido y apagado.

# Elementos utilizados
* Arduino
* LED
* Resistecia
* Cables
* Protoboad

# Método experimental
Inicialmente se identifican cada uno de los elementos a utilizar, luego se conecta el Arduino mediante un cable USB al computardor, luego se conecta el PIN seleccionado (PIN 13) a la linea positiva del protoboard y en serie se le conecta una resistencia y el led a utilizar, y para finalizar el extremo "negativo" del led se conecta a tierra (GND), como se muestra en la siguiente figura. 

![](https://scontent.fscl13-2.fna.fbcdn.net/v/t1.0-9/72545089_10219979337264931_8520003633838817280_o.jpg?_nc_cat=106&_nc_oc=AQkiZCfpdMGA7cgKXcKxiGsRnSE4hl55Xjcvx3iUg2hY81vpBpMEgWI6yww5CH6jDMs&_nc_ht=scontent.fscl13-2.fna&oh=14726d83884cbeb20c2069016fa4eea6&oe=5E2CE207)

Luego, para verificar si esta correcta la instalación, se  sube al arduino un código que vine de ejemplo en el programa Arduino, con el cual se prende y se apaga el led.
Posteriormente, se se realiza un cambio al código, utilizando un ciclo "for" el cual posee un contador de 1 a 50 y este mismo parámetro afecta en el tiempo el cual el led se mantiene encendido o apagado hasta completar el ciclo, para luego realizar nuevamente el ciclo ya que está dentro de un "loop".

Código utilizado: https://github.com/tpineda/Laboratorio.Robotica-/blob/master/C%C3%B3digo%201%20Led%2013 

Finamente, en la siguiente imagen se visualiza un esquema del circuito eléctrico en donde se puede apreciar la conexión en serie entre la resistencia y el LED, y la utilización del PIN 13. 

![](https://scontent.fscl13-1.fna.fbcdn.net/v/t1.0-9/73192119_10221095552964779_493168773654642688_n.jpg?_nc_cat=103&_nc_oc=AQlxj5H7WI_mHOqInl2jY-6ifeT9zy5Za5A1epKvi97GKA8UTZdPWITHS8KEF6bKQWk&_nc_ht=scontent.fscl13-1.fna&oh=8fccc6b5972530395c6b26935a3f50a1&oe=5E22B400)
# Preguntas a contestar
¿ Qué es un LED y como funciona?
* Las bases de la tecnología LED está bastada en el diodo, este es un componente electrónico de dos puntas que permite la circulación de energía a través de él en un solo sentido. Se trata del envío de energía a través de los materiales conductores. Para crear el diodo LED, se unen dos regiones: N y P. En la juntura de las regiones se forma una barrera potencial cuya función es impedir el paso de los electrones de la región N a la P cuando no se encuentran debidamente polarizados y los electrones no poseen la suficiente energía para atravesarla.
Cuando le aplicamos tensión que permite polarizar directamente a los extremos de un LED, los electrones que provienen de la fuente de suministro de corriente directa comienzan a fluir. Cada vez que un electrón en exceso con carga negativa presente en la región N adquiere energía para poder vencer la resistencia que le ofrece la barrera de potencial, la atraviesa y se combina con un hueco positivo en exceso en la región P. En el mismo instante que ocurre esa combinación, la energía en exceso que adquirió el electrón para poder atravesar la barrera de potencial, se transforma en energía electromagnética, que se libera en forma de fotón de luz."

¿Como funciona el reloj del arduino?
* Un reloj de tiempo real (RTC) es un dispositivo electrónico que permite obtener mediciones de tiempo en las unidades temporales que empleamos de forma cotidiana.
El término RTC se creó para diferenciar este tipo de relojes de los relojes electrónicos habituales, que simplemente miden el tiempo contabilizando pulsos de una señal, sin existir relación directa con unidades temporales.
Por el contrario los RTC son más parecidos a los relojes y calendarios que usamos habitualmente, y que funcionan con segundos, minutos, horas, días, semanas, meses y años.
Los RTC normalmente están formados por un resonador de cristal integrado con la electrónica necesaria para contabilizar de forma correcta el paso del tiempo. La electrónica de los RTC tienen en cuenta las peculiaridades de nuestra forma de medir el tiempo, como por ejemplo el sistema sexagesimal, los meses con diferentes días, o los años bisiestos.
Los RTC aportan la ventaja de reducir el consumo de energía, aportar mayor precisión y liberar a Arduino de tener que realizar la contabilización del tiempo. Además, frecuentemente los RTC incorporan algún tipo de batería que permite mantener el valor del tiempo en caso de pérdida de alimentación.