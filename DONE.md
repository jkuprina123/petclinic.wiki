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
- [ ] http://54.212.31.20:8080/