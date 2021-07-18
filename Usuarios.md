El sistema de usuarios de RZ está basado en las siguientes tablas y columnas:

- users
  * id
  * username
  * password
  * lastLoginAt
  * lastLoginIp
  * lastLoginSerial
  * createdAt
  * updatedAt

Un usuario tiene, además de su cuenta:
- users_info (Información del jugador)
  * user_id
  * skinId
  * health
  * armour
  * score
  * money
  * createdAt
  * updatedAt
- users_stats (Estadísticas del jugador)
  * user_id
  * zombieKills
  * humanKills
  * zombieDeaths
  * humanDeaths
  * createdAt
  * updatedAt
- users_position (Posición del jugador)
  * user_id
  * initial_x
  * initial_y
  * initial_z
  * initial_a
  * initial_vworld
  * last_x
  * last_y
  * last_z
  * last_angle
  * last_vworld
  * createdAt
  * updatedAt
- users_vip (Membresia VIP del jugador)
  * user_id
  * level
  * expiresAt
  * createdAt
  * updatedAt

