```text
📦 project-group-3-studypilot
 ┣ 📂docs
 ┣ 📂studypilot
 ┃ ┣ 📂gradle
 ┃ ┃ ┗ 📂wrapper
 ┃ ┃   ┣ gradle-wrapper.jar
 ┃ ┃   ┗ gradle-wrapper.properties
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂main
 ┃ ┃ ┃ ┣ 📂java
 ┃ ┃ ┃ ┃ ┗ 📂com
 ┃ ┃ ┃ ┃   ┗ 📂studypilot
 ┃ ┃ ┃ ┃     ┗ 📂studypilot
 ┃ ┃ ┃ ┃       ┣ 📂BusinessLogicLayer
 ┃ ┃ ┃ ┃       ┃ ┣ Authentication.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseService.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationAlgorithmService.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationService.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentPortalService.java
 ┃ ┃ ┃ ┃       ┃ ┗ TeamHealthService.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂Configuration
 ┃ ┃ ┃ ┃       ┃ ┗ SecurityConfig.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂DataAccessLayer
 ┃ ┃ ┃ ┃       ┃ ┣ CourseEnrollmentRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationActivityRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationSkillOptionRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationTopicOptionRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentGroupPreferencesRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamHealthCheckinRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ UserRepo.java
 ┃ ┃ ┃ ┃       ┃ ┗ WeeklySurveyRepo.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂DomainModel
 ┃ ┃ ┃ ┃       ┃ ┣ Course.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseEnrollement.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseFormationActivity.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseFormationSkillOption.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseFormationTopicOption.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentGroupPreference.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamHealthCheckin.java
 ┃ ┃ ┃ ┃       ┃ ┣ User.java
 ┃ ┃ ┃ ┃       ┃ ┗ WeeklySurvey.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂GUILayer
 ┃ ┃ ┃ ┃       ┃ ┣ AuthenticationController.java
 ┃ ┃ ┃ ┃       ┃ ┣ CreateCourseForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ CreateGroupFormationForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationController.java
 ┃ ┃ ┃ ┃       ┃ ┣ LandingController.java
 ┃ ┃ ┃ ┃       ┃ ┣ LoginForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ ProfessorHomeController.java
 ┃ ┃ ┃ ┃       ┃ ┣ RegisterForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ SidebarPagesController.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentGroupPreferenceForm.java
 ┃ ┃ ┃ ┃       ┃ ┣StudentHomeController.java
 ┃ ┃ ┃ ┃       ┃ ┣StudentJoinCourseForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ SettingsController.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamHealthController.java
 ┃ ┃ ┃ ┃       ┃ ┗ StudypilotApplication.java
 ┃ ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ 
 ┃ ┃ ┗ 📂test
 ┃ ┃   ┗ 📂java
 ┃ ┃     ┗ 📂com
 ┃ ┃       ┗ 📂studypilot
 ┃ ┃         ┗ 📂studypilot
 ┃ ┃           ┣ AuthenticationControllerTests.java
 ┃ ┃           ┣ AuthenticationTests.java
 ┃ ┃           ┣ AvailabilityServiceTest.java
 ┃ ┃           ┣ CourseRepoTest.java
 ┃ ┃           ┣ CourseServiceTest.java
 ┃ ┃           ┣ GroupFormationServiceTest.java
 ┃ ┃           ┣ LandingControllerTests.java
 ┃ ┃           ┣ LoginFormTests.java
 ┃ ┃           ┣ ProfessorHomeControllerTests.java
 ┃ ┃           ┣ RegisterFormTests.java
 ┃ ┃           ┣ StudentHomeControllerTests.java
 ┃ ┃           ┣ StudentPortalServiceTest.java
 ┃ ┃           ┣ StudypilotApplicationTests.java
 ┃ ┃           ┣ TeamHealthServiceTest.java
 ┃ ┃           ┣ UserRepoTest.java
 ┃ ┃           ┗ UserTests.java
 ┣ .gitattributes
 ┣ .gitignore
 ┣ build.gradle
 ┣ gradlew
 ┣ gradlew.bat
 ┣ HELP.md
 ┣ settings.gradle
 ┣ tailwind.config.js
 ┣ Planning_Document.pdf
 ┗ README.md

```

SKETCH:
[Sketch.pdf](https://github.com/user-attachments/files/25309191/Sketch.pdf)


![alt](https://github.com/user-attachments/files/25309191/Sketch.pdf))