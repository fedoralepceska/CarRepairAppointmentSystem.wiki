# Car Repair Appointment System

## Introduction
The Appointment Management Application is a versatile tool designed specifically for the purpose of the college subject INSSSIOK. It serves as a comprehensive solution for managing car repair appointments, offering a wide range of features to streamline the scheduling, tracking, and communication processes. This documentation aims to provide an extensive overview of the application's functionalities, empowering users to effectively utilize its capabilities.

### Purpose and Scope
The primary objective of the Appointment Management Application is to simplify the complex task of managing appointments in the context of car repairs. It serves as a centralized platform where users can efficiently schedule appointments, track their upcoming tasks, and communicate with relevant parties. Whether utilized by individuals or businesses in the automotive industry, the application enhances productivity and organization, ensuring seamless appointment management.
### Key Functionalities
The application is structured into three main sections, namely the Dashboard, Appointments, and Create Appointment. Each section offers distinct features and tools tailored to specific needs:

Dashboard: The Dashboard section serves as the home page of the application, providing users with an overview of their appointments and essential information. It prominently displays upcoming appointments, allowing users to prioritize their tasks. Additionally, users can access a gallery showcasing relevant images and information to enhance the overall user experience.

Appointments: The Appointments section offers comprehensive functionality for managing and tracking appointments. Users can view a list of all appointments, filter and sort them based on date and/or issue, and access detailed information for each appointment. This section also includes a user-friendly calendar that provides a visual representation of scheduled events, ensuring efficient management of appointments. Users can quickly identify available and booked dates, aiding them in making informed scheduling decisions.

Create Appointment: The Create Appointment section empowers users to easily schedule new appointments. Through a user-friendly interface, users can input essential details such as car brand, issue, and preferred date. Once created, appointments seamlessly integrate into the calendar and list views, ensuring accurate tracking and organization.

### Audience
This documentation is intended for users of the Appointment Management Application, including individuals, businesses, and organizations involved in car repair and maintenance services. It provides a comprehensive guide for utilizing the application's functionalities effectively, enabling users to optimize their appointment management processes.

By following this documentation, users will gain a thorough understanding of the application's features, enabling them to efficiently schedule appointments, track their tasks, communicate with stakeholders, and streamline their overall appointment management workflow.

### Overview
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
The code for this method is the following: 

    public function store(Request $request): RedirectResponse{

        $validated = $request->validate([

            'date' => 'required|string|max:255',

            'time' => 'required|string|max:255',

            'car_brand' => 'required|string|max:255',

            'issue' => 'required|string|max:255',

        ]); $validated['status'] = 'Scheduled'; $request->user()->appointments()->create($validated); return redirect(route('appointments.index')); }

There are validations for all fields and those are: the fields are required and the maximum length of the user input should be 255 characters.
![Screenshot 2023-06-22 162645](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/aaa56895-b600-4de2-8b3f-23a80e8f17cf)
This controller also allows appointment editing. The logic here is the same as when creating an appointment, only the update() method is used and not create()
`$appointment->update($validated);`

![Screenshot 2023-07-02 181338](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/828a11b8-19a6-4d6f-9ccb-0e2cddbbb57e)

### Status Management
Users can change the status of an appointment from scheduled to canceled or vice versa. This feature allows for easy tracking and management of appointment statuses. Accordingly, the appointment status changes immediately.

![Screenshot 2023-07-02 181331](https://github.com/fedoralepceska/CarRepairAppointmentSystem/assets/61632446/ac2ff701-c5c8-4fc6-985e-035a2a18cfe0)

### Routing
The Appointment Management Application utilizes a routing mechanism to handle incoming requests and direct them to the appropriate controllers and actions. The application leverages the Laravel framework's routing system, which provides a clean and expressive syntax for defining routes. In the application's route file, routes are defined for different actions and endpoints, mapping them to corresponding controller methods. For example, a route might be defined to handle the creation of a new appointment, mapping it to the store method of the AppointmentController. This routing system ensures that incoming requests are properly routed to the relevant controllers for further processing.
Example route is the following which takes care of the /appointments url.

`Route::get('/appointments', function () {
    $search = request()->input('search');
    $date = request()->input('date');

    $appointments = \App\Models\Appointment::query()
        ->when($search, function ($query, $search) {
            $query->where('issue', 'like', "%{$search}%");
        })
        ->when($date, function ($query, $date) {
            $query->whereDate('date', $date);
        })
        ->with('user')
        ->get();

    return Inertia::render('Appointments/Index', [
        'appointments' => $appointments,
    ]);})->name('appointments.index')->middleware(['auth', 'verified']);`

### Controllers
Controllers play a crucial role in the application's architecture as they handle the logic and processing of incoming requests. The Appointment Management Application follows the MVC (Model-View-Controller) pattern, where controllers act as intermediaries between the user interface and the underlying data models. The application's controllers are responsible for tasks such as creating new appointments, retrieving appointment data, updating appointment statuses, and handling any other actions related to appointment management. Each controller contains methods that correspond to specific actions, such as store for creating appointments or update for modifying appointment details. Within these methods, the controllers interact with the application's models and services to perform the necessary operations.
In this application, we have defined the following controllers: AppointmentController, DashboardController, ProfileController. 

_The AppointmentController_ takes care of all functionalities connected with one appointment, such as the methods: index, filter, create, create, store, update and destroy. All this methods work above the appointment object that comes from the database and perform different HTTP requests.

_The DashboardController_ has only one method: index, which renders the Dashboard Component. All other functionalities are made on the client side using Vue.js.
Example index method:

`public function index(): Response
    {
        return Inertia::render('Dashboard', [
            'appointments' => Appointment::with('user:id,name')->latest()->get(),
        ]);
    }`

### Models
Models represent the data entities in the application and encapsulate the business logic related to those entities. In the context of the Appointment Management Application, models are used to represent appointments, users, and any other relevant entities. These models define the structure and behavior of the data, allowing the application to interact with the database and perform operations such as storing, retrieving, and updating appointment information. The application's models utilize the ORM (Object-Relational Mapping) capabilities provided by Laravel, which abstracts away the complexities of database interactions and provides a convenient and expressive way to work with the data.
In the application, the following models are created: Appointment, Dashboard, User.

_Appointment model_
Properties: date, time, car_brand, issue, status.

_User model_
Properties: name, email, password, foreign key with one-to-many relation to the appointment model.

_Dashboard model_
No properties.

### Services
In addition to controllers and models, the Appointment Management Application may employ services to encapsulate complex business logic or perform specific tasks. Services act as an abstraction layer, separating the implementation details from the controllers and models. For example, the application may have an EmailService that handles the sending of email notifications for booked appointments. This service could be responsible for formatting the email content, interacting with an email provider's API, and managing the email sending process. By encapsulating such functionality within services, the application promotes code reusability, maintainability, and separation of concerns.

The EmailService uses the log as mail_mailer. 
The flow goes as following: When new appointment is created, the users get an email notification that new appointment was created. In the mail there is a link to the new appointment.

## Conclusion
The Appointment Management Application offers a comprehensive set of features to simplify the management of appointments. From a dynamic calendar and upcoming appointment list to powerful filtering options and integrated email services, the application empowers users to efficiently schedule, track, and communicate regarding their appointments. Whether used by individuals or businesses, the application enhances productivity and organization, ensuring seamless appointment management.