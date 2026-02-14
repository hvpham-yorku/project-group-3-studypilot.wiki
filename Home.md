Welcome to the project-group-3-studypilot wiki!

# Getting Started
Welcome to the StudyPilot Wiki!

## ITR1 Features
- Login system
- Question repository
- Answer suggestions

## Project Overview

StudyPilot is a web-based academic workflow tool designed to support instructors by reducing repetitive administrative tasks. The system automatically generates course materials such as quizzes, assignments, surveys, and study guides from uploaded instructional content. It also manages student inquiries, reusing instructor-approved responses to ensure consistency.

Additionally, StudyPilot can create student groups, either randomly or based on survey responses, to facilitate collaboration and group work. The platform streamlines both course content management and student interaction, making academic workflows more efficient for instructors.


# StudyPilot — Run Guide (ITR1) for a Fresh Machine (Windows + Mac)

## Goal
These steps let anyone run the project on a **fresh computer** with only:
- **Compile / Build**
- **Run As…**

ITR1 uses a **stub (in-memory) database**, so **no PostgreSQL setup is required**.

---

## What You Need Installed 

### Required
- **Java JDK 17**
- **An IDE:** IntelliJ IDEA or VSCode (recommended) **or** Eclipse

---

## Project Layout (What You Should See)
Open the repository root folder:

```

studypilot/

```

You should see:

```

build.gradle
settings.gradle
gradlew
gradlew.bat
gradle/wrapper/
src/

```

Main source code folder:

```

src/main/java/com/studypilot/studypilot/

```

Packages in this project:

```

BusinessLogicLayer/
DataAccessLayer/
DomainModel/
GUILayer/

```

---

## Run Instructions (IntelliJ): Windows + Mac

### Step 1: Open the Project
1. Download/ Clone the repo 
2. Open IntelliJ.
3. Click **File → Open**
4. Select the `studypilot` folder (the one containing `build.gradle`)
5. If prompted, choose **Open as Gradle Project**

---

### Step 2: Set Java (JDK 17)
1. Go to **File → Project Structure**
2. Set:
   - **Project SDK = JDK 17**
   - **Language level = 17**

---

### Step 3: Compile (Build)
From the top menu:
- **Build → Build Project**

---

### Step 4 — Run (“Run As…” Equivalent)
1. In the project tree, go to:

```

src/main/java/com/studypilot/studypilot/

```

2. Find the main entry class (the file that contains):

```

public static void main(String[] args)

```

3. Right-click that file → **Run '<ClassName>'**

---

## Run Instructions (Eclipse): Windows + Mac

### Step 1: Import the Gradle Project
1. Open Eclipse.
2. Go to **File → Import**
3. Select **Gradle → Existing Gradle Project**
4. Choose the `studypilot` folder (the one containing `build.gradle`)
5. Finish import

---

### Step 2: Compile (Build)
1. Right click the project → **Gradle → Refresh Gradle Project**
2. Then from the menu: **Project → Clean…**
3. Ensure **Build Automatically** is enabled 

---

### Step 3 — Run (“Run As…”)
1. Navigate to:

```

src/main/java/com/studypilot/studypilot/

```

2. Find the main entry class (contains):

```

public static void main(String[] args)

```

3. Right-click the file → **Run As → Java Application**

---

## Stub Database (ITR1)

### What it means
ITR1 does **not REQUIRE** PostgreSQL, despite having been implemented with it by team members.

Instead, the program uses an **in memory repository** so the app runs instantly on any machine.

### Where it is in this repo
Stub database implementation:

```

src/main/java/com/studypilot/studypilot/DataAccessLayer/UserRepo.java

```

### Expected behavior
- Data is stored only while the program is running.
- Restarting the app resets the data.
- No DB credentials, ports, or setup steps are needed.

---

## Troubleshooting

### If Gradle dependencies don’t load
- IntelliJ: open the Gradle tool window → refresh/sync
- Eclipse: right click project → **Gradle → Refresh Gradle Project**

### If Java version errors appear
- Confirm **JDK 17** is selected in your IDE settings (Project SDK)

### If you can’t find the main class to run
Search for the file containing:

```

public static void main(String[] args)

```

That is the correct file to **Run As…**

---

## Summary (TA Checklist)
To run StudyPilot (ITR1) on a fresh machine:

1. Install **Java 17**
2. Open the `studypilot` folder as a **Gradle project**
3. **Build Project**
4. **Run As…** the class containing `main()`

No database setup required.
```






