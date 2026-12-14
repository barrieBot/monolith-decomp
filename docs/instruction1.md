# Group Work: Decompose a Monolith 1

In this exercise, you will train your skills on extracting services from a monolithic application.
Get together in groups of 5 people.

## The current implementation

![Architecture of the current monolithic webshop: Buyer (Human) → Frontend Software (Webshop Client) → Backend Software (User Management, Product Management, Order Management) → Database (MySQL). Frontend and backend are contained within the MonolithicWebshop system; the buyer and database are outside its system boundary. All backend modules share the same MySQL database.](instructions_current_implementation.png)

## The exercise

Your job is to extract each backend functionality into an own micro/nano service. Each service should have its own database. You need to design the software that the services can communicate but do not interfere with each other.

## The final software

- Every module should be separated from the monolith.
- Every service should have its own database.
- Create an architecture documentation that covers at least the Solution Strategy (4), the Building Block View (5), and the Architectural Decisions (9) of the arc42 template. Use the information from refactoring a monolith to microservices. Make sure it is as detailed as possible. In the next block, you will implement parts of your software.

In the beginning of the next class, we will discuss your outcomes when you present your document in front of the class.
