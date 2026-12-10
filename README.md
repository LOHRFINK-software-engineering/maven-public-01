# Public Maven Repository (maven-public-01)

Zentrales öffentliches Maven-Repository für unsere Bibliotheken und Tools. Alle hier bereitgestellten Artefakte werden über GitHub Packages ausgeliefert.

> [!TIP]
> - Nur Binaries: Aus Gründen der Schlankheit enthalten die Releases in diesem Repository nur die kompilierten JAR-Artefakte (keine -sources.jar oder -javadoc.jar).
> - Support & Issues: Bitte melde Fehler oder Feature-Wünsche direkt an support@lohrfink.de

## Schnellstart: Artefakte einbinden

Da GitHub Packages für den Download von Maven-Artefakten grundsätzlich eine Authentifizierung verlangt (auch bei öffentlichen Repositories), ist eine einmalige Einrichtung in deiner lokalen Maven-Umgebung erforderlich.

### 1. GitHub Personal Access Token (PAT) erstellen

    1. Öffne auf GitHub: Settings → Developer settings → Personal access tokens → Tokens (classic).
    2. Klicke auf Generate new token (classic).
    3. Vergib einen Namen (z. B. maven-packages-read) und aktiviere ausschließlich den Scope read:packages.
    4. Kopiere das generierte Token.

### 2. Zugangsdaten in der settings.xml hinterlegen

Trage deinen GitHub-Benutzernamen und das Token in deine lokale Maven-Konfiguration unter ~/.m2/settings.xml (Windows: %USERPROFILE%\.m2\settings.xml) ein:

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <servers>
        <server>
            <id>github</id>
            <username>DEIN_GITHUB_USERNAME</username>
            <password>DEIN_PERSONAL_ACCESS_TOKEN</password>
        </server>
    </servers>
</settings>
```

### 3. Repository & Dependency im Projekt konfigurieren

Füge dieses Repository sowie die gewünschte Dependency in die pom.xml deines Projekts ein:
xml
```
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/lohrfink-software-engineering/maven-public-01</url>
    </repository>
</repositories>
```
```
<dependencies>
    <dependency>
        <groupId>DEINE.GROUP.ID</groupId>
        <artifactId>DEINE-ARTIFACT-ID</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```

## Verfügbare Pakete

Eine Übersicht aller veröffentlichten Artefakte und Versionen findest du direkt rechts unter Packages (bzw. auf der Packages-Übersichtsseite der Organisation).

Projekt / Modul	groupId	artifactId	Beschreibung
Beispiel-Projekt
	de.eureorga	beispiel-modul	Kurze Beschreibung des Moduls


