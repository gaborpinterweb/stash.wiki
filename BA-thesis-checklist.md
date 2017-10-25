## App service

As a user I want to be able to...

- [ ] create apps

## User service

As a user I want to be able to...

- [ ] run a standalone, fat-jar application with PostgreSQL
- [ ] interact with the application through a RESTful API
- [ ] register new users
- [ ] log in/out users and initiate user sessions
- [ ] perform user artifact actions (CRUD)

## Catalog service

As a user I want to be able to...

- [ ] perform catalog collection actions (CRUD) using the app secret

## Log (analytics) service / File upload service

As a user I want to be able to...

- [ ] perform log collection actions (CRUD) using the app secret **OR** file upload

# Stash App Designer

As a user I want to be able to...

- [ ] log in to the Stash App Designer using the app secret
- [ ] change the application's name and secret
- [ ] create and delete user artifact collections
- [ ] create and delete catalog collections
- [ ] create and delete log collections
- [ ] get a summarized view and analytics on all 3 services

# Report

## [Structure](https://docs.google.com/document/d/1PaGOy_fsDfyZvESFOPUeZ-LOE511RD7sasqr47BghvA/edit)

- Project definition (2-3 pages)
  - [ ] Motivation: Why this topic is important nowadays
  - [ ] Project objectives/goals: What is the expected result
  - [ ] Project tasks: What needs to be done
  - [ ] [The Clean Coder](https://www.goodreads.com/book/show/10284614-the-clean-coder)
  - [ ] Scope of the project and limitations: What is not an objective or a task
  - [ ] Brief description of the chapters that follow - one paragraph each
- State of the art and trends (4-5 pages)
  - [ ] Relevant knowledge gathered from studied modules and external sources
  - [ ] Compare alternative technologies, environments or languages
    - [ ] AWS
    - [ ] Firebase
    - [ ] Google Cloud
    - [ ] [Parse](http://parseplatform.org)
    - [ ] Mongo Atlas
    - [ ] Distributed software development
- Requirements specification and solution design (10-15 pages)
  - [ ] **Danny:** Problem formulation in a form of a set of questions ("Normally I say that 3 questions are the maximum. Because these will make sure that you continuously focus on the important topics, and your project doesn’t get “diluted” because of wandering into different directions.")
    - [ ] Why REST API is necessary (vs. SOAP?)
    - [ ] How it would be useful
    - [ ] General purpose backend solutions getting popular
      - [ ] Reinvent the wheel, solving the same problems over and over again
      - [ ] Maybe useful for 1) Prototyping and 2) Web agencies lilke Shape
    - [ ] Example question 1: What technologies needs to be applied in order to make this API future proof?
    - [ ] Example question 2: What is the best project management method that can be applied to this project?
    - [ ] **Once the need is established: How to structure a modular, reusable BaaS regarding both software architecture and database design (focus: database, java (dropwizard, gradle))**
    - [ ] **How to secure both the application and the application's users data (focus: web security (jwt))**
    - [ ] **One more question to put focus on RESTFULness and maybe usability (API interface, admin gui)**
  - [ ] Analysis: Who are the users and which are the intended user experiences
  - [ ] Specifications - formal functional and non-functional requirements
  - Design of the solution
    - [ ] System architecture
    - [ ] Data model
    - [ ] Visual interface
    - [ ] Algorithms and other components
    - [ ] Use graphics or visual presentation when possible
- Solution development and implementation (10-15 pages)
  - Software architecture
    - [ ] Packages
    - [ ] Distribution and installation
    - [ ] Supported interfaces
    - [ ] Input and output
    - [ ] Supported file formats
    - [ ] [REST Security](https://www.owasp.org/index.php/REST_Security_Cheat_Sheet)
    - [ ] [REST API Security the right way](https://stormpath.com/blog/secure-your-rest-api-right-way)
    - [ ] [API Keys](https://stormpath.com/blog/top-six-reasons-use-api-keys-and-how)
    - [ ] DB: Horizontal vs. Vertical scaling (NoSQL vs SQL)
  - Implementation and test environment
    - [ ] Test plan, test suits
    - [ ] Usability evolution
- Conclusions (1 page)
  - [ ] Brief summary: What has been done and what are the benefits
  - [ ] Recommendation: future extensions and upgrades
- Appendices
  - [ ] Reference of information sources, as many as possible ([template](http://www.ieee.org/documents/ieeecitationref.pdf))
  - [ ] Installation guide, if appropiate
  - [ ] User manual, if appropiate

## Topics

- User authentication using JWT
  - **Web security class**
    - [ ] CSRF
    - [ ] Cryptography (encryption and hashing)
- Database management (CRUD)
  - **Databases class**
    - [ ] Schema design
    - [ ] ER model
    - [ ] Normalization
    - [ ] Transactions
    - [ ] Keys, foreign keys, cascading
    - [ ] Implementation (SQL), migrations
  - **Web security class (SQL injection, XSS)**
- Architecture
  - **Development environments class**
    - [ ] Strongly typed, high-performance programming language (Java)
    - [ ] IDEs, Git
    - [ ] Apply frameworks for developing applications in a web context (Dropwizard)
    - [ ] Data exchange (DAL/DAO), seeds
    - Programming paradigms and practices
      - [ ] OOP, RX
      - [ ] MVC
      - [ ] REST
  - **Mobile development (Android)**
    - Java
      - [ ] Data types, data collections, classes, inheritance
- App designer
  - **Interface design class**
    - [ ] User stories
    - Visual Design
    - Information architecture
      - [ ] Layout
      - [ ] Groups
    - Interaction design
    - [ ] Responsiveness
    - [ ] User tests

