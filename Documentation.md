# Car Repair Appointment System

## Introduction
The Appointment Management Application is a versatile tool designed to streamline the process of managing appointments. It offers a range of features that facilitate scheduling, tracking, and communication related to car repair appointments. This documentation aims to provide a comprehensive overview of the application's functionalities.
This application offers various car repair appointment functionalities which are divided into 3 main sections: Dashboard, Appointments, Create Appointment. The Dashboard Section acts as a home page in which the most general features are displayed: Upcoming appointments, Gallery and Info.
![Screenshot 2023-06-22 162524](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/6d3f7939-d4aa-4be2-9c62-bf853c6c4a2c)

### Authentication and Authorization:
The Appointment Management Application incorporates a robust authentication system that verifies user identities before granting access. Users are required to provide their credentials to ensure secure entry into the system. This application uses the Laravel provided authentication and authorization functionalities.
![Screenshot 2023-06-22 162507](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/75d616e1-3136-4aa2-ab11-9c2f277d2898)
![Screenshot 2023-07-02 181909](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/01fe4fb2-971f-40b9-b120-f6f319a44c56)

### Calendar
The application incorporates a user-friendly calendar that displays all booked appointments. The calendar provides an intuitive visual representation of scheduled events, allowing users to efficiently manage their appointments. The calendar is actually used from the JS library Full Calendar. 

In the calendar, all dates in which there are appointments booked are disabled i.e. the user can clearly see which days are full and which are free to be booked. For this functionality, I created a new Vue component in which I established all related functionalities. After that, I used this component in my Appointments section. The overview is below:
![Screenshot 2023-06-22 162559](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/7bd6a804-d062-4d5a-90a6-6d2ca7b5f0e4)

### Upcoming Appointments
A list of the three most imminent appointments is prominently displayed, enabling users to quickly access and prioritize their upcoming tasks. The list includes essential details such as the car brand and issue, ensuring that users have pertinent information at their fingertips.
This list is also wrapped up in a separate Vue component and then used in the Dashboard section.
![Screenshot 2023-06-22 162534](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/9c432dbe-61b4-467e-919a-de32868b1228)

### Appointment List
The application provides a comprehensive list of all appointments, allowing users to view and manage their entire schedule. Users can sort and filter appointments based on date and/or issue, enabling efficient organization and retrieval of specific information. The Vue component Appointment takes care of all logic inside it such as filtering, displaying, the popup menu for editing/changing status of a separate appointment and etc.
![Screenshot 2023-06-22 160028](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/b6c2c89f-4567-42be-ad6c-e6bf53af32db)

### Email Service
To enhance communication, the application incorporates an integrated email service. When an appointment is booked, the system automatically sends email notifications to the relevant parties, ensuring timely and accurate communication.

### Appointment Creation
Users can easily create new appointments through a user-friendly interface. The application prompts users to input essential details such as car brand, issue, and preferred date. Once created, appointments are seamlessly integrated into the calendar and list views.
The Create Appointment Component takes care of all related logic, while on backend in the AppointmentController the necessary functionalities are defined. 
![Screenshot 2023-06-22 162645](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/aaa56895-b600-4de2-8b3f-23a80e8f17cf)
This controller also allows appointment editing.

![Screenshot 2023-07-02 181338](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/828a11b8-19a6-4d6f-9ccb-0e2cddbbb57e)

### Status Management
Users can change the status of an appointment from scheduled to canceled or vice versa. This feature allows for easy tracking and management of appointment statuses. Accordingly, the appointment status changes immediately.

![Screenshot 2023-07-02 181331](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/ac2ff701-c5c8-4fc6-985e-035a2a18cfe0)

## Conclusion
The Appointment Management Application offers a comprehensive set of features to simplify the management of appointments. From a dynamic calendar and upcoming appointment list to powerful filtering options and integrated email services, the application empowers users to efficiently schedule, track, and communicate regarding their appointments. Whether used by individuals or businesses, the application enhances productivity and organization, ensuring seamless appointment management.