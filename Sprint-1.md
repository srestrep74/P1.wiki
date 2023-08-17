# 1. Introduction

## 1.1. Purpose
The purpose of the software being developed is to create a web platform that addresses the problem of the lack of information regarding the availability of places on the university campus. The main objective is to provide students and users with a tool that allows them to visualize the real-time occupancy of different spaces within the university through an interactive map.

The reasons for developing this software are:

* Facilitate informed decision-making
* Enhance user experience
* Optimize space utilization
* Promote interaction and collaboration
* Gather valuable data and analytics

## 1.2. Scope
The scope of the software under consideration is to create a system called "USpace". This system will provide users with a real-time interactive map displaying the occupancy status of different spaces within the university campus. Users will be able to see if each space is currently occupied or available and will also have the option to leave reviews and ratings for each location.

The application of the software aims to address the problem of the lack of information about the availability of places on the university campus. The main objective is to provide students and users with an efficient tool to make informed decisions on where to find available spaces, saving time and improving their productivity. Additionally, the system will encourage interaction and collaboration among members of the university community by enabling them to share their experiences and opinions about the various spaces.

The scope of the software is consistent with the higher-level objectives of optimizing the university campus and enhancing the user experience. It complements the system requirements specification by focusing on the specific functionality of real-time occupancy display and user interactions. The software aims to collect data for continuous improvement of campus facilities and services, aligning with the overall project goals.

## 1.3. Product Overview

### 1.3.1. Product Perspective
The "USpace" is an independent software product and not an element of a larger system. As such, it does not have direct relationships or interfaces with other related products within a larger system.

a) System Interfaces: The software will interact with the university's database or backend system to retrieve real-time occupancy data for different spaces on the campus. It will also communicate with the devices installed in the spaces to update the occupancy status.

b) User Interfaces: The user interface of the "USpace" will be a web-based platform accessible through standard web browsers. It will provide an interactive map displaying the occupancy status of spaces and allow users to leave reviews and ratings.

c) Hardware Interfaces: The software will have hardware interfaces with IoT devices installed in various spaces on the university campus. These IoT devices will provide occupancy data and receive input from users to update the status.

d) Software Interfaces: The "USpace" may require integration with the university's existing software systems, such as authentication and user management systems, to ensure a seamless user experience.

e) Communications Interfaces: The software will rely on network communications to receive occupancy data from IoT devices and update the system in real-time. It will also enable users to interact with the platform through web-based communication.

f) Memory: The software will utilize memory resources to store occupancy data, user reviews, and ratings. However, the memory requirements are not expected to be extensive due to the nature of the data being managed.

g) Operations: The system will operate continuously to provide real-time occupancy information to users. It will update the occupancy status based on inputs from users and data from IoT devices.

h) Site Adaptation Requirements: The "USpace" will be adaptable to different university campuses. It may require configuration settings to adjust the campus layout and information based on specific university requirements and preferences.

### 1.3.2. Product Functions
The "USpace" will have several major system capabilities that make it a valuable tool for users. It will provide real-time information on the occupancy status of different spaces within the campus, enabling users to make informed decisions on where to find available places for studying or working. The system will feature an interactive map, allowing users to easily visualize the occupancy of various spaces.

Furthermore, the platform will encourage user engagement by allowing them to leave reviews and ratings for each space. This feature will foster a collaborative environment where students and users can share their experiences and opinions about different locations on the campus.

One of the significant strengths of the system is its ability to collect and analyze data. The software will gather data on space occupancy and user interactions, providing valuable insights into space utilization patterns. This data-driven approach will enable administrators to make informed decisions on resource allocation, event planning, and overall campus optimization.

The system will operate within specific conditions, being accessible through a web-based platform. It will integrate with Internet of Things (IoT) devices placed in the spaces to receive real-time occupancy data. The continuous data updates will ensure that users have the most current information at their disposal.

Despite its numerous capabilities, the system will also face some constraints. To optimize performance, the software will carefully manage memory usage, handling occupancy data, user reviews, and ratings efficiently. Additionally, it will adhere to hardware and software interfaces to enable seamless communication with IoT devices and other integrated systems.

The "USpace" with its real-time information, interactive map, user engagement features, and data analytics capabilities, will greatly enhance the campus experience for both students and administrators.

### 1.3.3. User Characteristics
The intended groups of users for the "University Space Occupancy System" are:

1. University Staff: The primary users of the system will be staff of the university such as students, visitors, teachers, etc. . Some students may have limited technical expertise, while others may be more technologically savy. The system's user interface should be intuitive and user-friendly to accommodate users with diverse technical backgrounds.

2. Administrators: University administrators and facility managers will use the data analytics feature of the system. They are likely to have higher technical expertise and data analysis skills. The system should provide robust and insightful data visualization tools to cater to their specific needs.

### 1.3.4. Limitations

Definitivamente, con la descripción proporcionada de tu proyecto "USpace", puedes responder a la pregunta sobre las limitaciones de la siguiente manera:

1.3.4. Limitations

a) Regulatory policies: There may be legal and privacy regulations governing the collection, storage, and usage of user data, especially since the system involves personal information, user reviews, and ratings. Compliance with these regulations is essential to ensure data protection and user privacy.

b) Hardware limitations: The operation of IoT devices attached to each location may be subject to hardware limitations, such as signal range, battery life, and connectivity stability. These factors could impact real-time data transmission and accuracy.

c) Interfaces to other applications: The system's integration with Ubidots API and other potential interfaces must be well-designed and properly maintained to ensure seamless communication between different components.

d) Parallel operation: The concurrent operation of multiple IoT devices and users accessing the platform in real-time could impact the system's responsiveness and performance during peak usage.

e) Audit functions: Implementing comprehensive auditing functionalities to track user interactions, reviews, and changes within the system requires careful design to avoid excessive data storage and potential performance issues.

f) Control functions: Managing real-time occupancy updates and maintaining data consistency between the IoT devices, user interactions, and the map interface necessitates robust control mechanisms and synchronization.

g) Signal handshake protocols: Proper implementation of signal handshake protocols is crucial for accurate detection of space occupancy. Any issues with signal transmission or protocol synchronization could lead to incorrect occupancy information.

h) Quality requirements: The system must meet quality standards regarding data accuracy, real-time updates, and user experience. High reliability is necessary to ensure that users and administrators can make informed decisions based on trustworthy data.

i) Criticality of the application: Given that the platform impacts users' access to campus spaces, ensuring the system's stability and availability is critical to prevent disruptions in daily campus activities.

j) Safety and security considerations: Security measures are essential to protect user data, prevent unauthorized access, and ensure the integrity of the system. Additionally, the system should not compromise the physical safety of users relying on real-time occupancy information.

k) Physical/mental considerations: The user interface design should prioritize accessibility for users with varying physical and cognitive abilities, ensuring inclusivity and usability for all members of the university community.

## 1.4. Definitions
- User: Student, employee, administrator, or any person (including visitors) on campus using SpacesU.
- Administrator: An employee of the university has permission to disable or available spaces, as well as to view reports and statistics.
- Spaces: Sites within the university that users can use for various activities such as playing, eating, resting, etc.
- Frameworks: are tools that help developers build apps, websites, and digital systems. Since they function as blueprints for these different projects, frameworks can help programmers, developers, and coders conduct tasks more effectively.
- API: API stands for application programming interface, which is a set of definitions and protocols for building and integrating application software.
- Occupied_spaces: This is a space within the university that is marked as occupied when a user presses the bottom at that location.
- Reminder: If a user wants to know if a specific space is available at a specific hour he could set a reminder that notify the user (via email) of the occupation of the space at that hour.

# 2. References
## 2.1. Library space reservation system at EAFIT University
This system is provided by the university in order to book study spaces in the library (floors 1, 2, and 3). Additionally, it displays real-time space availability. It has been in operation since 2012, and the process for making a reservation is as follows:

### Log into the web application (using institutional credentials).
[[images/app.jpeg]]

### Viewing available spaces.
[[images/app_1.jpeg]]

### Selection of the desired space along with its specifications.
[[images/app_2.jpeg]]

### Notification of confirmed reservation (Additionally, an email with reservation information is sent).
[[images/app_3.jpeg]]

If you want to learn more about the system, you can visit Ball State University Libraries. Copyright (C) 2012 Ball State University Libraries, its developers.

## 2.2. Space occupancy system at the University of Malaga

"In the present invention, the system, in addition to indicating available spaces, is capable of remotely proceeding with online reservations through mobile devices of potential users (primarily smartphones), and allows on-site real-time occupancy management."

Despite not delving deeply into its implementation, they mention that their main focus is on 'real-time space occupancy management, and more particularly, on space reservation management and monitoring of their availability.

If you wish to obtain more information about this system, you can contact its developers at the following link:

https://umapatent.uma.es/es/patent/nuevo-sistema-de-gestion-de-ocupacion-de-espa679/

## 2.3 DINYCON

This system allows real-time control of occupancy within an establishment, providing security personnel and visitors with occupancy information through occupancy monitors, the internet, and a mobile app. The system employs high-precision sensors (with accuracy exceeding 97%) to ensure its reliability. It appears to have originated as a response to the recent Covid-19 pandemic, as its description emphasizes user safety across various spaces.

It offers analysis using AI algorithms and sends alerts to administrators when there is excessive occupancy in a specific area. The system utilizes automatic sensors, as demonstrated in their webpage video, thereby reducing potential human errors and enhancing monitoring efficiency. The system is based in Spain, and although they do not provide detailed cost information, indications suggest that pricing is personalized and contingent upon the monitored area's size and the number of sensors.

If you wish to obtain more information about this system, you can contact its developers at the following link:

https://www.dinycon.com/es/soluciones/control-de-aforo

# 3. Specific requirements
## 3. 1. External interfaces
- **IoT Device Interface**
    - Description: This interface is responsible for receiving occupancy/vacancy information from IoT devices placed in different spaces on the campus.
    - Source of Input: IoT devices with physical buttons (occupied: 1, vacant: 0)
    - Valid Range: 0 or 1
    - Units of Measure: None
    - Timing: Real-time on button press
    - Relationships: It's related to the output of space availability that will be displayed to the user.
    - Data Formats: Digital signal (0 or 1)
    - Command Formats: API requests for reading the devices and the state of the spaces.
    - End Messages: None


- **Leaflet Integration**
    - Description: This interface integrates the Leaflet API to display the map of the university campus to users.
    - Destination of Output: Main page shown to the users.
    - Valid Range: Latitude and longitude within the campus area
    - Units of Measure: Degrees (latitude and longitude)
    - Timing: Real-time for user interactions
    - Relationships: Linked to Web Application Interface
    - Screen Formats: Map visualization with overlays
    - Window Formats: Campus map section within the web application
    - Data Formats: Geojson
    - Command Formats: API requests for map display
    - End Messages: None

## 3. 2. Functions
RF1 - The system shall display an interactive map of the university, where the user can navigate and view the different spaces of the campus with his respective occupation. 
 
RF2 - If there are available or unavailable spaces in the university, the system’s map shall display them in real-time using blue color or red color respectively.

RF3 - The system shall provide the user with the ability to notify that he is using/vacating a space through an IoT button located at the user’s specific location in real time.

RF4 - If a user occupies a space within the university, the system shall identify this in real-time through the IoT device.

RF5 - The system should save a register of the occupation of a space over time, saving start and finish hour, date, and location.

RF6 - The system should provide the user with the ability to filter and search for specific available spaces in the university in real time.

RF7 - The system should provide the admin with real-time numerical data related to the most utilized spaces and average peak hours within the university.

RF8 - The system should allow the admin to filter data and charts based on a specific space to analyze its occupancy in detail.

RF9 - The system should display to the admin a line graph of the relationship of the occupancy over time across the university.

RF10 - The system should provide the admin with the ability to generate and download a report with the analysis of the data.

RF11 - The system should provide the admin with the ability to manage the spaces from the university

RF12 - The system could provide the user with the ability to set up notifications about the availability of places that he wants to use at a specific hour.

RF13 - The system could send a notification to the user if the space he has assigned is available via email.

RF14 - After the user leaves the place, the system could provide the user with the ability to rate the experience in that place and save these rates in a database.

RF15 - The system could provide the user with the ability to write comments about the place he has visited and save these comments in a database.
 
RF16 - The system could display for each space, the comments about it, and their rating in real-time.

RF17 - The system could provide detailed information about the spaces for the users.

RF18 - The system should provide a registration process that allows both users and administrator to create their accounts by providing necessary information like email and a password.

RF19 - The system should enable both users and administrator to securely log into their accounts with appropriate authentication.

RF20 - The system could allow users to make reservations for available spaces.

## 3. 3. Usability requirements
RU1 - The system should provide a responsive design to handle multiple screen sizes.

RU2 - The system should provide an interface usable by all audiences at the university (students, employees, visitants, etc.).

RU3 - The system should provide visual feedback for user actions, such as button clicks or form submissions.

RU4 - The system should provide a menu to the user, where he can find all spaces inside the campus.

RU5 - The system should maintain consistent navigation and layout elements across different sections to enhance user familiarity and ease of use.

RU6 - The system should offer search functionality that allows users to easily find specific information, spaces, or resources within the campus.

RU7 - The system should support various input methods (keyboard, mouse, and touch) to accommodate different user preferences and accessibility needs.

## 3. 4. Performance requirements
RP1 - The system should process and update occupancy data on the web page within 6-9 seconds of receiving the button press from the visitor, ensuring real-time information for other users.

RP2 - The system should support a minimum of 50 terminals (button devices) placed across the campus to capture occupancy/vacancy data.

RP3 - The system should be able to support at least 500 simultaneous users accessing the real-time occupancy data on the web page.

RP4 - The system must have the capacity to store and manage space occupancy data for at least 12 months, enabling historical analysis and trend reporting for campus analysis and planning purposes.

RP5 - The system must be capable of supporting at least 1000 registered users simultaneously on the web page to view real-time space occupancy.

RP6 - The system must have a 95% uptime during normal operating hours, ensuring that users can access real-time information without frequent interruptions.

RP7 - The system should respond to user interactions within 1 second to ensure a seamless and responsive user experience.

RP8 - During peak usage times, the average page load time shall not exceed 3 seconds to prevent user frustration.

## 3. 5. Logical database requirements

RL1 - The database must ensure the accuracy, consistency, and validity of the data it stores. This involves defining constraints and rules that prevent the insertion of invalid data and maintain data integrity.

RL2 - The database must provide efficient and reliable access to data, allowing it to create reports and data analytics in an efficient way.

RL3 - The database should adhere to normalization rules to eliminate data redundancy and improve data integrity.

RL4 - The database should support the generation of reports based on the stored data, allowing administrators to analyze and present information.

RL5 - The database must meet performance requirements, ensuring that data retrieval and manipulation operations are executed efficiently, even under heavy loads.

RL6 - The system should be required to save all data in Clever Cloud (MySQL).

RL7 - The database should support streaming data to update the spaces' information in real-time.

RL8 - The system should just allow a unique account for each user.

RL9 - The system should provide different information depending on the type of user (admin or normal user).

RL10 - The system should allow the user to create reminders only if the user is inside the database.

### Schema

[[images/db.png]]

## 3. 6. Design constraints
The system should be designed to use a relational database, preferably MySQL, for data storage and management.

The system should be developed using the Django framework to ensure a coherent and efficient code structure.

The system should be designed as a web application, allowing users to access and manage information through standard web browsers.

The system should be capable of integrating IoT devices that transmit information when a user presses a button. The platform should be able to receive, process, and display this data effectively.

The system must be capable of performing its procedures in real time, ensuring that users receive accurate and up-to-date information promptly.

# 4.Video

Link : https://clipchamp.com/watch/cMquBYFu9b7