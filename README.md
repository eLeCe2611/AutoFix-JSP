# AutoFix-JSP 🚗🔧

**AutoFix-JSP** is a dynamic web application designed for comprehensive mechanical workshop management. This system streamlines daily operations, from customer and vehicle registration to detailed repair tracking and service history.

## 🌟 Key Features

* **Customer Management**: Full CRUD operations for client profiles and contact information.
* **Vehicle Registry**: Database for managing vehicles linked to specific owners (Make, Model, License Plate, etc.).
* **Service Orders**: Create, assign, and track the status of repair jobs (Pending, In Progress, Completed).
* **Mechanic & Admin Dashboard**: Intuitive interface for workshop staff to manage their daily tasks.
* **Secure Authentication**: Login system to protect sensitive data and administrative functions.

## 🛠️ Technology Stack

* **Backend**: Java EE (JSP & Servlets).
* **Architecture**: Model-View-Controller (MVC) pattern.
* **Database**: MySQL (connected via JDBC).
* **Server**: Apache Tomcat 9.0+.
* **Frontend**: HTML5, CSS3, JavaScript, and Bootstrap for a responsive UI.

## 📁 Project Structure

* `src/main/java`: Contains Business Logic (Models), Controllers (Servlets), and Data Access Objects (DAOs).
* `src/main/webapp`: Contains JSP views, CSS stylesheets, images, and JS scripts.
* `sql/`: (Optional) Includes the database schema migration scripts.

## ⚙️ Installation & Setup

1.  **Clone the repository**:
    ```bash
    git clone [https://github.com/eLeCe2611/AutoFix-JSP.git](https://github.com/eLeCe2611/AutoFix-JSP.git)
    ```
2.  **Database Configuration**:
    * Create a MySQL database named `autofix_db`.
    * Import the provided SQL script to generate the necessary tables.
    * Update your database credentials (user/password) in the connection class (e.g., `Conexion.java` or `DBUtil.java`).
3.  **Deployment**:
    * Open the project in an IDE (Eclipse, IntelliJ IDEA, or NetBeans).
    * Configure your Apache Tomcat server.
    * Run the project and access it at `http://localhost:8080/AutoFix-JSP`.

## 📝 Author
* **Luis Carmona** - [eLeCe2611](https://github.com/eLeCe2611)

---
*This project was developed for academic purposes to demonstrate proficiency in Java Web development and software design patterns.*
