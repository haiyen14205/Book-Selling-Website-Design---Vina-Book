# Book-Selling Website Design – Vinabook (System Analysis & Design)

![Role](https://img.shields.io/badge/Role-Business%20Analyst-blue)
![Domain](https://img.shields.io/badge/Domain-B2C%20E--Commerce-green)
![Methodology](https://img.shields.io/badge/Methodology-UML%202.0%20%7C%20ERD%20%7C%20BCE-orange)

## 1. Project Overview

**Book-Selling Website Design – Vinabook** is a comprehensive Software Analysis & Design project modeled after [Vinabook.com](https://www.vinabook.com/), one of Vietnam's leading online bookstores. 

The project focuses on analyzing real-world e-commerce business operations and translating them into structured functional specifications, a normalized relational data model, UML analysis diagrams, and UI wireframes—bridging the gap between business stakeholders (customers and store administrators) and the engineering team.

* **Institution:** School of Information and Communications Technology – Hanoi University of Industry (HaUI)
* **Course:** Software Design (Thiết kế phần mềm) – 2025
* **Team Size:** 5 members (Group 4)
* **My Role:** Business Analyst (Content & Editorial Module Owner)
* **Domain:** B2C E-Commerce (Online Book Retail)

---

## 2. System Scope & Architecture

The overall system architecture encompasses **28 Use Cases** divided into two primary portals and supported by **18 normalized database entities**:

### Front-End (Customer Portal – 15 Use Cases)
* **Product Discovery:** Browse 2-level categories (`DANHMUCCAP1`, `DANHMUCCAP2`), search books by title, quick-view book summaries, view detailed book info (with active promotions and authors), filter (by supplier, author, price, book type), and sort products.
* **Shopping & Orders:** Manage shopping cart (add, increment/decrement quantity, remove items), place orders, and view order details.
* **Account & Content:** Register, login, recover password via email, manage personal profile & multiple shipping addresses, subscribe to newsletters, and **read editorial articles**.

### Back-End (Admin Portal – 13 Use Cases)
* **Order & Account Governance:** Filter, approve (`Chờ xác nhận` $\rightarrow$ `Đang vận chuyển`), and delete orders; approve (`Chờ duyệt` $\rightarrow$ `Hoạt động`), lock (`Khóa`), and unlock user accounts.
* **Catalog & Inventory Management:** Full CRUD operations for books (`SACH`), 2-level categories, book types (`LOAISACH`), authors (`TACGIA`), suppliers (`NHACUNGCAP`), and product images (`HINHANH`).
* **Marketing, Content & Configuration:** Manage promotional campaigns (`KHUYENMAI`) with product mapping (`CHITIETKHUYENMAI`), discount codes (`MAGIAMGIA`), **editorial articles (`BAIVIET`)**, payment methods, and shipping methods.

---

## 3. My Key Contributions & Deep-Dive Ownership

Within our 5-member team, I was directly responsible for **end-to-end requirements engineering, database schema mapping, UML system analysis, and UI/UX wireframing** for the **Content & Editorial Module** (`BAIVIET` & `HINHANHBAIVIET`), alongside contributing to the overall system ERD and consolidated diagrams:

### A. Functional & Requirements Specification
Authored detailed Use Case Specifications (preconditions, basic flows, CRUD logic, and database mappings) for 2 core Use Cases:
1. **View Article (`Xem bài viết` – Front-end):** 
   * Defined the end-to-end retrieval flow when customers select editorial content (e.g., Company Introduction, Recruitment, Agency Programs, Privacy & Return Policies) from the homepage, querying article metadata from `BAIVIET` and associated media from `HINHANHBAIVIET`.
2. **Manage Articles (`Quản lý bài viết` – Back-end):** 
   * Specified full CRUD workflows for administrators: listing articles, creating new articles with auto-generated IDs (`MaBaiViet`, `MaAnhBaiViet`), editing existing content/image paths, and deleting records with confirmation safeguards across `BAIVIET` and `HINHANHBAIVIET`.

### B. Object-Oriented System Analysis (UML 2.0 – BCE Pattern)
* Modeled dynamic system interactions using **Sequence Diagrams** (`XemBaiVietController`, `QuanLyBaiVietController`) covering 41 interaction steps across Create, Read, Update, and Delete lifecycles.
* Constructed **Analysis Class Diagrams** strictly adhering to the **Boundary–Control–Entity (BCE)** architectural pattern (`XemBaiVietUI`, `QuanLyBaiVietUI`, `BaiViet`, `HinhAnhBaiViet`).

### C. UI/UX Wireframing & Screen Navigation Flows
* Designed low-fidelity **UI Wireframes** (Homepage article section, Article Detail view, Admin Article Management table, Add/Edit modals, and Delete confirmation dialogs).
* Modeled **Screen Class Diagrams** (`TrangChuScreen`, `ChiTietBaiVietScreen`, `QuanLyBaiVietScreen`, `ThemBaiVietScreen`, `SuaBaiVietScreen`, `XacNhanXoaScreen`) and **Screen Collaboration Diagrams** to define UI state transitions and form validations.

---

## 4. Project Deliverables Summary

| Phase | Deliverable | Scope & Artifacts |
| :--- | :--- | :--- |
| **1. Requirements** | **Use Case Diagrams & Specifications** | Overall (28), Front-end (15), and Back-end (13) Use Case diagrams, plus detailed specifications for **10 core Use Cases** (*View Book Details, Search Books, Cart Management, Account Info, **View Articles**, Order Maintenance, Book Management, Promotion Management, Account Maintenance, **Article Management***). |
| **2. Data Modeling** | **Entity-Relationship Diagram (ERD)** | 18-entity relational schema: `SACH`, `DANHMUCCAP1`, `DANHMUCCAP2`, `LOAISACH`, `TACGIA`, `NHACUNGCAP`, `HINHANH`, `GIOHANG`, `CHITIETGIOHANG`, `DONHANG`, `CHITIETDONHANG`, `KHUYENMAI`, `CHITIETKHUYENMAI`, `MAGIAMGIA`, `TAIKHOAN`, `KHACHHANG`, `DIACHI`, `NHANVIEN`, `PHUONGTHUCTHANHTOAN`, `PHUONGTHUCVANCHUYEN`, **`BAIVIET`**, **`HINHANHBAIVIET`**, and `SACH_TACGIA`. |
| **3. System Analysis** | **Sequence & Analysis Class Diagrams** | Step-by-step UML Sequence diagrams and BCE Analysis Class diagrams for all 10 core Use Cases, plus consolidated System Entity & Primary/Secondary Analysis Class diagrams. |
| **4. Interface Design** | **Wireframes & Screen Navigation Flows** | Low-fidelity UI mockups, Screen Class diagrams, Screen Collaboration diagrams, and consolidated Screen Navigation maps for both Customer (Primary) and Admin (Secondary) workflows. |

---

## 5. Visual Previews (My Module & System Architecture)

*(Note: Full high-resolution diagrams and complete specifications are available in the `/diagrams` and `/docs` directories).*

### System Entity-Relationship Diagram (ERD)
![ERD Preview](./diagrams/erd.png)

### Article Management – BCE Sequence Diagram (`Quản lý bài viết`)
![Sequence Diagram Preview](./diagrams/quan-ly-bai-viet-sequence.png)

### Article Management – UI Wireframe Flow
![Wireframe Preview](./diagrams/quan-ly-bai-viet-wireframe.png)

---

## 6. BA Techniques & Tools Demonstrated

* **Requirements Engineering:** Functional decomposition, Use Case specification, CRUD business rule definition, data-to-feature mapping.
* **System & Data Modeling:** UML 2.0 (Use Case, Sequence, Analysis Class, Screen Class, Screen Collaboration & Navigation Diagrams), Relational Data Modeling (ERD), Boundary–Control–Entity (BCE) pattern.
* **UI/UX & Prototyping:** Low-fidelity wireframing, modal & state flow specification, user journey mapping.
* **Tools Used:** Rational Rose (UML & Screen Modeling), Draw.io (UI Wireframes & ERD), Microsoft Word.

---

## 7. Repository Structure

```text
Book-Selling-Website-Design---Vina-Book/
├── docs/
│   ├── Book-Selling-Website-Design---Vina-Book.pdf   # Full Software Analysis & Design Report (Recommended for quick view)
│   └── Book-Selling-Website-Design---Vina-Book.docx  # Original Word Document
├── diagrams/
│   ├── erd.png                                       # Full System Entity-Relationship Diagram
│   ├── use-case-diagram.png                          # Overall, Front-end & Back-end Use Case Diagrams
│   ├── quan-ly-bai-viet-sequence.png                 # Sequence Diagram: Manage Articles (My Module)
│   ├── quan-ly-bai-viet-wireframe.png                # UI Wireframe: Manage Articles (My Module)
│   └── screen-navigation.png                         # Consolidated Screen Navigation Flows
└── README.md
