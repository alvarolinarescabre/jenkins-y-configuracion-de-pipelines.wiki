# Instalación del Entorno

- Clonamos el repo de **GitHub** del curso con el siguiente comando:
```bash
$ git clone https://github.com/alvarolinarescabre/hello-python.git
```

- Entramos al directorio del curso y eliminamos el directorio `.git`:
```bash
$ cd hello-python/
$ rm -rf .git/
```

- Instalaremos **minikube** según las siguientes [instrucciones](https://minikube.sigs.k8s.io/docs/start/).

- Ahora instalamos en nuestro equipo **kubectl**, según las siguientes [instrucciones](https://kubernetes.io/docs/tasks/tools/#kubectl).

- Después instalamos **Helm** según las siguientes [instrucciones](https://helm.sh/docs/intro/install/#through-package-managers).

- Agregamos los siguientes repo de **Helm**:
   - [**Gitea**](https://gitea.com/gitea/helm-chart#installing)
   - [**Jenkins**](https://github.com/jenkinsci/helm-charts?tab=readme-ov-file#usage)
   - [**Nginx**](https://github.com/nginxinc/helm-charts?tab=readme-ov-file#add-repository)

- Actualizamos los repo **Helm** con el siguiente comando:
```bash
$ helm repo update
```

- Creamos los certificados para `codigofacilito.local` con la herramienta de [mkcert](https://github.com/FiloSottile/mkcert).
```bash
$ mkcert -key-file key.pem -cert-file cert.pem codigofacilito.local *.codigofacilito.local
```

- Configuramos **minikube** según las siguientes opciones:
```bash
$ minikube config set cpus 4
$ minikube config set memory 8192
$ minikube config set insecure-registry git.codigofacilito.local
```

- Iniciamos **minikube** con el siguiente comando:
```bash
$ minikube start
```

- Agregamos los certificados creados anteriormente a **Kubernetes** con el siguiente comando:
```bash
$ kubectl -n kube-system create secret tls mkcert --key key.pem --cert cert.pem
```

- Habilitamos el **Ingress Controller Nginx** en **minikube**, más información [aquí](https://minikube.sigs.k8s.io/docs/tutorials/custom_cert_ingress/):
```bash
$ minikube addons configure ingress - (Cómo parámetro colocamos: kube-system/mkcert)
$ minikube addons enable ingress
```

- Una vez iniciado el **minikube**, aplicamos las plantillas de **ServiceAccounts**, **ClusterRole** y **ClusterRoleBinding** de **Kubernetes**, para que **Jenkins** pueda desplegar la aplicación en el cluster, en el **Namespace** `default`; para ello ejecutamos el siguiente comando:
```bash
$ kubectl apply -f k8s/jenkins-cluster-role.yaml
```

- Y también para los certificados de `codigofacilito.local` de **Jenkins** creamos un **Volume**; para ello ejecutamos el siguiente comando:
```bash
$ kubectl apply -f k8s/jenkins-ca-pvc.yaml
```

- Ahora vamos a instalar **Jenkins** por medio del comando `helm` y pasando los valores pre-configurados para el curso con **minikube**:
```bash
$ helm upgrade --install jenkins jenkins/jenkins -n jenkins -f helm/jenkins-values.yaml --create-namespace
```

- Luego instalamos **Gitea** por medio del comando `helm` y pasando los valores pre-configurados para el curso con **minikube**:
```bash
$ helm upgrade --install gitea gitea-charts/gitea -n gitea -f helm/gitea-values.yaml --create-namespace
```

- Obtenemos la dirección IP de **minikube** con el siguiente comando:
```bash
$ minikube ip
```

- Editamos el fichero **hosts** de nuestro equipo para agregar la siguiente dos (2) líneas al final del archivo:
    - **Windows:** 
      ```cmd
      $ notepad C:\Windows\System32\Drivers\etc\hosts
      ```

    - **macOS:**
      ```bash
      $ sudo nano /private/etc/hosts
      ```

    - **Linux:**
      ```bash
       $ sudo nano /etc/hosts
      ```
     - Y agregamos las siguientes tres (3) líneas, colocando cómo IP la obtenida por medio del comando `minikube ip`:
       ```bash
        <ip-de-minikube>   git.codigofacilitio.local
        <ip-de-minikube>   jenkins.codigofacilitio.local
        <ip-de-minikube>   hello.codigofacilito.local
       ```

- Obtenemos y guardamos para **minikube** el Certificado CA de `git.codigofacilito.local`:
```bash
$ openssl s_client -showcerts -connect git.codigofacilito.local:443 < /dev/null | openssl x509 -outform PEM > $HOME/.minikube/certs/rootCA-key.pem
```

- Y reiniciamos **minikube**, más información [aquí](https://minikube.sigs.k8s.io/docs/handbook/untrusted_certs/):
```bash
$ minikube stop
$ minikube config set EmbedCerts true
$ minikube start
```

- En nuestro navegador abrimos la dirección del **Jenkins**: <a href="https://jenkins.codigofacilitio.local/" target="_blank">https://jenkins.codigofacilitio.local</a> y entramos utilizando el siguiente usuario y password:
```bash
Username: admin
Password: Abc123***
```

- Entramos al **Gitea**: <a href="https://git.codigofacilitio.local/" target="_blank">https://git.codigofacilitio.local</a> y creamos un repo llamado `hello-python`:

- Subimos el código anteriormente descargado de **GitHub** al repo **Gitea**.

  > **NOTA:** Las credenciales de **Gitea** son las mismas que las de **Jenkins**.