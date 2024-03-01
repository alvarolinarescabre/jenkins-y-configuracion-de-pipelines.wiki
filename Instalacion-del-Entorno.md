# Instalación del Entorno

- Clonamos el repo de **GitHub** del curso con el siguiente comando:
```bash
$ git clone https://github.com/alvarolinarescabre/hello-python.git
```
- Entramos al directorio del curso:
```bash
$ cd hello-python/
```
- Instalaremos **minikube** según las siguientes [instrucciones](https://minikube.sigs.k8s.io/docs/start/).
- Ahora instalamos en nuestro equipo **kubectl**, según las siguientes [instrucciones](https://kubernetes.io/docs/tasks/tools/#kubectl).
- Después instalamos **Helm** según las siguientes [instrucciones](https://helm.sh/docs/intro/install/#through-package-managers).
- Agregamos los repo de **Helm** de [**Bitnami**](https://charts.bitnami.com/), [**Jenkins**](https://github.com/jenkinsci/helm-charts?tab=readme-ov-file#usage) y [**Nginx**](https://github.com/nginxinc/helm-charts?tab=readme-ov-file#add-repository).
- Actualizamos los repo **Helm** con el siguiente comando:
```bash
$ helm repo update
```
- Iniciamos **minikube** con el siguiente comando:
```bash
$ minikube start --memory 8192 --cpus 4
```
- Habilitamos el **Ingress Controller Nginx** en **minikube** con el siguiente comando:
```bash
$ minikube addons enable ingress
```
- Ahora vamos a instalar **Jenkins** por medio del comando `helm` y pasando los valores pre-configurados para el curso con **minikube**:
```bash
$ helm upgrade --install jenkins jenkins/jenkins -n jenkins -f helm/jenkins-values.yaml --create-namespace
```
- Obtenemos la dirección IP de **minikube** con el siguiente comando:
```bash
$ minikube ip
```
- Editamos el fichero **hosts** de nuestro equipo para agregar la siguiente dos (2) líneas al final del archivo:
    - **Windows:** 
      ```cmd
      C:\ notepad C:\Windows\System32\Drivers\etc\hosts
      ```

    - **macOS:**
      ```bash
      $ sudo nano /private/etc/hosts
      ```

    - **Linux:**
      ```bash
       $ sudo nano /etc/hosts
      ```
     - Y agregamos las siguientes dos (2) líneas, colocando cómo IP la obtenida por medio del comando `minikube ip`:
       ```bash
        <ip-de-minikube>   jenkins.codigofacilitio.local
        <ip-de-minikube>   hello.codigofacilito.local
       ```
- Una vez iniciado el **minikube**, aplicamos las plantillas de **ServiceAccounts**, **ClusterRole** y **ClusterRoleBinding** de **Kubernetes**, para que **Jenkins** pueda desplegar la aplicación en el cluster, para ello ejecutamos el siguiente comando:
```bash
$ kubectl apply -f k8s/jenkins-cluster-role.yaml
```
- En nuestro navegador abrimos la dirección del **Jenkins**: `http://jenkins.codigofacilitio.local` y entramos utilizando el siguiente usuario y password:
```bash
Username: admin
Password: Abc123***
```
