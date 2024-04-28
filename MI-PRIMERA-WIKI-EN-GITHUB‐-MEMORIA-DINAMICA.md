# ¿ Que es un wiki en GitHub ?

Todo repositorio en GitHub tiene su propia Wiki la cual puede ser usada o no según conveniencia. En líneas generales las wikis son usadas para agregar una documentación mas explicita sobre el proyecto que estamos trabajando, ya sea explicar su funcionamiento, como se comenzó con la idea, principio de funcionamientos, entre otros. A diferencias de los README.MD, en los cuales se suele explicar en pocas palabras como funciona el proyecto/programa, en las wikis la documentación es mas amplia y desarrollada.


# Memoria dinámica y estática

Siempre se suele hablar de tiempo de ejecución y de compilación, sin embargo pocos se interesan por saber que tareas se ejecutan en estas dos etapas.
Entre las varias tareas que se realizan en estas dos etapas nos enfocaremos en dos, **reserva de memoria dinámica y reserva de memoria estática**.

* MEMORIA DINAMICA:
Esta clase de memoria es la que se suele asignar durante el **tiempo de ejecución**, para el caso de C con la función malloc(), esta memoria que se reserva se aloca en el **heap**, que es una parte de la memoria que es compartida con el **stack** con propiedades casi opuestas a las del **heap**.
Todas las reservas que se hacen se almacenan de manera "desordenada" y no es necesario conocer de antemano cuanto es lo que se va a necesitar, además todo lo reservado por el programador debe ser liberado antes de la finalización del programa. Una característica mas a resaltar es que es una memoria de acceso lento.

* MEMORIA ESTATICA:
Como se puede intuir esta clase de memoria es la que se reserva durante el **tiempo de compilación**, es decir, toda la memoria que ocupan por ejemplo las variables declaradas, funciones, etc.
El espacio que es reservado se almacena de manera secuencial (""una al lado de la otra""). Es necesario conocer de antemano cuanto es lo que se va reservar al compilar. Memoria de acceso rápido y la memoria de libre sola de manera automática


## ¿Cuándo nos conviene usar una u otra?

Esta pregunta se resumen a un total DEPENDE pues es siempre según las necesidades del programador y de las consignas/problemas a resolver.
Para el caso de que se este por trabajar con cantidades desconocidas, sea la carga de algunos datos, información, datos de personas que ingresan y salen, etc. Nos conviene la reserva dinámica, pues así durante la ejecución podremos ir reservando y almacenando según nuestra necesidad.

Para la reserva estática se puede considerar utilizarla siempre y cuando conozcamos de antemano las cantidades que vamos a trabajar, por ejemplo, la toma de asistencia de alumnos de cierto curso, almacenar  valores en vectores de longitudes conocidas, etc.