# Use Case and Class modeling

This page includes:
- Brief Use-case diagram of the system
- Analytical remarks about Use-cases
- Use-case reference sheet example
- OCL documentation

## Use-case modeling
![Use-case diagram](https://raw.githubusercontent.com/EriiYenn/swi/bb077cc4bfa50a317ddf0d1558bdec002ee84d58/use-case-diagram.svg "System Use-case diagram")

#### UC10
- `Use case 10`: Use the application
- **Level:** Summary
- **Precondition:** None
- **Success Guarantees:**
  1. User [logs](#UC11) on
  2. User displays [solar panel](#UC7) or [battery](#UC2) information

#### UC11
- `Use case 11`: Authenticate user
- **Level:** Subfunction
- **Precondition:** None
- **Success Guarantees:**
  1. User fills in username and password
  2. System checks the credentials with the database
  3. System approves and shows the application dashboard

#### UC2
- `Use case 2`: Display battery information
- **Level:** Subfunction
- **Precondition:** User is logged on
- **Success Guarantees:**
  1. User checks the battery status
  2. User can [archive](#UC6) battery usage data

#### UC7
- `Use case 7`: Display solar panel information
- **Level:** Subfunction
- **Precondition:** User is logged on
- **Success Guarantees:**
  1. System recommends a better energy usage plan
  2. User can follow the instructions
  3. User can [archive](#UC6) solar panel usage data

#### UC6
- `Use case 6`: Archive energy usage data
- **Level:** Subfunction
- **Precondition:** User is logged on
- **Trigger:** User wants to archive data
- **Success Guarantees:**
  1. User chooses the time interval
  2. User saves the data to his local device
  3. System offers to send it to the energy provider
  4. System sends it to the energy provider

**Below is displayed detailed view of the steps in Use case 6**
- User can choose from 1-day, 1-week, 1-month, and 3-month time intervals
- System saves it to a local device in CSV or PDF format
- Sending the energy usage data to the energy provider is optional, but recommended

### References
![Use case References example](https://github.com/EriiYenn/swi/blob/main/SWI%20I%20-%20UC%20References.png "Use case References example")
- References are presented in a spreadsheet where every change and outcome is noted for further planning.
- Every row represents one task OR system function to process (initialize, review, complete).

## Class modeling
![Class diagram](https://raw.githubusercontent.com/EriiYenn/swi/0550ef2f2baa96a443925d160a43aed6e58554e8/class-diagram.svg "System Class diagram")

*OCL examples:*

The runtime of batteries must be greater than the runtime of solar panels.
- **context** SolarPanel
- **inv:** `self.energyOutput.runtimeInSeconds >= self.runtimeInSeconds`

When a problem with a solar panel is raised, it must be turned off.
- **context** SolarProblem
- **inv:** `self.problemSolarPanel.active = False`

All freshly installed solar panels must be turned off by default
- **context** EndUser
- **init:** `self.SolarPanelGrid->forAll(solarPanel | solarPanel.active = False)`

All energy providers must have a unique email and their identifier
- **context** EnergyProvider
- **inv:** `EnergyProvider.allInstances()->(isUnique(email) and isUnique(providerID))`