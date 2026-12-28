# Hello Java

A small program built to verify a JDK installation and Java environment setup.

## 1. Install the JDK
Download the latest LTS JDK installer for your system from https://adoptium.net and run it.

## 2. Configure the environment

**Windows:** in the installer, enable "Set JAVA_HOME variable" and "Add to PATH". To set them manually, open *Edit the system environment variables*, create `JAVA_HOME` pointing to the JDK folder, and add `%JAVA_HOME%\bin` to `Path`.

**macOS:** add this line to `~/.zshrc`:

    export JAVA_HOME=$(/usr/libexec/java_home)

**Linux:** add these lines to `~/.bashrc`, using your JDK folder:

    export JAVA_HOME=/path/to/jdk
    export PATH="$JAVA_HOME/bin:$PATH"

## 3. Verify
Open a new terminal and run:

    java -version
    javac -version
    echo %JAVA_HOME%     (Windows Command Prompt)
    echo $JAVA_HOME      (macOS / Linux)

## 4. Run the project

    javac Main.java
    java Main

## 5. Screenshots

![Versions](screenshots/01-versions.png)
![JAVA_HOME](screenshots/02-java-home.png)
![Program output](screenshots/03-run.png)

## Security
This project needs no passwords or API keys. `.env` files are excluded through `.gitignore`.
