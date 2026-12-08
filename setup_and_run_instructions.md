# Setup & Execution Guide: Student Attendance Tracker

## Software Requirements
Before running the project, ensure the following tools are installed:

1. **Java Development Kit (JDK) 17 or higher (JDK 21 LTS recommended)**
   * **Download:** [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) or [Eclipse Temurin (OpenJDK)](https://adoptium.net/)
   * Verify installation in a terminal / command prompt:

         java -version
         javac -version

2. **JavaFX SDK (Version 17 or 21, matching your JDK version)**
   * Since Java 11, JavaFX is decoupled from the JDK and must be downloaded separately.
   * **Download:** [Gluon JavaFX Downloads](https://gluonhq.com/products/javafx/)
   * **Installation:** Extract the `.zip` to a permanent folder (e.g., `C:\javafx-sdk-21` on Windows or `/usr/local/javafx-sdk-21` on Linux/macOS).

3. **Code Editor or IDE (choose one)**
   * **IntelliJ IDEA Community Edition** (recommended for easy JavaFX setup)
   * **Eclipse IDE for Java Developers**
   * **Visual Studio Code** (with the *Extension Pack for Java*)

## Project Directory Setup
Create a folder named `AttendanceTracker` and place the two Java source files in it:

    AttendanceTracker/
    ├── AttendanceRecord.java
    └── AttendanceApp.java

*(Note: `attendance.csv` is created automatically in the folder you run the program from, the first time you add a task.)*

## Running the Project (Method A: Command Line / Terminal)

**Step 1: Open Terminal / Command Prompt** and go to the project folder:

    cd path/to/AttendanceTracker

**Step 2: Compile the source files**
Replace the path with the `lib` folder of your extracted JavaFX SDK.

*Windows (Command Prompt / PowerShell):*

    javac --module-path "C:\javafx-sdk-21\lib" --add-modules javafx.controls AttendanceRecord.java AttendanceApp.java

*Linux / macOS:*

    javac --module-path /usr/local/javafx-sdk-21/lib --add-modules javafx.controls AttendanceRecord.java AttendanceApp.java

**Step 3: Run the application**

*Windows:*

    java --module-path "C:\javafx-sdk-21\lib" --add-modules javafx.controls AttendanceApp

*Linux / macOS:*

    java --module-path /usr/local/javafx-sdk-21/lib --add-modules javafx.controls AttendanceApp

## Running the Project (Using IntelliJ IDEA)

1. Open IntelliJ IDEA → **New Project** → select **Java** (not the Maven/Gradle JavaFX template).
2. Copy `AttendanceRecord.java` and `AttendanceApp.java` into the `src` folder.
3. Add the JavaFX library:
   * **File → Project Structure → Libraries**
   * Click **`+` → Java**, browse to the JavaFX SDK **`lib`** folder, click **OK**.
4. Configure VM options:
   * **Run → Edit Configurations → Modify options → Add VM options**
   * Paste (update the path for your system):

         --module-path "C:\javafx-sdk-21\lib" --add-modules javafx.controls

5. Click **Apply → OK**, then press the green **Run** button on `AttendanceApp.java`.

## Troubleshooting
* **"JavaFX runtime components are missing"** – the `--module-path` / `--add-modules` options are missing or the path is wrong.
* **"package javafx... does not exist"** – JavaFX `lib` folder was not added to the project libraries.
* **Table is empty after restart** – run the program from the same folder every time so it finds `attendance.csv`.
