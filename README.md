#  Book-Selling Website Design – Vinabook (System Analysis & Design)

##  1. Project Overview

**Book-Selling Website Design – Vinabook** is a Software Analysis & Design project modeled after **[Vinabook.com](https://www.vinabook.com/)**, one of Vietnam's leading online bookstores.

In this project, I acted as a **Business Analyst** to analyze real-world e-commerce operations and translate business needs into structured functional specifications, data models, UML analysis diagrams, and UI wireframes—bridging the gap between business stakeholders (customers and store administrators) and the development team.

* **Project Type:** Academic Capstone Project — Software Design (Hanoi University of Industry)
* **Team Size:** 5 members
* **Domain:** B2C E-Commerce (Online Book Retail)

---

##  2. System Scope & Core Modules

### Front-End (Customer Portal – 15 Use Cases)
* **Product Discovery:** Browse 2-level categories, search books by keyword, filter (by supplier, author, price, book type), sort, quick view, and view detailed book information with active promotions.
* **Shopping & Orders:** Manage shopping cart (add, update quantity, remove items), place orders, and view order details.
* **Account & Content:** Register, login, recover password, manage personal profile & shipping addresses, subscribe to email newsletters, and read articles.

### Back-End (Admin Portal – 13 Use Cases)
* **Order & Account Governance:** Filter, approve (*Pending* → *Shipping*), and cancel/delete orders; approve, lock/delete, and unlock user accounts.
* **Catalog & Inventory Management:** Manage books (CRUD), categories, book types, authors, suppliers, and product images.
* **Marketing, Content & Configuration:** Manage promotions (campaign & product mapping), discount codes, editorial articles, payment methods, and shipping methods.

---

##  3. BA Process & Responsibilities

1. **Functional & Requirements Specification:** Identified system actors, defined system boundaries across Front-end and Back-end portals, and authored detailed **Use Case Specifications** (basic flows, CRUD logic, and data mappings) for **10 core Use Cases**.
2. **Data Modeling:** Designed a normalized **Entity-Relationship Diagram (ERD)** covering 20+ entities to ensure data integrity across catalog, cart, order, promotion, and account modules.
3. **System Analysis (UML):** Modeled system interactions and internal logic using **Sequence Diagrams** and **Analysis Class Diagrams** following the **Boundary–Control–Entity (BCE)** pattern.
4. **UI/UX Wireframing & Navigation Design:** Created low-fidelity **Wireframes**, **Screen Class Diagrams**, **Screen Collaboration Diagrams**, and consolidated **Screen Navigation Flows** to align UI design with functional requirements.

---

##  4. Key Deliverables

| Phase | Deliverable | Description |
| :--- | :--- | :--- |
| **1. Requirements** | **Use Case Diagrams & Specifications** | Overall, Front-end (15), and Back-end (13) Use Case diagrams, plus detailed specifications for **10 core Use Cases** (*View Book Details, Search Books, Cart Management, Account Info, View Articles, Order Maintenance, Book Management, Promotion Management, Account Maintenance, Article Management*). |
| **2. Data Modeling** | **Entity-Relationship Diagram (ERD)** | Full relational database schema including `SACH`, `DANHMUCCAP1/2`, `GIOHANG`, `DONHANG`, `KHUYENMAI`, `MAGIAMGIA`, `TAIKHOAN`, `KHACHHANG`, `NHANVIEN`, `BAIVIET`, and associative tables (`SACH_TACGIA`, `CHITIETDONHANG`, `CHITIETKHUYENMAI`, etc.). |
| **3. System Analysis** | **Sequence & Analysis Class Diagrams** | Step-by-step UML Sequence diagrams and BCE Analysis Class diagrams for all 10 core Use Cases, plus consolidated System Entity & Analysis Class diagrams. |
| **4. Interface Design** | **Wireframes & Screen Navigation Flows** | Low-fidelity UI mockups, Screen Class diagrams, Screen Collaboration diagrams, and overall Screen Navigation maps for both Primary (Customer) and Secondary (Admin) flows. |

---

##  5. BA Techniques & Skills Demonstrated

* **Requirements Engineering:** Functional decomposition, Use Case specification, business rule definition, data-to-feature mapping.
* **System & Data Modeling:** UML 2.0 (Use Case, Sequence, Analysis Class, Screen Navigation Diagrams), ERD, Boundary–Control–Entity (BCE) pattern.
* **UI/UX & Prototyping:** Low-fidelity wireframing, screen flow specification, user journey mapping.
* **Tools Used:** Rational Rose, Draw.io, Microsoft Word.

---

##  6. Repository Structure

```text
Book-Selling-Website-Design---Vina-Book/
├── docs/
│   └── Book-Selling-Website-Design---Vina-Book.docx   # Full Software Analysis & Design Report
├── diagrams/
│   ├── use-case-diagram.png
│   ├── erd.png
│   └── screen-navigation.png
└── README.md
