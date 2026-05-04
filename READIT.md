compterendu de mini projet 
1- redaction d'un dockerfile ou on a monte un dossier volume [/data]
puis creation dune image [docker build -t api_image:v1 .]
lancer un container apartir de cette image avec precesion de volume ou on donne le fichier .json a monter sur /data/
[docker run -d \                                                          
  -p 5000:5000 \
  --name api_container \
  -v $(pwd)/student_age.json:/data/student_age.json \
  api_image:v1
]
apres on testé [curl -u toto:python http://localhost:5000/pozos/api/v1.0/get_student_ages]

2 eme partie on rediger un dockercompose.yml sans volume a declarer 
puis le lancer par [docker compose up -d]

3 eme partie registry privé :

3.1. Créer un réseau
[docker network create eazy]
3.2. Lancer le registry
[docker run -d \
  -p 5001:5000 \
  --net eazy \
  --name registry-eazy \
  registry:2.8.1]
3.3. Lancer l’UI
[docker run -d \
  -p 8090:80 \
  --net eazy \
  -e NGINX_PROXY_PASS_URL=http://registry-eazy:5000 \
  -e DELETE_IMAGES=true \
  -e REGISTRY_TITLE=eazytraining \
  --name frontend-eazy \
  joxit/docker-registry-ui:2]
3.4. Push image
[docker tag api_image:v1 localhost:5001/simple_api:v1
docker push localhost:5001/simple_api:v1]
3.5.pour tester est ce que le poush est fait
[curl http://localhost:5001/v2/_catalog]

puis on commit et on push 

4. Conclusion

Le projet permet :

création d’une API Flask conteneurisée
orchestration avec Docker Compose
mise en place d’un registry privé
gestion des images Docker
interface web pour visualisation des repositories
