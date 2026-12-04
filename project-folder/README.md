# Facebook-Style Static Website — Maven + Jenkins

A simple responsive social-network landing page built with HTML, CSS and a small JavaScript form demo. Maven packages the site as a WAR file, and Jenkins builds and archives it.

> This is an educational Facebook-inspired demo, not an official Facebook product. Login and sign-up are front-end demonstrations only; no credentials or form data are sent or stored.

## Project structure

```text
Facebook-Static-Web-Jenkins/
├── src/
│   └── main/
│       └── webapp/
│           ├── index.html
│           └── css/
│               └── style.css
├── pom.xml
├── Jenkinsfile
├── README.md
└── .gitignore
```

## Requirements

- Git
- JDK 17 (or a compatible installed JDK)
- Maven 3.8+
- Jenkins with Pipeline and Git plugins

## Run locally

```bash
mvn clean package
```

The generated artifact is:

```text
target/facebook-static-web.war
```

You can also preview the page by opening `src/main/webapp/index.html` in a browser.

## Push to GitHub

Create an empty GitHub repository, then run these commands from the project directory:

```bash
git init
git add .
git commit -m "Add static website Maven project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Facebook-Static-Web-Jenkins.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Jenkins setup

1. Install the Jenkins **Pipeline** and **Git** plugins.
2. In **Manage Jenkins → Tools**, add:
   - JDK installation named `JDK17`
   - Maven installation named `Maven3`
3. Create **New Item → Pipeline**.
4. Select **Pipeline script from SCM**.
5. Choose **Git**, enter your repository URL, and set the script path to `Jenkinsfile`.
6. Save and select **Build Now**.

The pipeline checks out the repository, runs `mvn -B clean package`, and archives `target/*.war`.

### Jenkins agent note

The Jenkins agent must have a Unix-like shell for the `sh` steps in this Jenkinsfile. For a Windows agent, replace `sh` with `bat` commands.

## Important

This project creates a WAR package. To publish it on a server, configure a deployment stage and a compatible application server such as Apache Tomcat. The current pipeline only builds and archives the WAR; it does not deploy it.
