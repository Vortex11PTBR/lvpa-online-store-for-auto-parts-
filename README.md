/># PecasAutomotivas: An Advanced Automotive Parts E-Commerce Platform 🚗⚙️

Welcome to **PecasAutomotivas**, a scalable and feature-rich e-commerce solution tailored for the automotive parts industry. Built with Java Enterprise technologies, this project provides a real-world example of designing, building, and managing a robust online store.

Whether you're an aspiring Java developer exploring the world of Servlets and JSP or a seasoned programmer looking for project inspiration, PecasAutomotivas is the platform to level up your skills.

---

## Why Choose PecasAutomotivas? 🌍
- **Comprehensive Real-World Experience**: A full-stack application mimicking a professional online store with user management, product catalogs, shopping cart functionality, and database integration.
- **Bridging Skill Levels**: Designed to help beginners transition into Java web development while offering extensibility for advanced frameworks like Spring Boot.
- **Contributions Welcome**: Developers from around the globe are invited to enhance the platform with features like payment gateway integration, responsive design, and more!

### Tech Stack 🚀
- **Backend**: Java Servlets, JSP (JavaServer Pages).
- **Frontend**: HTML/CSS with extensibility for modern frameworks like Bootstrap or TailwindCSS.
- **Database**: MySQL with robust data persistence patterns (DAO with JDBC).
- **Server**: Apache Tomcat 11.0.5.
- **Build and Management**: Maven for dependency management, IntelliJ IDEA as the preferred IDE.

---

## Key Features ✨

### User Authentication & Role Management:
- Secure user registration and login with essential field validations.
- Role-based access control for admin and user functionality.

### Product Management:
- Dynamic catalog of products managed in the database (MySQL). Key details include:
  - Product ID
  - Name
  - Description
  - Type 
  - Price
  - Available stock quantity
- Administrative control for adding, updating, and deleting products.

### Shopping Cart Functionality:
- **Session-Based Cart** for storing user-selected items.
- Cart views include quantities, item descriptions, total pricing, and removal options.
- Checkout stub ready for integration with third-party payment APIs.

### Administrative Capabilities:
- Admin-only panel to create and maintain the product catalog—add/update/remove products seamlessly.
  
### Error Handling and Logging:
- Basic validation on the client side with backend error handling logs via Tomcat.

### Database Schema:
- Two primary tables: `produtos` (products) and `usuarios` (users).
- Fully implement CRUD operations for managing both products and users.

---

## Getting Started 🌟

### Prerequisites:
1. Java JDK 8 or higher.
2. Apache Tomcat 9+.
3. MySQL Server 8+.
4. Maven build system.

### Installation Steps:
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/yourusername/pecasautomotivas.git
   cd pecasautomotivas
   ```
2. **Database Setup**:  
   - Create a new MySQL schema named `pecasautomotivas`.
   - Use the provided SQL scripts to set up tables:
     - `Produtos.sql` for the products table.
     - `Usuarios.sql` for the users table.
   - Update database credentials in the DAO classes (`ProdutoDAO.java` and `UsuarioDAO.java`).

3. **Build the Project**:
   ```bash
   mvn clean install
   ```

4. **Deploy to Tomcat**:
   - Copy the generated WAR file to Tomcat's `webapps` directory.
   - Start the Tomcat server:
     ```bash
     ./bin/startup.sh   # On Linux/Mac
     bin\startup.bat    # On Windows
     ```

5. **Run the Application**:  
   Navigate to [http://localhost:8080/CadastroProdutos](http://localhost:8080/CadastroProdutos).

---

## Usage Guide 💼

### Administrative Functions:
- **Adding Products**: Use the admin panel to input product details like name, description, price, and stock quantity.

### User Operations:
- **Sign Up and Login**: New users can register and log in for shopping.
- **Cart Management**: Add/remove products and view pricing details in real-time.  
- **Checkout**: A base implementation, ready for integration with payment APIs (e.g., PayPal, Stripe).

---

## Screenshots 📸

<img width="1920" height="1080" alt="01" src="https://github.com/user-attachments/assets/fb6175df-0ae9-462e-9dd7-15382dc7fb72" />
<img width="1920" height="1080" alt="3 1" src="https://github.com/user-attachments/assets/5d1eb8af-14ad-4282-9e13-f0b3b5dd6a67" />
<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/0f1b799d-aafb-405c-9341-e3ba7c38fe7c" />
<img width="1920" height="1080" alt="4" src="https://github.com/user-attachments/assets/0d4cd0cd-9b5f-44f4-9a5f-2ea598cc3671" />
<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/d7c200ed-a212-4112-ad8e-bc0ab2916849" />
<img width="1920" height="1080" alt="6" src="https://github.com/user-attachments/assets/958a15d2-9da2-45f5-ae5d-1613028cb321" />
<img width="1920" height="1080" alt="7" src="https://github.com/user-attachments/assets/520afa87-edfe-4895-ad86-33e91e713c22" />
<img width="1920" height="1080" alt="8" src="https://github.com/user-attachments/assets/17c80711-ce24-41c1-a9a5-06d17ac6d5af" />
<img width="1920" height="1080" alt="9" src="https://github.com/user-attachments/assets/52107f66-9c1c-4fcd-93c8-76149f35d686" />
<img width="1920" height="1080" alt="10" src="https://github.com/user-attachments/assets/9753ce9e-1f1b-473f-b157-33ad6da18f35" />
<img width="1920" height="1080" alt="11" src="https://github.com/user-attachments/assets/6172d99b-4fc6-4492-8d1f-04f07a414fb8" />
<img width="1920" height="1080" alt="12" src="https://github.com/user-attachments/assets/e68e3a64-4cd3-4e06-85b1-0fe64d2a0a5f" />
<img width="1920" height="1080" alt="12+1" src="https://github.com/user-attachments/assets/7445fd65-bfda-4cf9-95b6-66332aadd7f3" />
<img width="1920" height="1080" alt="14" src="https://github.com/user-attachments/assets/4b5babc2-0570-4945-bda1-e0ec5832a8e2" />

## Acknowledgments 🌟
- Inspired by industry best practices for e-commerce development.
- Thanks to contributors and the open-source community for supporting tools like Apache Tomcat, MySQL, and Java EE.
