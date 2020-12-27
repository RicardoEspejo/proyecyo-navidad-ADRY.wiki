Welcome to the proyecyo-navidad-ADRY wiki!

# //DAOPHP
obtenerPdoConexionBD(); //
ejecutarConsulta(string $sql, Array $parametros); //SELECT
ejecutarActualizacion(string $sql, Array $parametros); //INSERT

## //usuarios
usuarioCrear(String $identificador , String $nombre, String $contrasenna, boolean $tipo); //registrarse
generarCadenaAleatoria(int $longitud): string; //Hash
usuarioComprobar(string $identificador, string $contrasenna): ?array; // iniciarSesion
usuarioEliminarPorID(int $id);
usuarioActualizar(String $nombre, String $contrasenna, boolean $tipo);
 **AñadirCookies**

destruirSesionRamYCookie(); //cerrarSesion


## //equipos
equipoCrear(String $nombre, String $escudo);
equipoObtenerPorID(int $id);
equiposObtenerTodos(); //IMPORTANTE
equipoEliminarPorID(int $id);
equipoActualizarPorID(int $id);





