Welcome to ADRY-GOL!

# DAOPHP
obtenerPdoConexionBD(); //
ejecutarConsulta(string $sql, Array $parametros); //SELECT
ejecutarActualizacion(string $sql, Array $parametros); //INSERT

## usuarios - YASER
usuarioCrear(String $identificador , String $nombre, String $contrasenna, boolean $tipo); //registrarse
generarCadenaAleatoria(int $longitud): string; //Hash
usuarioComprobar(string $identificador, string $contrasenna): ?array; // iniciarSesion
usuarioEliminarPorID(int $id);
usuarioActualizar(String $nombre, String $contrasenna, boolean $tipo);
 **AñadirCookies**
pintarInfoSesion();
destruirSesionRamYCookie(); //cerrarSesion


## equipos - DAVID
equipoCrear(String $nombre, String $escudo);
equipoObtenerPorID(int $id);
equiposObtenerTodos(); //Clasificación
equipoEliminarPorID(int $id);
equipoActualizarPorID(int $id, String $nombre, String $escudo);

## Arbitros - AMANDA
arbitroCrear(String $nombre, String $apellidos);
arbitroObtenerPorID(int $id);
arbitrosObtenerTodos(); //IMPORTANTE
arbitroEliminarPorID(int $id);
arbitroActualizarPorID(int $id, String $nombre, String $apellidos );


## Partidos - RICARDO
partidoCrear(int $local, int $visitante, int $dia, int $mes, int $anho, int $hora, int $minuto, int $arbitroId); 
partidoObtenerPorID(int $id);
partidoObtenerTodos(); //Lista Partidos
partidoEliminarPorID(int $id);
partidoActualizarPorID(int $local, int $visitante, int $dia, int $mes, int $anho, int $hora, int $minuto, int $arbitroId, int $golLocal, int $golVisitante, String $ganador);

## BUSCADOR - AMANDA
Dentro de los listados





