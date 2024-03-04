# Práctica No. 2

- Configuramos el **Jenkins Job** del tipo **Pipeline** según las indicaciones:

  - En **Description** colocamos `Hello Python CI/CD`
  - Luego Piepliene -> Definition -> SCM, seleccionamos **Git**
  - Configuramos el **Repository URL** con `https://git.codigofacilito.local/git_admin/hello-python.git`
  - Para las credenciales las creamos en el botón de **+Add**.
  - Una vez allí las creamos del tipo **Global credentials** y rellenamos según lo siguiente:
    ```bash  
      Username: git_admin
      Password: Abc123***
      ID: git_login
      Description: Git Login
    ```
  - Luego de dar al botón de **Add**, seleccionamos las credenciales creadas.
  - En **Branch Specifier** cambiamos de `master` a `main`.
  - Para finalizar hacemos clic en el botón de **Save**. 

- Ahora vamos a ejecutar el **Job** y para ello hacemos clic en **Build Now**.

- Luego de que se ejecuté el **Jenkins Job**, vamos a: `http://hello.codigofacilito.local/` para verificar que la aplicación ha sido desplegada correctamente en nuestro **Kubernetes**.

- Para utilizar la aplicación seguir las instrucciones de la misma.
