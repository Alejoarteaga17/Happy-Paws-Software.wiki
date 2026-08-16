## 1. Business Problem

Happy Paws Veterinary Clinic relies on paper-based workflows that slow down daily operations and hurt client confidence. Receptionists and veterinarians lose critical time locating physical pet files during appointments, and inconsistent note-taking leads to scattered medical histories. Additionally, manual vaccination tracking causes missed follow-ups, reducing recurring patient care. The clinic needs a centralized internal system to streamline patient records and automate care tracking without introducing unnecessary operational overhead.

---

## 2. Project Solution

Happy Paws Care Central is a streamlined, lightweight internal web application designed specifically for clinic staff (Receptionists, Veterinarians, and Clinic Managers) to digitize daily clinic operations. It provides a single dashboard to manage pet profiles, owner details, appointment logs, and preventative care schedules.

* **Pet & Owner Management:** A centralized repository linking owners to their pets, allowing rapid search by owner name, phone number, or pet tag.


* **Appointment Logging & Notes:** A simple log where staff record visit reasons, clinical notes, and treatment histories in a standardized format.


* **Vaccination & Care Tracking:** An automated status tracking module that highlights upcoming or overdue vaccinations and follow-up actions on a clear staff dashboard.


* **Role-Based Workflows:** Tailored interfaces to support quick check-ins by receptionists, clinical updates by veterinarians, and operational overview for the clinic manager.


## 4. MVP Scope - Using IN, OUT, LATER, UNKNOWN framework

---

### 1. IN (In Scope — Current MVP)

Features and deliverables that are essential to replace paper-based workflows and will be designed, developed, tested, and deployed in this project phase:

*   **Pet & Owner Profile Management:** Centralized repository to create, update, and search client records linked to pets via owner name, phone number, or pet tag.
*   **Appointment Logging & Clinical Notes:** Standardized entry forms to record visit reasons, clinical diagnoses, treatment history, and veterinarian notes.
*   **Vaccination & Care Tracking Module:** Dashboard interface highlighting upcoming, current, and overdue vaccinations or follow-up clinical actions.
*   **Role-Based Access Control (RBAC):** Tailored views and permission sets for Receptionists, Veterinarians, and Clinic Managers.
*   **Operational & QA Documentation:** Comprehensive test cases, operational guides, and sensitive data handling protocols for system validation.

---

### 2. OUT (Out of Scope — Explicitly Excluded)

Capabilities that are strictly excluded from the current scope to ensure project focus and prevent schedule disruption:

*   **E-Commerce & Financial Billing:** Payment gateway integrations, product sales, point-of-sale (POS) systems, or inventory management.
*   **Telemedicine & Virtual Care:** Direct video consultation tools, remote pet monitoring, or client-facing live messaging systems.
*   **Automated External Messaging Infrastructure:** Third-party API integrations (e.g., Twilio, SendGrid) for sending automated SMS or email reminders (*only static UI placeholders will be included*).
*   **Complex Compliance Tools:** Advanced regulatory audit suites or full HIPAA/GDPR enterprise compliance tools.

---

### 3. LATER (Post-MVP — Future Roadmap)

Features deferred to subsequent development cycles following successful deployment and stakeholder validation of the core MVP:

*   **Automated Client Reminders:** Active SMS and email notification service for upcoming appointments and due vaccinations.
*   **Pet Owner Web Portal:** A dedicated external portal for pet owners to view medical history, check vaccination statuses, and request appointments.
*   **Legacy Data Migration Tools:** Bulk-import tools or OCR utilities to digitize legacy paper files automatically.
*   **Advanced Operational Analytics:** Reports on clinic productivity, patient volume trends, and care completion rates.
*   **Multi-Branch Support:** Expansion of system architecture to support multi-clinic operations and centralized management.

---

### 4. UNKNOWN (Requires Further Technical & Operational Clarification)

Items that require further analysis, technical discovery, or decision-making with clinic stakeholders during initial setup sprints:

*   **Hardware & Peripheral Integration:** Determining whether direct integration with physical label or tag printers is necessary.
*   **Hosting & File Storage Limits:** Deciding on final cloud hosting constraints for storing attachments or medical image files.
*   **Data Export Formats:** Confirming whether medical histories need to be exportable into standardized PDF or CSV formats for external transfers.
*   **Offline Data Caching:** Assessing the degree of offline resilience needed to handle intermittent clinic Wi-Fi outages.


## 6. GitHub Issues - General Backlog, user stories, acceptance criteria
[Backlog](https://github.com/users/Alejoarteaga17/projects/13)

## 7. Architecture diagram
<img width="2742" alt="image" src="https://github.com/user-attachments/assets/021be3c0-a17a-49c9-b895-afd2650cf1d4" />


## 8. Diagram of use cases
<img width="879" height="649" alt="image" src="https://github.com/user-attachments/assets/1f25b67d-8cb6-44b7-955f-d6b14bcb7993" />
<img width="2929" alt="image" src="https://github.com/user-attachments/assets/98410828-07aa-4859-b132-041861f0bf14" />



## 9. C3 Diagram

### 9.1 Context Diagram
<img width="718" height="650" alt="TPD9Rzj038Nl-XMi3uKDU461ddfAuGHD0ASrd0qz2UCHRGqoYq2ExBg_lfoH72WnUjDi_CZtdguuAegjip1Q1X_nJoolZTgJSkMjQffJkLP77XMVZDUshH3g61l-jbYGEixt9jRjjcKadPxwEDV1BHghV2euurXPirqilyxMQUlfVhLmYYEIR9KzRDx8pQ9OVV_zw-cnVBbxl2rNDpzkVbwF9qKHJRG83oTvuw1_07rtC5xX0IrycS0…" src="https://github.com/user-attachments/assets/105efa33-2b62-49d2-8555-32cb5aaee51e" />


### 9.2 Content Diagram
<img width="718" height="1248" alt="bLJ1Rjiu4BthAsPziW7R0XPxsbDT9zscS1ArSbhiIQ2fiSGDHGeaPTLOzD_xA2cEM_HI7mIBcfatRzuRll51kD0rccPRQu9GXbrneqJbH5Ey5srxBZBH-rdoXp9IToLJ7KBh_qvJ9_frfKBT7JhFJYAPJLXBswIj5YQMNFbGQdL8jt-jidZqTBzB6-43EnmL5xXrYzWasMt-VNpQ5r_kzk-BtUq_jmytyqMI11KqqoMMfjPelkCJQ_f…" src="https://github.com/user-attachments/assets/177ec0c2-19c3-45c7-a39c-49b1ff77ac47" />

### 9.3 Components Diagram
<img width="2352" alt="image" src="https://github.com/user-attachments/assets/bf40e7e8-0892-460d-8a41-c925a20c7254" />


## ⁠10. Data model - Entity relationship diagram
<img width="458" height="606" alt="image" src="https://github.com/user-attachments/assets/6a9ddcce-b0d6-4680-b282-b62a5174d7a4" />


## 11. UI Mockups
[Mockups](https://lovable.dev/preview/0pk5jZ5vXoi8ojCgEJfBZA2P9FAO4rJg)