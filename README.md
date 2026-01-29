Automotive Parts E-Commerce Platform 🚀
Project Banner 
Welcome to PecasAutomotivas, a robust and scalable e-commerce application designed for selling automotive parts. Built with Java web technologies, this project demonstrates a full-stack solution for managing products, user registrations, shopping carts, and more. Whether you're a Java developer looking to explore Servlets and JSP or an enthusiast in building online stores, this repo offers a practical, real-world example to learn from and contribute to.
Why This Project? 🔥

Real-World Application: Simulates a complete auto parts store with user authentication, product catalog, cart functionality, and database integration.
Beginner-Friendly yet Advanced: Ideal for devs transitioning from basic Java to web development, with opportunities to extend into modern frameworks like Spring Boot.
Open for Contributions: Fork, improve, and PR! We're aiming for production-ready features like payment gateways and responsive design.
Tech Stack Spotlight: Leverages classic Java EE tools with MySQL for persistence – perfect for understanding foundational web dev concepts.

Join hundreds of devs who've built similar projects and level up your skills! 📈
Features 📋

User Management:
Secure registration and login system.
Role-based access (e.g., admin vs. user).
Password confirmation and validation.

Product Catalog:
Dynamic listing of products with details like ID, name, type, price, and stock quantity.
Add products to the cart with quantity selection.
Admin panel for adding new products (name, description, price, quantity).

Shopping Cart:
Session-based cart to store selected items.
Display cart contents with totals and removal options.
Proceed to checkout (stubbed for extension with payment APIs).

Home Page:
Welcoming landing page with promotional text for automotive parts.

Database Integration:
MySQL schema with produtos (products) and usuarios (users) tables.
CRUD operations via DAO patterns.

Error Handling & Logging:
Tomcat logs for debugging sessions and connections.
Basic form validations (e.g., required fields).


Screenshots below showcase the key interfaces:
Home Page 
Home page welcoming users to the auto parts solution.
Product Listing 
Dynamic product list with add-to-cart buttons.
Shopping Cart 
Cart view showing items, quantities, prices, and totals.
User Registration 
Registration form with field validations.
Login Page 
Login interface with remember password option.
Product Registration 
Admin form for adding new products.
Database Schema - Products 
MySQL Workbench view of the produtos table.
Database Schema - Users 
MySQL Workbench view of the usuarios table.
Technologies Used 🛠️

Backend: Java Servlets, JSP (JavaServer Pages).
Frontend: HTML, CSS (basic styling with potential for Bootstrap integration).
Database: MySQL (with tables for products and users).
Server: Apache Tomcat 11.0.5.
Build Tool: Maven (via pom.xml).
IDE: Recommended: IntelliJ IDEA or Eclipse.
Other: JDBC for database connections, session management for carts.

Getting Started 🏁
Prerequisites

Java JDK 8 or higher.
Apache Tomcat 9+.
MySQL Server 8+.
Maven for dependency management.

Installation

Clone the Repository:textgit clone https://github.com/yourusername/pecasautomotivas.git
cd pecasautomotivas
Set Up the Database:
Create a new MySQL schema named pecasautomotivas.
Run the provided SQL scripts:
Produtos.sql for the products table.
Usuarios.sql for the users table.

Update database credentials in your DAO classes (e.g., ProdutoDAO.java).

Build the Project:textmvn clean install
Deploy to Tomcat:
Copy the generated WAR file to Tomcat's webapps directory.
Start Tomcat:text./bin/startup.sh  # On Unix/Mac
bin\startup.bat   # On Windows
Access the app at http://localhost:8080/CadastroProdutos.

Run and Test:
Navigate to the home page.
Register a user, add products, and manage your cart.


Configuration Tips

Database Connection: Ensure your ProdutoDAOImpl and UsuarioDAO classes have the correct JDBC URL, username, and password.
Session Management: Carts are stored in HTTP sessions; consider Redis for production scaling.
Error Debugging: Check Tomcat logs for issues like connection pools or protocol handlers.

Usage Examples 💡

Adding a Product: As an admin, fill the form with name, description, price, and quantity – hits CadastroProdutoServlet.
Viewing Cart: Session retrieves the list from attributes and forwards to carrinho.jsp.
Login: Submits to LoginServlet for authentication against the DB.

For detailed code walkthroughs, check the servlets like servletCarrinho.java and JSPs like listarProdutos.jsp.
Contributing 🤝
We welcome contributions! Follow these steps:

Fork the repo.
Create a feature branch (git checkout -b feature/AmazingFeature).
Commit your changes (git commit -m 'Add some AmazingFeature').
Push to the branch (git push origin feature/AmazingFeature).
Open a Pull Request.

Please adhere to the Contributor Covenant code of conduct.
License 📄
This project is licensed under the MIT License - see the LICENSE file for details.
Acknowledgments 🙌

Inspired by classic Java web tutorials and real e-commerce needs in the automotive sector.
Thanks to the open-source community for tools like Tomcat and MySQL.

Ready to rev up your dev skills? Dive in and let's build something awesome! 🏎️💨# lvpa-online-store-for-auto-parts-
