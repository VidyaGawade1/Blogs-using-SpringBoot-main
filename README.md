# E-Blog – Spring Boot Blogging Application

E-Blog is a full-stack blogging web application developed using Spring Boot, Java, MySQL, Thymeleaf, HTML, CSS, and JavaScript.

Users can register, log in, create blog posts, read articles, and manage their content.

## Features

- User registration and login
- Secure authentication
- Create, read, update, and delete blog posts
- View all published blogs
- Search blog posts
- User profile management
- Responsive user interface
- MySQL database integration
- REST API/OpenAI integration
- Email service integration

## Technologies Used

### Backend

- Java 17
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- Maven

### Frontend

- Thymeleaf
- HTML5
- CSS3
- JavaScript
- Bootstrap

### Database

- MySQL

## Project Structure

```text
src/
├── main/
│   ├── java/
│   │   └── Application source code
│   ├── resources/
│   │   ├── static/
│   │   ├── templates/
│   │   └── application.properties
│   └── webapp/
└── test/
    └── Test files
```

## Requirements

Install the following software before running the project:

- Java 17 or later
- Maven
- MySQL
- Git
- Any Java IDE such as IntelliJ IDEA, Eclipse, or VS Code

## Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE eblogs11;
```

Set these environment variables before starting the project:

```text
DB_HOST=localhost
DB_PORT=3306
DB_NAME=eblogs11
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
OPENAI_API_KEY=your_openai_api_key
```

Do not add real passwords or API keys directly to GitHub.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/VidyaGawade1/Blogs-using-SpringBoot-main.git
```

### 2. Open the project folder

```bash
cd Blogs-using-SpringBoot-main
```

### 3. Configure the database

Make sure MySQL is running and the required environment variables are configured.

### 4. Build the project

```bash
mvn clean package -DskipTests
```

### 5. Run the application

```bash
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

You can also run it with Maven:

```bash
mvn spring-boot:run
```

### 6. Open the application

```text
http://localhost:8286
```

## AWS Deployment

This application can be deployed on an AWS EC2 Ubuntu server.

Example command:

```bash
nohup java -Xms128m -Xmx384m \
-jar target/demo-0.0.1-SNAPSHOT.jar \
> app.log 2>&1 &
```

Check the application logs:

```bash
tail -f app.log
```

## Screenshots

Add your project screenshots inside a `screenshots` folder and include them here:

```markdown
![Home Page](screenshots/home-page.png)
![Login Page](screenshots/login-page.png)
![Blog Page](screenshots/blog-page.png)
```

## Future Improvements

- Add comments and likes
- Add forgot-password functionality
- Improve admin dashboard
- Add blog categories and tags
- Add automated tests
- Improve mobile responsiveness

## Author

**Vidya Gawade**

- GitHub: [VidyaGawade1](https://github.com/VidyaGawade1)
- Role: Java Full Stack Developer and QA Tester

## License

This project is created for learning and educational purposes.
