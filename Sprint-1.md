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

## 1.4. Definitions
- User: Student, employee, administrator, or any person (including visitors) on campus using SpacesU.
- Administrator: An employee of the university has permission to disable or available spaces, as well as to view reports and statistics.
- Spaces: Sites within the university that users can use for various activities such as playing, eating, resting, etc.
- Frameworks: are tools that help developers build apps, websites, and digital systems. Since they function as blueprints for these different projects, frameworks can help programmers, developers, and coders conduct tasks more effectively.
- API: API stands for application programming interface, which is a set of definitions and protocols for building and integrating application software.
- Occupied_spaces: This is a space within the university that is marked as occupied when a user presses the bottom at that location.
- Reminder: If a user wants to know if a specific space is available at a specific hour he could set a reminder that notify the user (via email) of the occupation of the space at that hour.
- Reminder: If a user wants to know if a specific space is available at a specific hour he could set a reminder that notify the user (via email) of the occupation of the space at that hour.

# 2. References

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


- **StreetOpenMap Integration**
    - Description: This interface integrates the StreetOpenMap API to display the map of the university campus to users.
    - Destination of Output: Main page showed to the users.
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
