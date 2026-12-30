# 💊 PharmaAI: Pharmacy Management & AI-Assisted Ordering System

An end-to-end online pharmacy storefront, Admin Operations Console, and voice/text AI navigation system backed by a Third Normal Form (3NF) relational database—developed as a 4-member B.Tech CSE project at **Navrachana University, Vadodara**.

---

### 📌 Business Problem
Traditional retail pharmacies relying on manual stock ledgers face medicine expiry losses, unmonitored low-stock bottlenecks, fragmented order/billing tracking, and slow catalog navigation for customers searching across multiple therapeutic categories.

---

### 🧑‍💼 My Role: Business Analyst & Database Design Lead
* **IEEE-Standard Requirements Engineering (`CS330`):** Co-authored the **39-page Software Requirements Specification (SRS)** defining 15 system features (`REQ-AUTH` through `REQ-AIA`), Performance/Safety/Security/Quality NFRs, 12 Business Rules (`BR-01` to `BR-12`), and a 15-item Open Points (`TBD`) register.
* **Process & System Modeling:** Designed the **3-Tier System Architecture**, **UML Use-Case Diagram (`UC-01` to `UC-25`)**, **Gane–Sarson Data Flow Diagrams (Level 0 & Level 1 across 15 processes)**, **Order State Transition Diagram**, **3-Swimlane Order Placement Activity Diagram**, and **Sequence Diagrams**.
* **Relational Database Normalization (`CSE402`):** Modeled the Entity-Relationship (ER) schema and normalized the relational database to **Third Normal Form (3NF)** across 10 core tables (`admin`, `users`, `medicine`, `inventory`, `cart`, `cart_item_details`, `customer_order`, `order_item_details`, `payment`, and `bill`) with primary/foreign keys and `CHECK` constraints.

---

### ⚙️ Core Functional Scope
1. **Customer Storefront & Voice/Text Search:** Browse, filter, and sort medicines by category or name via text or browser Web Speech API; enforce expiry-date and stock validation before checkout.
2. **Atomic Checkout, Billing & Order Tracking:** Single-transaction order creation, stock deduction, 18% GST bill generation, distance-based delivery estimation, payment status recording (`COD`, `Card`, `UPI`), and multi-stage order tracking.
3. **AI Customer Chatbot (Gemini API + Web Speech API):** Natural-language assistant guiding users directly to pages (`Cart`, `Orders`, `Profile`) or specific medicine detail views.
4. **Admin Operations Console & Analytics:** Role-based dashboard tracking total revenue, daily orders, order-status distribution, category revenue breakdown, low-stock alerts, supplier purchases, and failed-payment flags.
5. **AI Admin Assistant:** Voice and text command center allowing administrators to query low stock/revenue and trigger stock or order status updates with confirmation safeguards.

---

### 📂 Project Documentation
* [`docs/PharmaAI_IEEE_SRS.pdf`](docs/PharmaAI_IEEE_SRS.pdf) — Complete 39-page IEEE-format Software Requirements Specification (Functional/Non-Functional Requirements, Business Rules, DFDs, ER Diagram, State/Activity/Sequence Models).
* [`docs/PharmaAI_DBMS_Project_Report.pdf`](docs/PharmaAI_DBMS_Project_Report.pdf) — Database Management System report covering data requirements, ER modeling, 3NF normalization, SQL DDL/DML scripts, and prototype UI walkthroughs.

---

### 🖼️ System Models & Prototype Previews
![PharmaAI UML Use-Case Diagram](screenshots/pharmaai_usecase.png)
![PharmaAI 3NF Entity-Relationship Diagram](screenshots/pharmaai_er_diagram.png)
![PharmaAI Customer Storefront & AI Assistant](screenshots/pharmaai_customer_ui.png)
![PharmaAI Admin Console Dashboard & Analytics](screenshots/pharmaai_admin_console.png)
