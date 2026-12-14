# Group Work: Decompose a Monolith 3

## Completion requirements

In this exercise, you will train your skills on extracting services from a monolithic application.
Stay in the groups that you have chosen in the last class.

## The current implementation

![Architecture of the current monolithic webshop: Buyer (Human) → Frontend Software (Webshop Client) → Backend Software (User Management, Product Management, Order Management) → Database (MySQL). Frontend and backend are contained within the MonolithicWebshop system; the buyer and database are outside its system boundary. All backend modules share the same MySQL database.](instructions_current_implementation.png)

## The exercise

Your job is to extract each backend functionality into an own micro/nano service. Each service should have its own database. You need to design the software that the services can communicate but do not interfere with each other.

## The final software

- Every module should be separated from the monolith.
- Every service should have its own database.
- Implement a second module (different from the module that you have implemented and presented before) that you have identified in your documentation of the architecture.

In the next class, we will discuss your outcomes when you present your implementation in front of the class.
