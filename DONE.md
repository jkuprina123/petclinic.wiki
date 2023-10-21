## _Infrastrukturas_ izveidošana
- [X] Izmantojot Terraform izveidot EC2 infrastruktūru, ar ssh piekļuvēm. Publisko un privāto tīklu.

[Terraform](https://github.com/jkuprina123/petclinic/tree/main/Terraforms)

- [X] Izveidot Terraform mapes struktūru (piem., "modules", "environments").

[Terraform](https://github.com/jkuprina123/petclinic/tree/main/Terraforms)

- [X] Izveidot dokumentāciju Terraform.
```bash
 terraform-docs markdown . > README.md
```

[Terraform](https://github.com/jkuprina123/petclinic/tree/main/Terraforms)

- [X] Izmantojot GitHub Actions izveidot S3.


[GitHub Actions file](https://github.com/jkuprina123/petclinic/actions/workflows/workflow.yml)

- [X] Veikt S3 bucket politikas konfigurēšanu, lai nodrošinātu piekļuves kontroli.

Izveidots hostings priekš index.html + tiesibas

- [X] Testi.

[GitHub Actions file](https://github.com/jkuprina123/petclinic/actions/workflows/workflow.yml)

**Testssss** sadaļā.

- [X]  Papildināt repozitoriju.

Papildināts ar Terraform mapi.
```bash
git clone ..
git add .
git commit -m "Terraforms"
git push
```

- [X] Wiki izveidot DONE page. Aprakstīt padarīto.
- [X] Izmantojot https://app.diagrams.net/ aprakstīt infrastruktūru. Bildes izvietot projekta Wiki.

## _Docker_ uzstādīšana
Uzdevuma ietvaros izveidots:
- [X] Installed using `apt`: https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
- [X] Outputs:
```
ubuntu@ip-172-31-64-72:~$ docker -v
Docker version 24.0.6, build ed223bc
ubuntu@ip-172-31-64-72:~$ sudo docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
- [X] Automatizēt uzstādīšanu izmantojot Github Actions. Lai vDocker** varetu tikt uzstādīts uz jebkura cita Jūsu EC2 servera.

## _Petclinic_ uzstādīšana
Uzdevuma ietvaros izveidots:
- [X] EC2 serveri pārvietojies uz home directory un izveidot Dockerfile.
- [X] Faila izvietot zemāk esošo kodu kuru papildināt ar:
- Image ar jdk 19 uz alpine 3.16 bazes.
-  Petclinic versions 5.3.22**

izlabotas versijas:
- FROM eclipse-temurin:17-jdk-alpine
- ENV PETCLINIC_VERSION=5.3.22

```Bash
RUN apk update && \
    apk add tar \
            wget
RUN wget -O petclinic.tar.gz "https://github.com/spring-petclinic/spring-framework-petclinic/archive/refs/tags/v${PETCL>    && tar -xzf petclinic.tar.gz \
&& rm -f petclinic.tar.gz
RUN apk del tar \
            wget

EXPOSE 8080
WORKDIR spring-framework-petclinic-${PETCLINIC_VERSION}
ENTRYPOINT ["./mvnw", "jetty:run-war"]
```
- [X] Uzbūvēt Docker image – petclinic<gorup_name> ar tag 1.0.0;
Build: docker build -t petclinic22:1.0.0 .

- [X] Esošajā image registry novilkt spring-framework-petclinic no oficiala springcommunity hub.
Official: docker pull springcommunity/spring-framework-petclinic

- [X] Izmantojot tikko uzbūvēto image, un paņemto no repozitorija palaist Petclinic konteineru aplikāciju. 
Sekot līdz aplikācijas uzstādīšanas var ar `docker log` komandu:
 ```
docker run -p 8080:8080 petclinic22:1.0.0
docker run -p 80:8080 springcommunity/spring-framework-petclinic
 ```
- [X] Piekļūsti abam aplikācijam izmantojot instances publisko IP adresi 
![image](https://github.com/jkuprina123/petclinic/assets/141766171/59a4b301-4c13-4bb4-b799-8d0189f813ac)
![image](https://github.com/jkuprina123/petclinic/assets/141766171/9bad2cc3-baca-4ee1-ba4d-247ba6ea2d37)
- [X]  Ievieto ekrānuzņēmumu ar Petclinic un IP wiki zem sadaļas DONE.
- [X] Automatizēt uzstādīšanas procesu ar GitHub actions.

## image kopešana
- [X] Pirms nosūtīšanas uz DockerHub, pārliecinieties, ka image ir pareizi marķēts un darbojas, izmantojot docker run.
- [X] https://hub.docker.com/ konta izveidot jaunu repozitoriju petclinic<gorup_name>  
- [X] Savā EC2 instancē pārsaukt petclinic<gorup_name>:1.0.0 Docker image uz <groupname>/petclinic:5.3.22.
Rename: docker image tag petclinic22:1.0.0 vasiliskovs/petclinic:5.3.22

- [X] Nosutit Docker image uz publisko DockerHub
  ```sh
  sudo docker login -u <DockerHubLietotajvards>/
  sudo docker push <DockerHubLietotajvards>/petclinic:5.3.0
  ```
```sh
docker login -u vasiliskovs
docker push vasiliskovs/petclinic:5.3.22
 ```
- [X] Ievieto ekrānuzņēmumu ar https://hub.docker.com/ wiki DONE lapa.

![image](https://github.com/jkuprina123/petclinic/assets/141766171/70ea83f1-b88d-4d5b-9780-fc7c3cbd7b7d)


## _image_ kopēšanā S3
- [X] Veikt image kopēšanu S3 bucket.   


## Petclinic uzstādīšana izmantojot pipelines


- [X]  Build Github runer puse. Pie izmaiņas kādā no koda branch.

- [X] Image push uz github vai S3repo pēc veiksmīgā build.

[Github Actions](https://github.com/DontForgetApp/dontforgetapp/actions/workflows/build_and_push.yml)
[Push here (Github)](https://github.com/DissaDis?tab=packages)
