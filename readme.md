LocalEats Backend

LocalEats is a FastAPI backend for a food delivery app. I kept the code split by feature so the project stays easy to read and easy to grow later.

The app starts from app/main.py. That file should create the FastAPI app and connect all the feature routes. From there, each feature folder handles one part of the product. app/api/v1 is for the route files. app/service is for the main business logic. app/models is for database models. app/schema is for request and response validation. app/db is for database connection setup like session creation and session management.app/core is for the AI models and other core features of the application. app/utils is for helper code that can be shared across all the features here i have kept the datetime.py for datetime formatting and i have a notification.py for notification handling across the application.

The usual flow is simple. A request comes into the controller file insid app/api/v1, like app/api/v1/user.py or app/api/v1/order.py. The controller takes the request and passes the work to the service. The service file contains the main business logic like adding a user, deleting a user, filtering users, creating orders, updating payments, and handling restaurant data. If data needs to be saved or fetched, the service talks to the model and the database layer. The schema file handles request and response validation in Swagger UI.

For realtime tracking and live updates, the project uses app/service/realtime_tracking.py. This can be connected to the order and notification flow so live status updates can be pushed to the user.

