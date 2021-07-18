- admins (Administradores del servidor)
Esta tabla es la lista oficial de administradores que posee el servidor, el campo level es utilizado para diferenciar la jerarquía de los administradores.
  * user_id
  * level
  * expiresAt
  * createdAt
  * updatedAt

- admins_role (Roles de administración)
Los roles de administración son utilizados para agrupar un conjunto de permisos (permissions), los ID de los roles están definidos en el código del gamemode.
  * id: Number, Primary key, no auto increment
  * permission_id, Number, Primary Key from permissions
  * enabled
  * createdAt
  * updatedAt

- permissions (Permisos)
Los permisos son utilizados para restringir el acceso a ciertas características o comandos del servidor, Los ID de los permisos están definidos en el código del gamemode.
  * id: Number, Primary key, no auto increment
  * name
  * description
  * enabled
  * createdAt
  * updatedAt

- users_permission (Permisos del usuario)
Los permisos del usuario sirven para otorgar acceso a características especiales del gamemode, independientemente si el usuario es o no un administrador.
  * id: Number, Primary key, no auto increment
  * user_id: Number, Primary Key from users
  * expiresAt: Timestamp, si es 0 entonces no expira nunca.
  * enabled: Boolean
  * createdAt
  * updatedAt

