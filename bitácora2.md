bitácora 2


En la primera parte de esta clase, (antes de coffe), se inició con la noticia de la semana presentada por un equipo de compañerxs, en la cual se muestra de maanera general un comentario dirigido y enfocado a las bases de datos utilizadas en los robots, y en la mamera en que estas podrían genrar ciertas tendencias racistas, sexistas, etc, en el funcionamiento de los mismos . La noticia da paso a una serie de preguntas, repuestas éticas, legales y de apreciación personal sobre nuestro labor como ingenieros en el desarrollo y las consecuencias de las nuevas tecnologías enfocado ean la utilización de y creación de bases de datos sin sesgos.


Los conceptos vistos en clase fueron variados, se nos explicaron conceptos como, SSH, ROS, NODOS, PUBLICACIÓN Y SUSCRIPCIÓN. Luego se nos presentÓ y explicó la parte del funcionamiento del duckiebot por medio de su sistema y programación, estos fueron de gran ayuda para conceptualizar y aterrizar ideas de las cuales poseía ciertos conceptos vagos e ideas. Esta parte de la clase fue de ayuda en la parte práctica de la sesión pues gracias a esta al momento de erealizar el desafío no estábamos tan perdidos.

Luego,  da comienzo la primera actividad que involucra aplicar transformaciones lineales a los rangos presentes en los controladores del duckiebot, más específcamente pasarlos de -1,1 a -10,10 , -pi/2,pi/2  y 0,1 , puedo comentar que el proceso no estuvo excento de complicaciones, pero que logramos superar en el tiempo estipulado como equipo y con la gran ayuda del cuerpo docente.

adjunto el código que utilizamos para cambiar los rangos

***
import rospy 

from std_msgs.msg import String, Int32

from geometry_msgs.msg import Twist

from sensor_msgs.msg import Joy

import math

def callback(msg):
	axes = list(msg.axes)
	buttons = list(msg.buttons)
	B = buttons[1]

  	if B == 1:
		for i in range(len(axes)):
			axes[i] = 0

	  	for i in range(len(buttons)):
		  	buttons[i] = 0
	
	axes[0] *= 10
	axes[1] *= math.pi * 0.5

	# Extra:
	axes[3] = 0.5 * axes[3] + 0.5

	print("Eje 0: " + str(axes[0]))
	print("Eje 1: " + str(axes[1]))

	# Extra:
	print("Eje 3: " + str(axes[3]))

def main():
	rospy.init_node("listener", anonymous=True)

	rospy.Subscriber("/duckiebot/joy", Joy, callback)

	rospy.spin()

if __name__ == '__main__':
	main()
