# Disease Detection System — Java

An academic Java application structured as a Maven project. The repository includes disease-related data files, user/admin data files, and a nested source project.

## Technology
- Java
- Apache Maven
- Object-oriented programming

## Project Layout
- `Diseases_Detection_System/pom.xml` — Maven build configuration
- `Diseases_Detection_System/src/` — Java source code
- `Diseases_Detection_System/diseaseInfo.dat` and `diseases.dat` — application data files
- `Diseases_Detection_System/users.dat`, `users.txt`, `admins.txt` — user/admin-related data files

## Build
```bash
git clone https://github.com/nurul-00/OOP-Project-Disease-Detection-System-.git
cd OOP-Project-Disease-Detection-System-/Diseases_Detection_System
mvn clean package
```

Run the generated artifact according to the main class and packaging configured in `pom.xml`.

## Security Notice
The repository contains user/admin-related files. Do not put real credentials, passwords, or personal information in committed data files. Review authentication and data handling before using the project beyond a classroom demonstration.

## Status
Educational OOP project. Confirm disease-detection logic and supported workflows from the source code. No license is currently specified.
