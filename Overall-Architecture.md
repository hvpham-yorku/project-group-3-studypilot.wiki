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
 ┃ ┃ ┃ ┃       ┃ ┣ AvailabilityService.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseService.java
 ┃ ┃ ┃ ┃       ┃ ┣ CouseTimeSlotService.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationAlgorithmService.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationService.java
 ┃ ┃ ┃ ┃       ┃ ┣ OpenAiGroupSortingService.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentPortalService.java
 ┃ ┃ ┃ ┃       ┃ ┗ TeamHealthService.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂Configuration
 ┃ ┃ ┃ ┃       ┃ ┗ SecurityConfig.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂DataAccessLayer
 ┃ ┃ ┃ ┃       ┃ ┣ AvailabilityRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseEnrollmentRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseTimeSlotRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ FormedGroupMemberRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ FormedGroupRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationActivityRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationSkillOptionRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationTopicOptionRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentGroupPreferencesRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ SurveyQuestionOptionRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ SurveryQuestionRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ SurveyResponseRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamHealthCheckinRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamMemberRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamRepo.java
 ┃ ┃ ┃ ┃       ┃ ┣ UserRepo.java
 ┃ ┃ ┃ ┃       ┃ ┗ WeeklySurveyRepo.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂DomainModel
 ┃ ┃ ┃ ┃       ┃ ┣ Availability.java
 ┃ ┃ ┃ ┃       ┃ ┣ Course.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseEnrollement.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseTimeSlot.java
 ┃ ┃ ┃ ┃       ┃ ┣ FormedGroup.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationActivity.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationSkillOption.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationTopicOption.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentGroupPreference.java
 ┃ ┃ ┃ ┃       ┃ ┣ SurveyQuestion.java
 ┃ ┃ ┃ ┃       ┃ ┣ SurveryQuestionOption.java
 ┃ ┃ ┃ ┃       ┃ ┣ SurveyResponse.java
 ┃ ┃ ┃ ┃       ┃ ┣ Team.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamHealthCheckin.java
 ┃ ┃ ┃ ┃       ┃ ┣ TeamMember.java
 ┃ ┃ ┃ ┃       ┃ ┣ User.java
 ┃ ┃ ┃ ┃       ┃ ┗ WeeklySurvey.java
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃       ┣ 📂GUILayer
 ┃ ┃ ┃ ┃       ┃ ┣ AuthenticationController.java
 ┃ ┃ ┃ ┃       ┃ ┣ AvailabilityForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ CourseTimeSlotForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ CreateCourseForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ CreateGroupFormationForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ GroupFormationController.java
 ┃ ┃ ┃ ┃       ┃ ┣ LandingController.java
 ┃ ┃ ┃ ┃       ┃ ┣ LoginForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ ProfessorHomeController.java
 ┃ ┃ ┃ ┃       ┃ ┣ RegisterForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ SidebarPagesController.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentAvailabilityController.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentController.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentGroupPreferenceForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentHomeController.java
 ┃ ┃ ┃ ┃       ┃ ┣ StudentJoinCourseForm.java
 ┃ ┃ ┃ ┃       ┃ ┣ SettingsController.java
 ┃ ┃ ┃ ┃       ┃ ┗ TeamHealthController.java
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