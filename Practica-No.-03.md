# Práctica No. 3

- Configuramos el **Webhook** entre **Jenkins** y **Gitea** según las indicaciones:

  - En **Gitea**, hacemos clic en **Settings**.
  - Luego vamos a **Webhooks** y hacemos clic en el botón de **Add Webhook**.
  - Colocamos en **Target URL** la siguiente URL: `http://jenkins.codigofacilito.local/gitea-webhook/post`
  - Hacemos clic en el botón de **Save**.
  - Para probar la comunicación, volvemos a entrar en el **Webhook** y damos clic en el botón de **Test Delivery**.
  - En **Jenkins**, entramos a nuestro **Job** y hacemos clic en **Configure** y hacemos clic en **Poll SCM**

- Luego cambiamos la versión de la `app` y subimos al **Git** los cambios para que se ejecute automáticamente el **Job**.

- Y revisamos luego del despliegue, que los cambios se hayan realizado efectivamente.
