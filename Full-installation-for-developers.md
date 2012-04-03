**(this page is under construction)**

Sections A and B will be necessary if you want to start programming part of the core of kPAX. That is the services which allow to communicate external programs (e.g. games, mobile/web apps, elgg plugins, etc.) with the platform, the data base, etc. These services are pregrammed in Java.

# A. Java-based programming infrastructure

1. Download and install  [Java SE Development kil 6] (http://www.oracle.com/technetwork/java/javase/downloads/jdk-6u31-download-1501634.html). For installation Windows instructions go [here](http://www.oracle.com/technetwork/java/javase/documentation/install-windows-152927.html).
2. Download and install [eclipse](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/indigo/SR2/eclipse-jee-indigo-SR2-win32.zip) (or another IDE/editor. Notice that the present documentation is prepared for eclipse) Configure the environment variables if you want to work with the system console.
3. Download and install [maven 3.0.3 or later](http://http://maven.apache.org/). Follow the instructions in [the maven installation web](http://maven.apache.org/download.html#Installation).
(**Aquí no he afegit la variable d'entorn MAVEN_OPTS. S'han d'afegir???**)
4. Download and install [jBoss 4.2.3](http://sourceforge.net/projects/jboss/files/JBoss/JBoss-4.2.3.GA/). Notice that this is not the latest version of jBoss. The zip file can be unziped wherever you want. Then, from eclipse (or other) configure it following these [instructions](http://ist.berkeley.edu/as-ag/tools/howto/jboss-eclipse.html). Do not worry about the Prerequisites. Only follow the "Create a localhost-only server configuration in Eclipse" section.


5 . en la raiz del proyecto de java, ejecutar el comando mvn install, se utiliza para obtener todas las librerias necessaries para el correcto funcionamiento de la plataforma.

6. despues de ejecutar mvn install, ejecutar mvn eclipse:eclipse para que todas las variables de eclipse las dectecte correctamente.
7. Dentro de eclipse crear la variable m2_repo , vas a propiedades del proyecto --> java build path --> add variable --> y creas una variable con el nombre M2_REPO con la ruta del repositorio por ejemplo : /user/juanfra/.m2/repository/

8 y cada vez que quieras compilar tienes que ejecutar el siguiente comando : mvn -Denv=local clean package 

en el pom.xml tienes que modificar el tag <jbossdeployhome>\Users\juanfrasr\servidor\jboss-4.2.3-1.GA\server\default\deploy</jbossdeployhome> y editar por donde esta nuestro servidor.



 
# B. github register and new stable branch fork

1. If you do not have a github user, go to the [github site](https://github.com/) and register.
2. Once registered, go to [the kPAX repo](https://github.com/jsanchezramos/k-pax). This is the repo of the current stable branch of the kPAX project. Create a new branch from this one by forking it. That will be your work branch.
3. Install github (local) in your computer. Follow the instructions in [the github help page](http://help.github.com/win-set-up-git/). Do not forget to add your SSH key to github.
4. Clone the repo from the "Git bash" just installed, following [these instructions](http://help.github.com/fork-a-repo/) (notice that you only need to execute the first steps). This will bring a copy of the project to your hard disk allowing 
to work locally.
5. **Falta afegir la construcció del projecte amb mvn i la configuració de la base de dades**

# C. WAMP structure

1. Install a WAMP structure (e.g. WAMP, XAMPP, etc.).

# D. elgg code

1. Download elgg code (version 1.8.X) [from the elgg download page](http://www.elgg.org/download.php) and install it in your hard disk. 
2 Guardar su contenido en la carpeta www del servidor (wamp/xammp).
3 crear la base de datos elgg (vacia) http://locahost/phpmyadmin
= instalacion http://localhost/elgg
 1 activar rewritemodule en wampserver
 2 confirmnar en el archivo http.conf tener el AllowOverrride ALL
 3 ten en cuenta que elgg te pedira una carpeta contenedora para los temporales.
 4 Arrancar el wamp/xammp , una vez arrancado en el navegador ponemos localhost mas el nombre de la carpeta.
por ejemplo http://locahost/elgg
 5 copiar el contenido a la carpeta mod,s del proyecto elgg . Una vez copiado se activa desde administración.
 6 activar los modulos apiadmin 1.8b1, kpax y likes kpax, antes de activar likes kpax desactivar likes.
 

 