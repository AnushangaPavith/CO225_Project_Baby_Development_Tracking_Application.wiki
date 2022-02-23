# Baby Development Tracking Application (Android)
## Project Description
The aim is to build a mobile application to track and help to manage the development of
babies (0 to 5 Years).  

Users (parents or guardians) register their babies in the application with babies’ details.
(Name, birth date, Gender, current weight, current height). Registered users should
enter the already received vaccination process of their babies. With time, users enter
their babies’ vaccinations, weight and height details.

The system should be fed with a standard vaccine schedule (government and private).
System includes standard weight and height ranges according to age. When users
enter the details, the application compares those information with these standard
information. Based on that comparison, users will get notifications such as when the
next vaccination date is nearby, when weight or height are not within the standard rate.

## Technology Stack

### Android Studio
Android Studio is the official integrated development environment (IDE) for Google's Android operating system. Android Studio offers: UI builder, Flexible Gradle-based build system, Build variants and multiple apk file generation, Rich layout editor with support for drag and drop theme editing and more.

<img src="https://techcrunch.com/wp-content/uploads/2017/02/android-studio-logo.png" width="200">

### Programing Language: Java
### Local database: SQLite
SQLite is a SQL database that stores data to a text file on a device. Android comes in with built in SQLite database implementation. SQLite does not have a separate server process. SQLite reads and writes directly to ordinary disk files. 

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/SQLite370.svg/1200px-SQLite370.svg.png" width="200">

### Data access layer: Room
The Room persistence library provides an abstraction layer over SQLite to allow for database access in SQLite database. Room is an Object Relational Mapping library which maps our database objects to Java objects. It has 3 components,
+ @Entity - which represents tables in the database.
+ @Dao(Data Access Object) - Write & map database queries to program objects.
+ @Database - which contains database holder and servers as the main access point.

<img src="https://user-images.githubusercontent.com/73495458/155275219-95cfee64-fcdf-4e5b-ae73-52f6f9cce7c9.png" width="650">

## Future Extendibility

+ Add baby feeding guidelines.    
+ Baby’s hearing, talking, watching responses tracking method.     
+ Charts for better data understanding.     
	+ e.g.: age vs height, weight charts     
	+ weight vs height chart     
+ Emergency contact details.    

## UI
#### Home page

#### Vaccination details page

#### Data insert page
