Welcome to the -INF2001-Team-Project wiki!

# Ambulance Services Workload Management System - Planning Phase

## Introduction
This project involves planning and designing a **Web-based workload management system** for an ambulance team at a major hospital. The system will help streamline staff availability, job assignments, and ambulance utilisation, ultimately improving operational efficiency.

Our focus is on the **requirements gathering** and **design phase**, with detailed UML diagrams to illustrate the functionality, including use case, activity, class, sequence, and component diagrams.

## Problem Statement
Managing staff workload and ensuring sufficient ambulance coverage is a challenge. Manual scheduling can lead to errors, uneven workload distribution, and under-utilised ambulances. Our system aims to automate and optimise workload management to ensure that ambulance services run smoothly while improving work-life balance for employees.

## Objectives
1. Develop UML diagrams to model the system, ensuring it meets client requirements.
2. Provide detailed requirements and use case descriptions to map out system functionalities.
3. Design an architecture pattern to support efficient job allocation, visualisation of staff workload, and ambulance utilisation.
4. Incorporate **black-box** and **white-box** testing strategies for system validation.

## Diagrams
1. **Use Case Diagram**:
   - Shows the interactions between the system and users (e.g., manager, staff, IT administrator).
   - Focus on visualising staff availability, job assignments, and ambulance utilisation.

2. **Activity Diagram**:
   - Represents the workflow of job allocation and staff interaction with the system.

3. **Class Diagram**:
   - Models the core system classes, such as *Staff*, *Manager*, *Ambulance*, and *Assignment*.

4. **Sequence Diagram**:
   - Visualises the interactions between system components during key processes (e.g., assigning jobs, viewing staff availability).

5. **Component Diagram**:
   - Shows how different components of the system interact to fulfill user requirements.

## Architectural Design
- We will choose a **Microservices Architecture** to ensure that different functionalities (job allocation, staff management, etc.) are modular and can be independently updated.

## Testing Strategies
- **Black-box Testing**: Develop decision tables and test cases to ensure the system handles various staff availability and job assignment scenarios.
- **White-box Testing**: Use pseudocode and control flow graphs to validate internal logic, including the job allocation algorithm.

## Team Members and Roles
- **Yi Herng** - Team Lead: Coordinates the project, ensures team alignment with milestones, and manages communication with the client.
- **Jun Wei** - Tech Lead (Architect): Oversees the technical design, including UML diagrams and system architecture.
- **Nicholas** - Full-Stack Developer: Designs both backend and frontend systems and ensures integration between the two.
- **Hai Swee** - Front-End Developer: Focuses on creating user-friendly interfaces for managers and staff.
- **Shu Jun** - Back-End Developer: Implements the core functionality, including job assignment and availability tracking.
- **Qi Yun** - QA Engineer: Develops testing strategies (black-box and white-box) and validates the system against the requirements.

---

**References**
- INF2001 Lecture Materials
- Additional references as needed for the project.
