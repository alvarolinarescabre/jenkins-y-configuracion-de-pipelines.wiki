# Práctica No. 3

- Configuramos el **Webhook** entre **Jenkins** y **Gitea** según las indicaciones:

  1. En **Gitea**, hacemos clic en **Settings**.
  2. Luego vamos a **Webhooks** y hacemos clic en el botón de **Add Webhook**.
  3. Colocamos en **Target URL** la siguiente URL: `http://jenkins.codigofacilito.local/gitea-webhook/post`
  4. Hacemos clic en el botón de **Save**.
  5. Para probar la comunicación, volvemos a entrar en el **Webhook** y damos clic en el botón de **Test Delivery**.
  6. En **Jenkins**, entramos a nuestro **Job** y hacemos clic en **Configure** y hacemos clic en **Poll SCM**

- Luego cambiamos la versión de la `app` y subimos al **Git** los cambios para que se ejecute automáticamente el **Job**.

- Y revisamos luego del despliegue, que los cambios se hayan realizado efectivamente.
