📚 Book House – Spring Boot Application

Book House is a Spring Boot–based web application that allows users to browse, search, and manage books online.
It demonstrates CRUD operations, MVC architecture, database integration, and RESTful services using Spring Boot.

🚀 Features

📖 View all available books
🔍 Search books by title/ author/ category
➕ Add new books
✏️ Update book details
❌ Delete books
🛠️ Clean MVC architecture
🗄️ Database integration using JPA & Hibernate


🛠️ Technologies Used

Java 17+
Spring Boot
Spring MVC
Spring Data JPA
Hibernate
MySQL
Thymeleaf (Frontend)
Maven
HTML, CSS, Bootstrap


Structure 

BookHouse
│
├── src/main/java
│   └── com.bookhouse
│       ├── controller
│       ├── service
│       ├── repository
│       ├── model
│       └── BookHouseApplication.java
│
├── src/main/resources
│   ├── templates
│   ├── static
│   └── application.properties
│
└── pom.xml

application.properties

spring.datasource.url= jdbc:mysql://localhost:3306/DataBaseName?createDatabaseIfNotExist=true
spring.datasource.username=yourUserName
spring.datasource.password=yourPassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.show-sql=true

spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL8Dialect



▶️ How to Run the Project
Option 1: Using IDE (Eclipse / IntelliJ)

Clone the repository

Import as Maven Project

Run BookHouseApplication.java

Open browser → http://localhost:8080
The home page will appear 




<img width="2556" height="1342" alt="Screenshot 2026-01-12 215651" src="https://github.com/user-attachments/assets/2419b080-09ad-4908-a2cd-77b6fee00c45" />





<img width="2555" height="1258" alt="Screenshot 2026-01-12 200012" src="https://github.com/user-attachments/assets/557f3a6c-1eef-48db-ae08-e4e6adc246d7" />





<img width="2549" height="858" alt="Screenshot 2026-01-12 214108" src="https://github.com/user-attachments/assets/477f62a7-dcf9-4b29-a49a-a9e9836fffd4" />



<img width="2559" height="1343" alt="Screenshot 2026-01-12 214144" src="https://github.com/user-attachments/assets/e5d578af-8b31-448a-a749-bec64dfe906b" />
