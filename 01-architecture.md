                                                                                                    # PROJECT : CAMPUS RAPIDBITE
    ##1. WHAT IS SOFTWARE ARCHITECTURE?

    Software architecture refers to the overall structure of an application.It explains how different parts of the system are organised, how they communicate and how they work together to achieve the applications purpose.
    For Campus Rapidite,we will use a THREE-TIER architecture.
    ###THE THREE MAIN LAYERS
    ####1. PRESENTATION LAYER (FRONTEND)
    *This is the part of the application that users interact with.
    -Students can register and log in.
    -Students can view available food and prices.
    -Students can add meals to their cart.
    -Vendors can manage and view orders.
    ####2. APPLICATION LAYER (BACKEND)

    This is the brain of the application.
    -It processes requests from the users.
    -It manages users authentication.
    -It processes food orders.
    -It calculates the total cost of orders.
    -It manages paymets verifications and notifications.
    ####3. DATALAYER(DATABASE)

     This layer stores and manages application information.
    -It stores studens account details.
    -It stores food menus and prices.
    -It stores customers orders.
    -It stores vendors information.
    ---

    ## 2. STEPS INVOLVED IN THE ARCHITECTURE
    The following steps explains how campus rapidbite works:
    1.A student opens the campus rapidbite application.
    2.The student registers or logs into thier account.
    3.The student browses availabe food and menus.
    4.The students select their preferred food and adds it to their cart.
    5.The student plaves a pre-orderand makes payments.
    6.The backend recieves and processes the order.
    7.The database stores the order information.
    8.The vender recieve the order notification and begins to prepare the food.
    9.The student recieves an update when the food is ready.
    10.The student collects the food from the vendor.
     
     ## 3. COMPONENTS OF THE BACKEND.
     The major components include:
    1. **User authentication**: Handles registration, login and account security.
    2.**User management**: Manage student,vendor and administrator accounts.
    3.**Food menu management**: Allows vendors to add,update and remove food items.
    4.**Order management**: Handles food orders,order confirmation and order tackling.
    5.**Payment management**:processes and verifies payments.
    6.**Database management**:stores and retrieves application information.
    7.**Notification system**:sends notification about orders and food readiness.
    8.**Admin management**:allows administrators to manage vendors,users and activites.
     
    ## 4. EXPLANATION OF THE BACKEND COMPONENTS
    ### 1.User authentication:
       This component ensures that only registered users can access their accounts.it handles registration,login and password security.
    ### 2.Food menu management:
       This allows food vendors to upload their available meals,descriptions,prices and availability.
    ### 3.Order management:
       This handles students food orders.It ensures that orders are reviewed,updated and processed as vendors prepare them.
    ### 4.Payment management:
       This handles payments made by students.It can imtegrate payments servcices such as paystack to allow secure online transactions.
    ### 5.Database management:
       This stores important information including student details, food menus,orders and student reciept.
    ### 6.Notification system:
       This sends updates to students when their orders ar confirmed,being prepared or ready for collection.
    ### 7.Admin management:
       This allows the adminstrator to monitor the application,manage vendors,manage users and resolve complaints.

    ## 5. REASONS FOR CHOOSING THESE TECHNOLOGIES:
    ### 1.React.js: React.js was selected because it makes it easier to build interactive user interfaces.it also supports reusable components,which can reduce development time
    ### 2.Node.js:Node.js was selected because it allows developers to use javascript for backend development.It is also suitable for handling multiple requests from stidents and vendors.
    ### 3.Express.js:Express.js was selected because it simplifies backent development.it makes creating APIs, managing routes and handling application requests easier.
    ### 4.PostgreSQL:PostgreSQL was selected because it is a reliable relational database.It can organise informations such as students account,food items,orders and payments.
    ### 5.Paystack: Paystack was selected because it supports online payments in Nigeria.This makes it suitable for students who want to pay for their food before collecting it.
    ## 6.HTML,CSS and JavScript:These technologies were selected because they provide the basic toold needed to develop a functional anf attractive web application

   




























































































