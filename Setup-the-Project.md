# Import using CodeAssist
iMeets was build, and created using CodeAssist software, to import it you need to have installed CodeAssist on your device and must be the latest version as always.

### Importing & Setup Process

1. Download or Clone iMeets repo.
2. After you've done. Extract the files.
3. Open CodeAssist and select Project Path.
4. Choose the project where you have extracted the iMeets contents.
5. You will see the list of project in CodeAssist home page.
6. Select the iMeets on the list.
7. Open the project.
8. Wait until the indexing is finished.
9. Test the project.
10. Run, and build the project by clicking the run button on the top.

### Configuration Files
| File name       | Required | Description |
|  -------------- | -------- | ----------- |
| app-config.json |  yes     | This file is the main configuration of the project used by CodeAssist. This file contains the package name, version, and project config of iMeets. |
| libraries.json  |  yes     | ```libraries.json``` contains all libraries used by iMeets since CodeAssist doesnt used Gradle, this file is used to. |

### Firebase Configuration
iMeets repository doesn't include ```google-services.json``` file. You need to create a new Firebase project, and enable Authentication, Firestore, Cloud Storage, Analytics, Remote Config, Cloud Messaging, and Dynamic Links. Also, the App Check. Add SHA-256 of the app to App Check Dashboard. Download ```google-services.json``` file, and copy and paste to your project inside /app/*.
> (asterisk) where your file will be added.