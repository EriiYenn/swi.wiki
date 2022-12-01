# Requirements Engineering

This page explains the detailed process of creating **Requirements** from the stakeholder meetings. This process is a VERY first sketch of the system.

> The requirements work products are then developed to fully describe the system - **what** the system will do - in an effort that views all stakeholders, including customers and potential users, as important sources of information (in addition to system requirements).

Purpose of Requirements Engineering is:
- To establish and maintain agreements with the customers and other stakeholders on what the system should do.
- To provide system developers with a better understanding of the system requirements.
- To define the boundaries of (delimit) the system.
- To provide a basis for planning the technical contents of iterations.
- To provide a basis for estimating the cost and time to develop the system.
- To define a user interface for the system, focusing on the needs and goals of the users.

## Roles

Team Role | Information |
-- | -- |
Requirements Specifier | Creates and manages to create general requirements from stakeholder description (Use-Cases) |
Software Architect | Creates and manages software architecture documents based on requirements from Requirements Specifier |
System Analyst | Analyzes created requirements and documents, Creates glossary, and Manages overall Develop Vision |
Technical Reviewer | Reviews requirements |

## Tasks & Workflow

Each cycle will consist of in order:
1. Analyze problems with the team
2. Discuss & understand stakeholder needs
3. Define System
4. Manage the Scope of the System
5. Refine System definition

Initial and ongoing changes during Requirements Engineering will be logged in:
- Manage Changing requirements

```mermaid
flowchart TD
    S(Start) --> | New System | AP(Analyze Problem)
    S(Start) --> | Existing System | SN(Stakeholder Requirements)
    AP(Analyze Problem) --> | Understands | SN(Stakeholder Requirements)
    SN(Stakeholder Requirements) --> P(Problem)
    P(Problem) --> HE{{Does the output has any inconsistencies?}}
    HE{{Does the output has any inconsistencies?}} --> | Yes | AP(Analyze Problem)
    HE{{Does the output has any inconsistencies?}} --> | No | DS(Define System)
    DS(Define System) --> MSS(Manage Scope of System)
    MSS(Manage Scope of System) --> CdW{{Can do all the work?}}
    CdW{{Can do all the work?}} --> | Yes | RS(Refine System definition)
    CdW{{Can do all the work?}} --> | No | SN(Stakeholder Requirements)
```

---

### Analyze problems with the team

Assigned roles:
- System Analyst

Workflow:
1. Creates a Glossary
2. Connect Actors with Use-Cases
3. Develop a Vision

**Glossary:** consists of commonly-used terms in the project which are consistently used.

**Develop Vision:** describes how to develop the overall vision for the system, including the problem to be solved, the key stakeholders, the scope/boundary of the system, the system's key features, and any constraints.

Output:
- Glossary
- Use-Cases
- [Vision](https://github.com/EriiYenn/swi/blob/main/vision-template.docx)

*Example vision can be found [here](https://github.com/EriiYenn/swi/blob/main/vision-template-example.docx)*

__Graph:__
```mermaid
flowchart LR
    subgraph SA_Workflow [System Analyst]
    G(Glossary) --> | Creates | IU(Create Initial Use-Cases)
    IU(Initial Use-Cases) --> | Connects Actors with Initial Use-Cases | A+IU(Complete Initial Use-Cases)
    G(Glossary) --> | Develops | V(Initial Vision)
    
    click V "https://github.com/EriiYenn/swi/blob/main/vision-template.docx"
    end
```

---

### Discuss & understand stakeholder needs

Assigned roles:
- System Analyst

Workflow:
1. Creates a Glossary
2. Composes Stakeholder requests
3. Develop Stakeholder Vision
4. Connect Use-Cases with Actors
5. Develop Additional specifications

**Additional Specifications:** This task captures the requirements that do not apply to specific use cases.

Output:
- Glossary
- Stakeholder Requests
- [Vision](https://github.com/EriiYenn/swi/blob/main/vision-template.docx)
- Use-Cases
- Additional Specification

__Graph:__
```mermaid
flowchart LR
    subgraph SA_Workflow [System Analyst]
    SR(Stakeholder Requests) --> | Creates | V(Initial Stakeholder Vision)
    SR(Stakeholder Requests) --> | Writes down | G(Glossary)
    V(Initial Stakeholder Vision) --> | Connects Actors with Stakeholder Use-Cases | A+SU(Stakeholder Use-Cases)
    A+SU(Stakeholder Use-Cases) --> | Extends | AD(Additional Specification)
    SR(Stakeholder Requests) --> | Creates | AD(Additional Specification)
    
    click V "https://github.com/EriiYenn/swi/wiki/vision-template.docx"
    end
```

---

### Define System

Assigned roles:
- System Analyst

Workflow:
1. Develop a Vision
2. Creates Glossary
3. Connect Use-Cases with Actors
4. Creates Additional specifications

After Stakeholder & Developer Vision and Requests are decided on, these requirements are forwarded to this task.

Output:
- Glossary
- [Vision](https://github.com/EriiYenn/swi/blob/main/vision-template.docx)
- Use-Cases
- Additional specification

__Graph:__
```mermaid
flowchart LR
    subgraph SA_Workflow [System Analyst]
    V(Developed Vision) --> | Writes down | G(Glossary)
    V(Developed Vision) --> | Connects Actors with System Use-Cases | A+SU(System Use-Cases)
    A+SU(System Use-Cases) --> | Extends | AD(Additional Specification)
    
    click V "https://github.com/EriiYenn/swi/wiki/vision-template.docx"
    end
```

---

### Manage the Scope of the System

Assigned roles:
- System Analyst
- System Architect

Workflow:
1. Develop System Vision > System Analyst
2. Prioritize Use-Cases > System Architect

Vision is developed from Stakeholder Requests given by System Analysts and Time plan given by Project Management.

**Prioritize Use-Cases:** This task is where the use cases from previous tasks are prioritized, so that their order of development can be decided.

Output:
- System Vision
- Software Requirements
- Software Architecture Document

---

### Refine System definition

Assigned roles:
- Requirements Specifier
- System Analyst

Workflow:
1. Create detailed Use-Cases > Requirements Specifier
2. Create detailed Software Requirements > Requirements Specifier
3. Develop Additional specification > System Analyst

Output:
- Improved Use-Cases
- Improved Software Requirements
- Improved Additional specification

---

## Example
This example presents a view of the overall requirements of a Solar Panel information system.

**Functional Requirements**:
1. System shall communicate with solar panels through WiFi
2. System shall communicate with batteries through WiFi
3. System shall read the battery status and other information
4. System shall track energy usage
5. System shall notify the user through SMS or email when there is a problem
6. System must provide recommendations for better energy usage
7. System shall have a contact form to submit any feedback
8. System shall archive energy usage data for the past 3 months and display it on demand
9. System shall send energy usage statistics to the energy provider
10. System shall manage to switch between battery and grid on user demand

**Practical (non-functional) Requirements**:
1. System shall have user authentification
2. System shall be usable on popular platforms (Windows, Linux, OSX, ...)
3. System must not be slower to reply than 100ms
4. System shall be translated into large world languages (English, Spanish, ...) and Czech
5. System shall be responsive on mobile devices
6. System shall run on major browsers (Chrome, Firefox, Edge)
7. System shall have a simple user interface for easy navigation
8. System shall not be maintained for longer than 2 hours
9. System shall perform without failure in 97% of use cases during the month
10. System shall have a date format of "DD.MMM.YY" (e.g. 01 MAY 22)