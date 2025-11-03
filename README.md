# 1. Compila tu proyecto Firmador
mvn clean package
# 2. Crea el directorio para los archivos de la imagen
mkdir -p target/dependency

# 3. Compila la imagen
podman build -t obper-firmador-mh .


# obper-firmador-mhcargar firmador en podman o docker

{podman|docker}  load -i obper-firmador-mh.tar

{podman|docker} run -d --replace --name firmador --restart always  -p 8113:8113   -v {ruta donde se encuentran los certificados}:/opt/certificados   obper-firmador-mh

