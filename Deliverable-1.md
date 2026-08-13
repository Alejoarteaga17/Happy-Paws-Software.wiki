## 1. Business Problem

Happy Paws Veterinary Clinic relies on paper-based workflows that slow down daily operations and hurt client confidence. Receptionists and veterinarians lose critical time locating physical pet files during appointments, and inconsistent note-taking leads to scattered medical histories. Additionally, manual vaccination tracking causes missed follow-ups, reducing recurring patient care. The clinic needs a centralized internal system to streamline patient records and automate care tracking without introducing unnecessary operational overhead.

---

## 2. Project Solution

Happy Paws Care Central is a streamlined, lightweight internal web application designed specifically for clinic staff (Receptionists, Veterinarians, and Clinic Managers) to digitize daily clinic operations. It provides a single dashboard to manage pet profiles, owner details, appointment logs, and preventative care schedules.

* **Pet & Owner Management:** A centralized repository linking owners to their pets, allowing rapid search by owner name, phone number, or pet tag.


* **Appointment Logging & Notes:** A simple log where staff record visit reasons, clinical notes, and treatment histories in a standardized format.


* **Vaccination & Care Tracking:** An automated status tracking module that highlights upcoming or overdue vaccinations and follow-up actions on a clear staff dashboard.


* **Role-Based Workflows:** Tailored interfaces to support quick check-ins by receptionists, clinical updates by veterinarians, and operational overview for the clinic manager.

## 3. Software Project Proposal
<details>

<summary> SPP </summary>
---

### Prepared For
* **Company:** Happy Paws Veterinary Clinic
* **Contact Name:** Pepito Perez
* **Address:** EAFIT University
* **Phone:** +57...
* **Email:** ...@eafit.edu.co

---

### Prepared By
* **Company:** AACCode
* **Authors / Team:**
  * Camila Vélez
  * Alejandra Suarez
  * Alejandro Arteaga
* **Contact Name:** Software Solutions SAS
* **Address:** EAFIT University
* **Phone:** +57 ...
* **Email:** aarteagah@eafit.edu.co

---

### Project Information
* **Project Name:** Happy Paws Software
* **Submitted To:** ...
* **Submitted By:** AACCode
* **Estimated Start Date:** August 6, 2026
* **Estimated Finish Date:** November 5, 2026

---

## 3.1 Project Overview
- Happy Paws Veterinary Clinic relies on paper-based workflows that slow down daily operations and hurt client confidence. Receptionists and veterinarians lose critical time locating physical pet files during appointments, and inconsistent note-taking leads to scattered medical histories. Additionally, manual vaccination tracking causes missed follow-ups, reducing recurring patient care. The clinic needs a centralized internal system to streamline patient records and automate care tracking without introducing unnecessary operational overhead.

## 3.2 Purpose & Goals
### Purpose 
- The primary purpose of this project is to design, develop, and deliver a fully functional internal web application for Happy Paws Veterinary Clinic. The software aims to replace paper-reliant processes with a digitized system for managing pet profiles, appointment logs, and vaccination tracking, while providing a clear test environment to validate core workflows prior to deployment.

### Goals
- Digitize Core Records: Centralize owner and pet profiles to allow instant lookup and eliminate physical paper folder reliance.
- Improve Care Continuity: Implement vaccination due-date tracking and clear appointment summaries to prevent missed follow-ups.  
- Ensure Functional Quality & Testing: Establish structured test cases and operational scenarios to thoroughly test system reliability and user flows for receptionists, veterinarians, and clinic managers.  
- Deliver Lightweight Internal Tooling: Build an easy-to-use, non-complex interface tailored strictly for internal staff without unnecessary operational overhead.

## 3.3 Scope of Work
The scope of work for **Happy Paws Care Central** focuses on delivering a functional Minimum Viable Product (MVP) tailored to internal clinic operations:

* Pet & Owner Profile Management: Centralized system to create, update, and search client records and pet profiles linked by owner details.
* Appointment Logging & Clinical Notes: Record daily visits, reason for appointments, and veterinarian clinical notes in a structured format.
* Vaccination & Care Tracking: Dedicated tracking module to log vaccination history and highlight upcoming or overdue care actions.
* Role-Based Access Control: Distinct views and permissions for Receptionists, Veterinarians, and Clinic Managers.
* Operational Documentation & Test Cases: Complete operational guide, documented sensitive data handling policies, and test cases for core workflow validation.

## 3.4 Out of Scope
To ensure clear project boundaries and a focused MVP delivery, the following features and capabilities are explicitly excluded from this phase of the project:

* E-Commerce & Billing: Online store functionality, product sales, inventory management, or payment gateway integrations.
* Telemedicine & Client Services: Patient portals, remote consultations, virtual visits, or client-facing messaging tools.
* Complex Notification Systems: Automated SMS, automated email triggers, or external messaging integrations (beyond basic, documented UI placeholders).
* Full Regulatory Compliance Tooling: Advanced compliance frameworks, HIPAA/GDPR audit tools, or complex regulatory software suites.

## 3.5 Obstacles & Risks
* Inconsistent Paper Record Migration: Legacy paper records may contain missing, contradictory, or unreadable historical data, leading to incomplete digital pet profiles upon initial setup.
* Staff Adoption & Workflow Friction: Clinic staff accustomed to traditional paper folders may experience a learning curve when adopting new digital logging workflows during busy appointment hours.
* Limited Wi-Fi & Connectivity Instability: Intermittent local network connectivity within the clinic could disrupt real-time access to patient files and appointment logs during active care.
* Scope Creep Regarding Client Notifications: Stakeholders may request active SMS or email reminders, which risks expanding the project beyond the intended simple placeholder architecture.
* Data Privacy & Sensitive Record Handling: Improper handling or exposure of owner contact details and patient medical notes requires careful operational protocol documentation without adding complex compliance tools.

## 3.6 Timeline/Milestones

### Overview

The development of **Happy Paws Care Central** follows a structured **13-week iterative Agile cycle** divided into four major phases. This approach ensures early validation of critical workflows—such as Owner/Pet lookup and Visit logging—while reserving dedicated time for QA testing, operational documentation, and user acceptance testing (UAT) prior to final deployment.

---

### Project Phases & Sprint Breakdown

#### Phase 1: Requirements Analysis & System Setup (Weeks 1–2 | Aug 06 – Aug 20)
*   **Focus:** Environment setup, technical architecture, and requirement alignment.
*   **Key Activities:**
    *   Initialize GitHub repository, folder structure, and development environments.
    *   Define database schema (ERD) for `Owners`, `Pets`, `Appointments`, `Vaccinations`, and `Users`.
    *   Establish Sensitive Data Handling Guidelines (`/docs/sensitive-data-policy.md`).

#### Phase 2: Core MVP Feature Development (Weeks 3–9 | Aug 21 – Oct 08)
*   **Focus:** Iterative development of core application modules.
*   **Key Activities:**
    *   **(Weeks 3–4):** Pet & Owner Management module (Create, edit, search owners/pets).
    *   **(Weeks 5–6):** Appointment Logging & Clinical Notes interface.
    *   **(Weeks 7–8):** Automated Vaccination Status Tracking Dashboard & Static Reminders UI.
    *   **(Week 9):** Role-Based Access Control (RBAC) implementation (Receptionist, Vet, Manager).

#### Phase 3: Testing, QA & Staging Deployment (Weeks 10–11 | Oct 09 – Oct 23)
*   **Focus:** Quality validation and user acceptance setup.
*   **Key Activities:**
    *   Deploy MVP application to a staging cloud environment populated with sample data.
    *   Execute End-to-End (E2E) test cases covering all primary workflows (lookup, visit logs, care tracking).
    *   Conduct bug triage and fix critical issues (targeting $\ge 95\%$ test pass rate).

#### Phase 4: Final Handover & Operational Sign-off (Weeks 12–13 | Oct 24 – Nov 05)
*   **Focus:** Training, operational documentation, and project completion.
*   **Key Activities:**
    *   Conduct User Acceptance Testing (UAT) review with Pepito Perez and clinic staff.
    *   Deliver end-user operational guides and system test reports.
    *   Obtain official client sign-off and execute final handover.

---

### Key Project Milestones

| Milestone ID | Target Date | Milestone Name | Description & Key Deliverable |
| :---: | :---: | :--- | :--- |
| **M1** | **Aug 20, 2026** | **Setup & Architecture** | Repository initialized, ERD finalized, and `.env` template configured. |
| **M2** | **Sep 03, 2026** | **Pet & Owner Module** | Owner registration and dynamic search lookup ($< 2$s) fully functional. |
| **M3** | **Sep 17, 2026** | **Clinical Visit Logging** | Standardized appointment notes interface completed and linked to pet profiles. |
| **M4** | **Oct 01, 2026** | **Care Tracker & RBAC** | Vaccination dashboard with status badges and RBAC permissions integrated. |
| **M5** | **Oct 23, 2026** | **Staging & QA Completion** | App deployed to staging URL with $>95\%$ E2E test case pass rate. |
| **M6** | **Nov 05, 2026** | **Final Project Handover** | Operational documentation delivered, UAT approved, and contract signed off. |



</details>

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

## 5. ⁠SoW using Lab 01 format
[Statement of work](SoW)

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