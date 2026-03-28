# Spring Boot + Docker — springdocker

Application Spring Boot conteneurisée avec Docker et connectée à une base de données MySQL.

---

## Prérequis

- Java 17+
- Maven
- Docker & Docker Desktop
- MySQL (local ou via Docker)

---

## Stack technique

| Composant       | Version         |
|-----------------|-----------------|
| Spring Boot     | 4.0.4           |
| Hibernate ORM   | 7.2.7.Final     |
| MySQL Connector | 9.6.0           |
| HikariCP        | 7.0.2           |
| Java            | 17 (conteneur)  |
| Base image      | eclipse-temurin:17-jdk-jammy |

---

## Configuration de la base de données

Dans `src/main/resources/application.properties` :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/docker_db?createDatabaseIfNotExist=true
spring.datasource.username=<username>
spring.datasource.password=<password>
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.open-in-view=false
```

> **Important :** Lorsque l'application tourne dans un conteneur Docker, remplacer `localhost` par le nom du service MySQL (ex : `mysql` si utilisé avec Docker Compose).

---

## Build du projet

```bash
mvn clean package
```

Le JAR est généré dans `target/springdocker-0.0.1-SNAPSHOT.jar`.

> Les tests nécessitent que MySQL soit accessible. Si ce n'est pas le cas, vous pouvez ignorer les tests :
> ```bash
> mvn clean package -DskipTests
> ```

---

## Lancement local (sans Docker)

```bash
java -jar target/springdocker-0.0.1-SNAPSHOT.jar
```

L'application est accessible sur : [http://localhost:8080](http://localhost:8080)

---

## Dockerfile

```dockerfile
FROM eclipse-temurin:17-jdk-jammy

WORKDIR /app

COPY target/springdocker-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

> **Note :** Le Dockerfile doit être créé dans un fichier nommé `Dockerfile` (sans extension). Les instructions Docker ne s'exécutent pas dans PowerShell directement.

---

## Build de l'image Docker

```bash
docker build -t ens/springdocker:1.0 .
```

Vérifier l'image créée :

```bash
docker images
```

---

## Lancer le conteneur

```bash
docker run -d -p 8080:8080 --name spring-app ens/springdocker:1.0
```

Consulter les logs :

```bash
docker logs -f spring-app
```

Arrêter et supprimer le conteneur :

```bash
docker stop spring-app
docker rm spring-app
```

---

## Problème connu : MySQL non accessible depuis le conteneur

Lorsque l'app tourne dans Docker, elle ne peut pas joindre `localhost:3306` (qui pointe vers le conteneur lui-même, pas la machine hôte).

**Solution recommandée — Docker Compose :**

Créer un fichier `docker-compose.yml` :

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: docker_db
    ports:
      - "3306:3306"

  spring-app:
    image: ens/springdocker:1.0
    container_name: spring-app
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/docker_db?createDatabaseIfNotExist=true
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root
    depends_on:
      - mysql
```

Démarrer les services :

```bash
docker-compose up -d
```

Consulter les logs :

```bash
docker-compose logs -f
```

Arrêter les services :

```bash
docker-compose down
```

---

## Publier l'image sur Docker Hub

```bash
# Tagger l'image
docker tag ens/springdocker:1.0 <votre-username>/springdocker:1.0

# Se connecter à Docker Hub
docker login

# Pousser l'image
docker push <votre-username>/springdocker:1.0
```

---

## Commandes utiles

```bash
# Lister les images
docker images

# Lister les conteneurs actifs
docker ps

# Inspecter les logs d'un conteneur
docker logs -f spring-app

# Supprimer une image
docker rmi ens/springdocker:1.0
```
