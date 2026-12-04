Repositorio clase Despliegues
→ git@github.com:monium/gitanddocs.git

(Sacar toda la documentacion del repo y crear documentacion local completa y super detallada, con ejemplo, explicaciones de todos los elementos, usos, definiciones, ubicaciones de elementos, analizar el codigo y explicaciones de todas las carpetas del repositorio del profesor, sacar infor completa y detallada de TODO. Usando tambien la informacion de la pagina del profesor con todo el temario dado y por dar *https://dpl-f1facc.gitlab.io/*. Mirar en todas las ramas del repo tambien y mirar los issues y pull request en mi github para ver que cosas estan por implementar y NO hacerlo para publicarlo en el repo del profe sino para implementarlo en la documentacion MIA de mi repositoriop de despliegues. Haz lo mismo con los commits, ver los cambios del repositorio para entender cambios que han ocurrido, estado del principio y actual por si estos cambios pueden explicarse con alguna parte del temario. "Esto se cambio porque al principio se iba a hacer una cosa por el temario y para cosas futuras relacionadas con el temario se hizo esto")
(Revisar las actividades hechas para ver lo que hemos hecho con ssh y nginx)
(IR poco a poco un dia haciendo todas las practicas de la pagina del profesor *https://dpl-f1facc.gitlab.io/* de los temas 1 y 2)

1:

	Práctica guiada — Ramas, merges y flujos de trabajo

	Práctica guiada — CI/CD con GitHub Actions

2:

	Práctica guiada — nginx en contenedor
	
	Práctica guiada — Calculadora Python con nginx y Gunicorn

	Práctica guiada — Calculadora PHP con nginx y PHP-FPM

	Práctica guiada — Red, logs y diagnóstico

	Práctica guiada — Terraform y AWS

3:

	Práctica guiada — Server blocks (hosts virtuales)

	Práctica guiada — HTTPS con certificado autofirmado -> Posible actividad entregable para la semana que viene

	Práctica guiada — Módulos de nginx: procesado de imágenes con

	Práctica guiada — Server blocks con autenticación

	Práctica guiada — HTTPS con autenticación

	Práctica guiada — HTTP/2 y HTTP/3 en nginx

(Si alguna ya se ha pedido para entregar a clase la saltamos. Por tenerlas como documentacion, si se pueden hacer dentro del repositorio mio las hacemos, cada una con su carpeta o zona y cuando tengamos que hacer una actividad entregable lo sacamos y hacemos poco a poco como hemos echo las otras dos ya entregadas(con pasos poco a poco y commits y readme.md) y hacemos un repo separado como hemos hecho)

(Hacer todo esto para tener un .md del temario completo en el repositorio mio personal de despliegues. Añadir a la automatizacion que tambien se comprube el repo del profesor para ver si hubieron cambios y traerlos a la documentacion)

(El texto a continuacion es de explicaciones de clase. Adaptar al temario nuevo)

Oracle Cloud

-> file /etc/hosts

## ORACLE OCI
	ip1 máquina 1
	ip2 máquina 2

ssh nombre(sistema de la maquina)@nombre(de la maquina)
enter pass: xxxxx

nombre@nombre:~$

kamal -> automatizar a la máquinas remotas.
    • Entra por ssh y si no lo tienes lo instala.

descarga en el anfitrión para podes desplegar solo
descargar rubi con rbenv

crear carpeta

clonar repo profe. El proyecto esta en /tasks-api/ dentor del repo.
kamal init

en el repo se añadio JWT en el repositorio

sniffing el intercambio de llaves de acceso y cifrado hash

explicar jwt y como funciona en el repositorio. Explica en detalle cada parte de su proceso y componentes, JWT DEBUGGER, los datos que salen y decir como fucniona todo. 

swt debugger, decoder, encoder

Generate example -> muchos algoritmos de hashing

Decoded header
json
	alg: HS256
	typ: JWT

Decoded payload
json
	sub: 1234567890
	name: "John Doe"
	admin: true
	iat: 1516239022
	exp: 1516939022

jwt signature verification
>_Secret
	a-string-secrete-adt-least-256-bits-long

Valid JWT
Sifnature Verified / Signature ...

nos genera un tocken y lo guardamos.

Lo mismo con la private key >_sign jwt Private key

esto sirve para: En la web tasks del repo, ahora para hacer los metodos como POST /auth/register/ -> curl POST -H -H -d info en json -> (sin esguridad scl en nginx sale la info en crudo. Hay que cifrarla. HTTP vs HTTPS) (no se debe guardar contraseña en bbdd en el back tal cual. Se guarda hasheada y cifrada a tope. EN el caso del profe usa *ARGON* para cifrar). el POST devuelve id, username y created_at pero no la password. 
tras guardarse vamos al otro endpoint de inicio de sesion. curl POST -H -H -d en crudo de nuevo. Si los hashes son iguales -> Access token: xxxxxxxxxx.....xxxxxx.  Si no -> Usuario o contraseña incorrecto

Como se usa el token? Lo copiamos, -> Insomnia(por ejemplo) -> POST -> Headers -> Authorization Bearer: xxxxxxxxxx.....xxxxxx
creamos varias tareas. -> GET -> salen las tareas.

**Migracion** /alembic/
se creo originalmente el esquema sin la tabla de users en el repo del profe pero como vemos hemos hecho un POST a user, por lo que se implemento posteriormente la tabla. Esto puede pasar con tablas, relaciones, etc. 

Ahora la app está en produccion por lo que ahora no se puede crear un nuevo esquema, de ahi vienen las *migraciones*. 

nuevos metodos en models.py sobre la migracion.

Simplemente se hace un nuevo create table con la nueva tabla y se añaden columnas de fk en la tablas que estarán relacionadas con la nueva tabla. 
Pero ¿que pasa con las tareas que estaban antes de que hicieramos la creacion de users y de la autenticacion que no tienen user asociado?
Plantear el nuevo sistema y preguntar que hacer, proponer opciones.
	1 - Partir de que la tareas eran del admin, haciendolo manualmente con altertables y select las tablas con fk null y asignarsela
	2 - Preguntar a cada user a quien le pertenecen las tareas y hacer los mismo, alter tables e inserts.
	3 - Borrar y partir de cero
	4 - 
	5 - 
	6 - 

En python hay una herramienta que permite hacer migraciones automaticamente (alembic). Crea versiones de cada estado del squema y bbdd. Ejemplo, 001_base_tasks, 002_add_users_add_users_and_taks_owner, etc... Para poblar los datos si hay que decir como hacerlo.

EN el caso del repo del profe, al estar en Kamal, al desplegar se hace el upgrade solo leyendo el codigo. SI falla, se configura para volver hacer un downgrade y volver a una version de la bbdd estable. Todo esto hecho con Kamal y alembic. 

**Como se hace la migracion**
bootstrap_credentials
	lo que se hizo en este caso es darle las tareas anteriores al admin. 
	variables de entorno de user y password hasheada

create_ootstrap_user
	donde se crea e inserta llamando a *prepare_bootstrap* donde estan los datos preparados para crearlos e insertarlos

prepare_bootstrap
	obtener credenciales
	hashear

upgrade	
	settea la info al user ya terminando la migracion llamando a los otros helper
	se crean la tabla user
	se añade la columna a task

---
temario de conversacion en clase - 10.11.2026

**jwt** -> json web token. No autenticamos. si pusieramos el admin: true, luego el back podria comprobar si el user autenticado esta autorizado.

**autenticacion (donde estaria jwt)** -> Verificas que eres quien dices ser.
**autorizacion** -> Permisos. Ser quien dices ser no significa tener permisos.
**autenticacion de doble factor** -> Autenticar de dos veces de varias formas. 
(explicar cada uno bien y sus diferencias auqnue esten estrechamente relacionados)

porque metemos este json web token en nuestro despliegue con la migracion?

delegacion de tareas y acceiones subagentes. en una rama separada en el repositorio del profesor. 

**metodologias:**

*tdd:*
- revisar codigo
- revisar tests

*sdd:*
- revisar codigo
- revisar test
- revisar documentacion agentica

probar el **IDE zed**

---
temario de conversacion en clase - 13.11.2026 (Clase principalmente de Zensical, Nginx y Kamal de repaso)

Diagrama de como funciona zensical(hacer diagrama en alguna app de diagramas), pidiendo info desde el cliente a un server nginx devolviendo el churro de html, js y css con el build. Y luego usando cosas como js ajax de React para, tambien hacer peticiones pero insertarlas al churro inicial haciendo que la pagina sea "dinamica", luego esta ultima se conexta con servicios como TOMCAT o UUNICORN para tener la logica de negocio. 

se puede redirigir desde la estatica usando nginx y haciendo proxy inverso con Kamal por ejemplo. Se le pasa el parametro host: appi.dominio.net (ej), host: app2.dominio.net (ej) va en el cuerpo de la peticion (igual que el token de jwt), le llega al proxy inverso (nginx o kamal) y redirige a la app1, app2, app3 ... Devuelve la respesta y la muestra en la pagina. 
Con kamal (ej) -> server(contenedor 1: proxy-kamal, contenedor2: app1, contenedor3: app2, contenedor4: app3, .....)

maquinaX -> IP de mi maquina.  En oracle(el que usamos en clase) -> abrir puertos. Puedes abrir el mismo puerto en varios contenedores porque para ellas piensan que son diferentes maquinas. Tmabien tienen IPs diferentes asignadas por docker. Las ips que tienen son privadas (172.17.0.0/16 -> 172.31.255.255/16 y 192.168.0.0/20 -> 192.168.240.0/20).

El server matchea el puerto del server nginx con el de la maquina para que puedan conectarse. Como estan matcheadas, la infor entra en la ip de la maquina, esta se conecta con nginx y este rediriege a la appX, la appX responde y devuelve la infor a nginx y este luego manda al cliente.

sobre la maquina para desplegar nuestro proyecto, tener una con una ip publica. BUscar un dominio para comprar para el proyecto

hosta va en 
proxy:
	host: pagina.dominio.es
	app_port: puerto
	ssl: true

(En le repositorio del profesor esta dentro de cada task-api/config/archivo.yml del proceso, production, staging, etc..)	

docker ps del repo del profesor y como tiene configurado el contenedore de basecamp/kamal-proxy:
proxy run
0.0.0.0:80->80, [::]:80->80/tcp, 0.0.0.0:433/tcp, [::]:443->443/tcp

aqui elos puertos se matchean.

se pueden tener los mismos puertos abiertos porque kamal lo que hace es con el 0.0.0.0 es redirigir a diferentes ips disponibles permitiendo la compatibilidad de los puertos. 

(toda esta infor esta pendiente de corregir, veriifcar y modificar en base a informacion de la pagina del profesor e informacion oficial de internet)

---
temario de conversacion en clase - 17.11.2026 

`echo $?` <- Guarda el resultado del ultimo poprgrama que se ejecutor. Si salio todo bien sale un 0, si hay algun error, saldra el codigo correspondiente al error. Ej, 127 es comando no encontrado.

(Temario para el examen sobre todo lo que hemos dado y lo uq ehay en el repo del profesor.)
diff serv web y serv aplicacion
flujo, como funciona y que partes tiene. Fichero yml -> directrices que usa Kamal, Kamal lee, y se conecta por SSH.
Conectarnos sin contraseña a una maquina
Estructura monolitica cliente-servidor
Capa modelo -> BBDD
Endpoints protegidos o no, que recibe X datos.
Entorno virtual
`Kamal deploy`
POrque se usan contenedores para aislar
Protocolos que se trabajan
Como funciona la autenticacion, autorizacion y en que parte del flujo esta esta parte
Automatizar la calidad del codigo, Ruff y demas herramientas.
Antes de desplegar -> Lanzar los tests y justfile con sus definiciones. Bandit para comprobar la seguridad. Comprobar la migracion bien hecha, y preparar que pueda actualizar y hacer rollback. Si falla hay que hacer rollback de dos cosas, el contenedor y su imagen (con endpoints de -> app y healthcheck). (Buscar info sobre ruff y bandit e integrar a la documentacion de la asignatura, .io y proyecto de final de curso para su implementacion cuando toque)
Pagina de herramientas como bandit o ruff. (PyPi)
`mypy`
Que se hace cuando hacemos migracion, como comprobamos y hacemos que funcione antes de hacerla oficial. Como seria el flujo? PReparar rolbaks, backups, hacer pruebas, hacer la migracion a horas de pocas concurrencia de usuarios. Que partes tiene ese proecso de migracion? Preparar la image, hacer la migracion,  bloquar todo lo que vaya al prozy y llevarlo al C2T(Estatico para informar a user que hay un proceso en proceso), demas pasos logicos, migrar los dtoas de los eseuqmas en la bbdd... (Protocolo completo en cuanto al despliegue, sin importar el lenguaje) 

24.11.2026

examen: 27.11.2026

* Parte tipo test: 
Ejemplos dados por el profesor-> {
- ¿Una app web con nginx con postgres y unicorn se organiza por capas cual de las asignaciones es correcta? Cliente-> Logica-> presentacion>_ datos o Cliente-> Nginx-> Postgres_>Logica o Cliente-Presentacion-Logica-Datos o Cliente-Presentacion-Logica-Datos

- Que aporta https a http. Cigfra mediante certificado, comprime o sustituye udp o tcp

- diferencia entre servidor web uy un server web como unicorn

- Relaciona cada modelo o tecnologia con su definicio. Conteneodre, onpremise, cloud, IAAS, maquina virtual

- Dos domimnios apunta a la misma ip al puerto 80. como elgie nginx el sitio al que servir

- para que serve location en nginx

- basic au envia en base 64, que inplicacones tiene. Server guada en texto plato , que la contraseñas se cifran con claves del server, que no esta cifrado. 

- diferencia entre cerficiad letsencript o autocerificado. Menos bits de cloud autocifrado, lets encript no necesita clave privada...

- relaciona cada directiva con funcion. defauult server, filter image, loadmodule, ...

- que es wsgi. contrado enntre servidor, define como se entrega la peticiom, sistema de postgres que aplica cambios, ngix para serivios estatico, formato de plantilla httm para generar plantillas, formato de plantill auq eusa django.

- diff web estatica y app web

- protocolo en servidor web. http en capa 

- unicor arranca con workpres 2, que significa? se crean dos server neginx y se reparten con dns, se ejecutan dos copias en puertos distintos con configuraciones distintas, 

- nginx recive peticion dinamica y recibe error 502. Cual es el fallo mas comun? Gunicor no esta arrrancado o proxy apunta malk, el certificado caduco, el cliente no envio la cabecera de host... sercivio no esta funcionando...

- orque porstgrs en docker compose usa un volumen àra los datos. para la persistencia.

- relaciona cada elmenteo del despliegue con su funcion. pgadmin, serviciodb, init sql, variable postgresdb usr y pass, pghpa.conf

- un clienet de ftp(solo tiene activo y pasivo, apuntar en apuntes) esta detras de un nad no consigue editar el directoro. IMplicito puerto 990, el activo servidor simrpe se concet,a pasivo porque el cliente abre la conection, el anonimo porque no requiere credenciales. 

- relacona cada protocolo con cliente, https, ftp, scp, mstp, filecilla, sftp-. Sistema de trasnferencia,achivos entre equipos, correos electronicos....

- que config es mas segura ara un server ftp en despliegues. 

- que hace un server dns cuando recibe una consulkta recursiva. El dns entra en bucle y se staura, busca la respuesta y la devuelve., como la recursiva no usa cache...

- relaciona cada registro dns con su funcion, soa, ns, cname, aaaa(ipv6), mx

- en ldab(ut6). es el sistema de autenticacion para poder inciar a la misma cuenta desde varias maquinas. opcion -> bind

- relaciona cada concepto de ldab con significado- dn, bind, groupo, ldab, contraseña, usuario, ldabs

- relaciona cada concepto con funcio, commit, branch, remote, git ingore, ...

- relaciona cada seccion del readme con contenido, comprobacion, problemas y socilion, enlace rmoto

- orden razonable de pipeline de integracion continua... etaas

- este docket fiel arranca tal que asi... comando... kamla tiene el puerto x per las peticiones no llegan al server. La imagen no se ejecuta como root, la app escucha en localhost y el proxy no alcanza, hay que publica el puerto 8888 con pass o falta la linea expose 8000...

- ordena el proceso completo de registro login y comprobacion de jwt en fast api. cliente envia la cabecera, el backend guarda haseada, el back responde, el backen hasea, el user envia, el use post con toekn median form, el back comrpueba la pass, el back compreuab que ya no existe el user.

- ordena el despliegue con migracion con alembic y rollback. stagin, produccion y pasos.... primero staging, y luego prod

- que cifra la conecction en jwt. normalmente se pone el id del use 
}
* Parte de explicacion del despliegue de kamal con nuestras palabras
- explicar todo lo que hemos visto en la asignatura hasta la fecha.

**Tarea "Acceso a datos y Despliegue"**
Desarrollar una app sencilla con SpringBoot similar a las que hemos hecho de APIs, con SQLite. Y luego desplegarla com lo hemos explicado en despliegue, configurando dos deploys en dos maquinas(buscar de pago o gratis), uno de staging y otro de produccion. Stagins puede ser en maquina virtual local y produccion en vps. Configurar el despliegue con **kamal**, los yaml, los modelos, todo para poder compaginarlo con java. Buscar herramientas como bandit, linter o alembit para la automatizacion de todo, los test, formatero de codigo, seguridad, deteccion de secretos, repo en github desplegado, conectarse por ssh a los entornos y demas pero que funcionen con java.  Similar a api-tasks de despliegues, con crud para gente registrada y no registrada (Buscar otro tema) La app tiene que tener -> CRUD, rutas protegitas JWT(CRUD) y rutas prublicas(Registrarse), contraseñas cifradas.

Aquitectura **Front** personalizado con interfaz grafica para no solo ver la pagina de swagger (JS vanilla, FLUTTER, REACT / REACT NATIVE, web o móvil) y **Back** opcional, con ambos contenedores desplegados.  Si es web, va todo dentro del vps, si es movil, el front va desplegado en android studio o el movil y se contecta con apirest al back.