## Casos de uso

<p align="center">
 <img src="https://github.com/Unqui-Booking/Documentation/blob/main/entrega3.png" alt="entrega3"/>
</p>

### Detalle y descripción 
***
> _**[ Estudiante ] - Iniciar sesión**_ <br>
El usuario estudiante puede iniciar sesión ingresando sus datos: contraseña y mail. También tiene la posibilidad de registrarse en caso de no contar con una cuenta creada. Para esto, debe completar una serie de datos en un pequeño formulario. Además esta información debe cumplir con ciertas validaciones ya que de lo contrario el registro no podrá efectuarse.
***
> _**[ Estudiante ] - Reservar un asiento**_ <br>
El usuario estudiante podrá ingresar a la página principal del sitio. Desde allí tendrá la posibilidad de seleccionar fecha, rango horario, escritorio y asiento a reservar. Esto se verá limitado por la disponibilidad tanto de los escritorios como de los asientos, en relación al rango horario y fecha elegidos. Si el escritorio y el asiento tienen disponibilidad, entonces el usuario podrá realizar la reserva y dirigirse a una nueva pantalla. Allí podrá visualizar todas las reservas para el escritorio y asiento involucrados. Finalmente, podrá ver la confirmación de su reserva. Además, se actualiza en tiempo real la disponibilidad de los asientos de acuerdo a la selección de fecha y hora.
***
> _**[ Estudiante ] - Ver mis reservas**_ <br>
**Sin cambios:** El usuario estudiante puede acceder a su perfil desde una esquina superior de la pantalla, una vez que inició sesión en el sistema. Allí puede visualizar su información básica, un listado de reservas actuales y un listado de reservas históricas. También visualiza la opción de cancelar su reserva.<br>
**Con cambios:** Las reservas históricas se visualizan en orden descendente según su fecha.
***
> _**[ Estudiante ] - Cancelar reserva**_ <br>
En cada reserva actual, el estudiante tiene a opción de cancelar ésta. Al querer hacerlo se le pide una confirmación de esta acción y finalmente se cancela sin poder volver a visualizar este registro.
***
> _**[ Administrador ] - Iniciar sesión**_ <br>
El usuario administrador puede loguearse al sistema ingresando su mail y contraseña.
***
> _**[ Administrador ] - Administrar reservas del día**_ <br>
El usuario administrador tiene la posibilidad de visualizar las reservas del día actual y administrarlas. Las mismas se identifican por un estado el cual se define de acuerdo a la confirmación a tiempo o no de la reserva. El admin puede filtrar las reservas por escritorio, asiento o estado. Además de acuerdo a esta última propiedad mencionada, el administrador puede multar o confirmar la reserva. También cuenta con acceso a dos listas: reservas multadas y reservas confirmadas.