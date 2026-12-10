# Talentime

Projet Angular avec un backend Spring Boot.

## Prerequis

- Node.js 20 ou une version compatible avec Angular 20
- npm
- Java 21
- PostgreSQL pour le backend

## Lancer le frontend

Depuis PowerShell :

```powershell
cd C:\EPSI\B1_2025-2026\TalenTimeProjetM1-B1\TalenTime\Front
npm install
npm start -- --host 0.0.0.0 --port 3000
```

Ouvre ensuite : http://localhost:3000

## Lancer le backend

Depuis PowerShell :

```powershell
cd C:\EPSI\B1_2025-2026\TalenTimeProjetM1-B1\TalenTime\Back
$env:JAVA_HOME="C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot"
$env:PATH="$env:JAVA_HOME\bin;$env:PATH"
.\mvnw.cmd spring-boot:run
```

Le backend utilise Java 21 et Spring Boot. Il demarrera sur http://localhost:8080 apres configuration de PostgreSQL.

## Configuration PostgreSQL

Ajoute dans `Back/src/main/resources/application.properties` :

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/talentime
spring.datasource.username=TON_UTILISATEUR
spring.datasource.password=TON_MOT_DE_PASSE
spring.jpa.hibernate.ddl-auto=update
```

Remplace les identifiants par ceux de PostgreSQL.
