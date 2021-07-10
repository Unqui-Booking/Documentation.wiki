## Casos de uso

<p align="center">
 <img src="https://github.com/Unqui-Booking/Documentation/blob/main/entrega4.png" alt="entrega4"/>
</p>

### Detalle y descripción 
***
> _**[ Administrador ] - Administrar reservas del día**_ <br>
**Sin cambios:** El usuario administrador tiene la posibilidad de visualizar las reservas del día actual y administrarlas. Las mismas se identifican por un estado el cual se define de acuerdo a la confirmación a tiempo o no de la reserva. El admin puede filtrar las reservas por escritorio, asiento o estado. Además de acuerdo a esta última propiedad mencionada, el administrador puede multar o confirmar la reserva. También cuenta con acceso a dos listas: reservas multadas y reservas confirmadas.<br>
**Con cambios:** Al confirmar una reserva, la misma pasa a formar parte de la lista de reservas históricas del usuario estudiante. Además, cuando se multa una reserva expirada, se produce la cancelación automática de las futuras reservas que pueda llegar a tener cargadas el estudiante. Asimismo, a esta persona se le limita el acceso a la página principal de la aplicación con el propósito de restringir la carga de nuevas reservas. En su lugar, se muestra una nueva pantalla donde se informa su estado actual, el último día en que le corresponde estar multado, y también se informa que puede continuar accediendo con normalidad a su perfil.<br>
Se implementó también el filtro de reservas por nombre de estudiante
***
> _**Iniciar sesión**_ <br>
**Sin cambios:** El usuario puede iniciar sesión ingresando sus datos: contraseña y mail. También tiene la posibilidad de registrarse en caso de no contar con una cuenta creada. Para esto, debe completar una serie de datos en un pequeño formulario. Además esta información debe cumplir con ciertas validaciones ya que de lo contrario el registro no podrá efectuarse.<br>
**Con cambios:** En caso de que ocurra un error durante el inicio de sesión, se informa acerca de esto a través de una nueva pantalla. Con respecto al registro de usuarios, al intentar registrar un mail existente, se advierte que esta acción no es posible. En ambas instancias además, se ofrece regresar al inicio mediante un botón.

***
> _**[ Estudiante ] - Reservar un asiento**_ <br>
El usuario estudiante podrá ingresar a la página principal del sitio. Desde allí tendrá la posibilidad de seleccionar fecha, rango horario, escritorio y asiento a reservar. Esto se verá limitado por la disponibilidad tanto de los escritorios como de los asientos, en relación al rango horario y fecha elegidos. Si el escritorio y el asiento tienen disponibilidad, entonces el usuario podrá realizar la reserva y dirigirse a una nueva pantalla. Allí podrá visualizar todas las reservas para el escritorio y asiento involucrados. Finalmente, podrá ver la confirmación de su reserva. Además, se actualiza en tiempo real la disponibilidad de los asientos de acuerdo a la selección de fecha y hora.

***
> _**[ Estudiante ] - Ver mis reservas**_ <br>
**Sin cambios:** El usuario estudiante puede acceder a su perfil desde una esquina superior de la pantalla, una vez que inició sesión en el sistema. Allí puede visualizar su información básica, un listado de reservas actuales y un listado de reservas históricas. También visualiza la opción de cancelar su reserva.<br>Las reservas históricas se visualizan en orden descendente según su fecha.<br>
**Con cambios:** En el listado de reservas históricas se puede observar un icono informativo que detalle si la reserva fue multada o cancelada automáticamente por una multa.<br> 
***
> _**[ Estudiante ] - Cancelar reserva**_ <br>
**Sin cambios:** En cada reserva actual, el estudiante tiene a opción de cancelar ésta. Al querer hacerlo se le pide una confirmación de esta acción y finalmente se cancela sin poder volver a visualizar este registro.<br>
**Con cambios:**  Se limita la cancelación de una reserva expirada.
