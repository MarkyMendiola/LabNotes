# Lab PC Tracker

A Windows desktop app for tracking the PCs in the school's computer labs: which PCs are working, which labs are booked, and which PCs have reported problems.

## Members

* Custodio, Gabriel C.
* Fernandez, Florence I.
* Manual, Joko Mcklien E.
* Mendiola, Marky Charles P.
* Olayvar, Daren Steven B.

## Features

* **Splash screen and login:** a loading bar opens the app, then teachers log in with their full name and password.
* **Main dashboard:** shows a welcome message, the teacher's next class (date, time and lab), and the lab with the most broken PCs.
* **Computer Labs:** pick a lab to see its PCs colored by status (Available, Faulty or Broken) with the total, available and broken counts.
* **PC page:** shows the PC's installed software and its issue logs. A teacher can report an issue (Faulty for a software problem, Broken for a hardware problem) and later mark it fixed.
* **Book a Lab:** pick a date (the next 14 days), a start and end time (every 30 minutes) and, if needed, a software. Each lab card shows Available, In Use or No software, and a free lab can be booked with a subject and section.
* **Schedule:** a table of the logged-in teacher's bookings (day, subject, section, time and lab).
* **Automatic issue logs:** a PC that is already Faulty or Broken when the app starts gets an issue log.
* **Set operations (discrete math):** free labs are all labs minus booked labs (set difference). Bookable labs are the free labs that also have the chosen software (set intersection).
* **Sample data:** the first run creates the database with 3 teachers, 5 labs with 25 PCs each, 16 software and 10 class schedules.

## Requirements

* Windows 10 or 11 (the app is a Windows Forms app).
* [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) to build and run the project.
* SQL Server Express LocalDB with the default `MSSQLLocalDB` instance. It can be installed with SQL Server Express.
* An internet connection the first time you build, so NuGet can download Microsoft.Data.SqlClient.
* Visual Studio with the .NET desktop development workload (optional, you can also use the command line).
* The project folder must be at `C:\LabNotes\LabNotes`. The login screen loads its side image from this fixed path (`LogIn.Designer.cs`), so the app fails to open the login screen if the folder is somewhere else.

## How to Run

1. Install the requirements above.
2. Put the project at `C:\LabNotes\LabNotes`. The `LabNotes` folder is the one that contains `LabNotesPCTracker.csproj`, `database` and `src`.
3. Start the app in one of these ways:
   * **Visual Studio:** open `LabNotesPCTracker.csproj` and press **F5**.
   * **Command line:** open a terminal in `C:\LabNotes\LabNotes` and run `dotnet run`.
4. On the first run the app creates the `MyDb` database and fills it from `database/schema.sql`. Wait for the splash screen to finish loading.
5. Log in with one of the sample accounts:

   | Full name          | Password   |
   |--------------------|------------|
   | Bill Bernando      | `bill123`  |
   | John Christian Lor | `john123`  |
   | Dennis Nava        | `dennis123`|

**Reset the data:** the schema only runs when `MyDb` does not exist yet. To start over, delete the `MyDb` database from `(localdb)\MSSQLLocalDB` (for example in SQL Server Management Studio) and run the app again.

**If you see "Could not open the database":** LocalDB is not installed or not running. Install it and try again.

## Project Structure

```
LabNotes/
├── LabNotesPCTracker.csproj   # Project file
├── database/
│   └── schema.sql             # Table definitions, run the first time the app starts
└── src/
    ├── main.cs                # Entry point and small helpers shared by every screen
    ├── constants.cs           # Database name, PC status names, app title
    ├── backend/
    │   ├── db.cs              # Connects to LocalDB, creates MyDb and its tables if missing
    │   ├── auth.cs            # Login check and the current user
    │   ├── computers.cs       # Labs, PC status, installed software
    │   ├── schedules.cs       # Bookings, booked labs, next class
    │   ├── reports.cs         # Issue logs: report an issue, mark it fixed
    │   └── logic.cs           # Set difference and intersection
    └── frontend/
        ├── login/
        │   ├── Splashscreen.cs   # Loading screen with a progress bar
        │   ├── LogIn.cs          # Login screen
        │   └── LogInWindow.cs    # Older login form (not opened by the app now)
        └── dashboard/
            ├── MainWindow.cs     # Main window that holds the other screens
            ├── Lab.cs            # PCs of one lab, colored by status
            ├── Schedule.cs       # The teacher's bookings
            ├── Booklab.cs        # Book a lab by date, time and software
            ├── PC.cs             # One PC button on the Lab screen
            ├── PCpage.cs         # One PC's installed software and issue report
            └── Resources/        # Images used by the screens
```

### Libraries, frameworks and tools

1. **.NET 10** (target framework `net10.0-windows` in `LabNotesPCTracker.csproj`): the platform the app is built and run on.
   Microsoft, Download .NET 10.0: https://dotnet.microsoft.com/en-us/download/dotnet/10.0

2. **Windows Forms** (all screens in `src/frontend/`): the UI framework. The `*.Designer.cs` and `*.resx` files are generated by the Windows Forms Designer in Visual Studio.
   Microsoft Learn, Desktop Guide for Windows Forms: https://learn.microsoft.com/en-us/dotnet/desktop/winforms/overview

3. **Microsoft.Data.SqlClient 7.1.2** (NuGet package, used in `src/backend/`): the data provider that connects to SQL Server. Licensed under the MIT License.
    NuGet: https://nuget.org/packages/Microsoft.Data.SqlClient/7.1.2

4. **SQL Server Express LocalDB** (`db.cs`): the database engine that runs the `MyDb` database on the local computer.
    Microsoft Learn, SQL Server Express LocalDB: https://learn.microsoft.com/sql/database-engine/configure-windows/sql-server-express-localdb

5. **Segoe UI** (font used in `MainWindow.cs` and `PCpage.cs`): the Windows system font.
    Microsoft Learn, Segoe UI font family: https://learn.microsoft.com/en-us/typography/font-list/segoe-ui
