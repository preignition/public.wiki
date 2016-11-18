# Pre-Ignition App

Product Feature Set 

## *This Product Feature Set document covers product definition and features to be released for the version 1.0 of the Pre-Ignition app.*

* * *


## Introduction

The Pre-Ignition App is a innovative and interactive web application designed for entrepreneurs - initially in Bangladesh - who are serious about growing their businesses and need to access finance in order to achieve this.

The application guides them through a series of questions covering a wide scope of business segments. At the end, users are provided with a detailed scoring dashboard reflecting their state of readiness before applying to finance institutions, along with personalized and tailored guidance.

## Vision

### Product Vision

The vision is three-fold:

* With the Pre-Ignition app, we want to help entrepreneurs (Small Medium Enterprise, SME) get ready to raise investments to grow their businesses. Initially, the app will focus on the agribusiness sector in Bangladesh. Ultimately, we want to cover a wider range of sectors and geographical areas, with a special focus on social enterprises.
* The application will help accelerators and impact investors identify and select SME with high growth potential.
* Finally, development organisations and research institutions will have access to detailed, real-time and interactive analytics and visualization of the SME and social enterprise landscape.

### Design Vision

The Pre-Ignition app follows [Material Design](https://www.google.com/design/spec/material-design/introduction.html#) principles, synthesizing classic principles of good design with the innovation and possibility of technology and science. This design approach uses a paper metaphor with rules for the design, location, movement, transformation, transition and animation of objects on screen. 

Material Design material is grounded in tactile reality, inspired by the study of paper and ink, yet technologically advanced and open to imagination and magic. Surfaces and edges of the material provide visual cues that are grounded in reality. The use of familiar tactile attributes helps users quickly understand affordances. Yet the flexibility of the material creates new affordances that supercede those in the physical world, without breaking the rules of physics.

### Development Vision

The development approach for the Pre-Ignition app is inspired by Agile Software development methodology, a set of principles for software development in which requirements and solutions evolve through collaboration between product stakeholders. 

Agile software development focuses on keeping code simple, testing often, and delivering functional bits of the application as soon as they’re ready. It promotes adaptive planning, evolutionary development, early delivery, and continuous improvement, and it encourages rapid and flexible response to change.

Life early-stage application preview is already available [here](https://readiness.firebaseapp.com/). In order to encourage continuous improvements and stakeholders’ ownership and buy-in, feedback, commenting and discussion tools will be embedded into the application at an early stage.

### Business Vision

To be discussed …

## Product

While architectured around wider user-cases, version 1.0 of the Pre-Ignition app covers a well defined sector.

 

Primary users will be entrepreneurs and SME from agri/agro business sector. The app will then help accelerators, impact investors from the same business sector identify and prioritize SME according to their respective criteria.

It is expected that a large portion of primary users will access the app through mobile devices. Therefore, the app is responsive and mobile ready, dynamically adapting to various screen size. 

### Information Architecture

#### SME and entrepreneurs

The Pre-Ignition starts by asking a series of screening questions designed to find out about users’ business and financing needs. A tailored and detailed survey is then proposed. Survey questions are similar to questions a bank, venture capital investor or impact investor would ask. They are based around 8 core areas,

1. Current financial position and performance,
2. Business model,
3. Social impact,
4. Market potential,
5. Growth plan and investment logic,
6. Team,
7. Operations, and
8. Governance.

![Early stage preview of the entrepreneur survey.](images/questionnaire.png)*Early stage preview of the entrepreneur survey.*

The survey is supported by video tutorials where active investors in Bangladesh elaborate about how they make their investment decisions. Watching these tutorial help users fill in the survey and as well as introduce some of the active early stage angel investors and venture capital funds currently active in Bangladesh.

Based on the provided information, entrepreneurs and SME are then provided with a detailed score-card as featured in the pictures below.

![Interactive scoring analytics.](images/analytics-top.png)*Interactive scoring analytics.*

![Detailed scores against 8 core areas, along with business advices and guidance.](images/analytics.png)*Detailed scores against 8 core areas, along with business advices and guidance.*

#### Impact Investors and Accelerators

*To be discussed - we might feature a dynamic tools for selecting top candidates according to criteria defined by investors. Only investors account would have access to this set of features.*

### Technical Architecture

#### Front End

Front end technological choices are driven by following criteria:

* Well maintained, active, elegant and documented libraries
* Coding styles that encourage separation of data layer from presentation/view layer
* Tools known to work well together
* Tools built for the modern web
* Minimum set of tools to avoid complex code dependencies
* User Interface driven by Material Design
* Mobile ready and responsive

The front-end technical architecture is hence build around:

* Polymer 1.0 / modern webcomponents approach for the main building blocks and architecture and client-side business logic,
* d3.js for building the analytics, together with crossfilter.js (rapid handling of large dataset) and dc.js for some charts and interactive behaviors.

#### Back End

Back-end comprises of 2 different schema-less and no-sql databases. [the first one - firebase - ](https://www.firebase.com/)handling real-time survey data and multiple users interactions, while the [other one - eXist-db -](http://exist-db.org/) acting as a more traditional web server and application platform.

Firebase offers a very rich and pleasant set of features : real-time data, push notification enabling multiple users interaction if needed, security rules, powerfull authentication, offline capacities and synchronization, mobile ready, easy hosting and deployment, SSL - encryption - by default.

eXist-db is an XML database and feature-complete platform that covers everything to build complex applications. Handling XML natively, it integrates well with Polymer’s webcomponents architecture.

Front-end and back-end communication is channeled through RESTful API calls. 

## Features

### Overall

* Mobile ready and reactive,
* Offline support,
* Evergreen browser support,
* Secure (authentication, rule-based data access rights, role-based features like *normal user, admin, donor, ...* )
* Attractive, modern and rich user-experience
* Advanced feedback mechanism on the app features so as to facilitate stakeholders engagement into collaborative building of the tool. 

### User accounts

User login (signing in and up) / user profile with editable personal details (e.g. name, contact, picture).

### Entrepreneurs

* Fully tested survey tailored for targeted agri businesses,
* Basic investment readiness ‘scorecard’,
* Online training videos embedded within the survey, enriching the user’s experience,
* Multi-lingual (English/Bangla) survey questionnaire 

### Impact Investors / development agencies 

* Interactive anonymized data visualization/analytics 

### Security

Both Back-end (firebase and eXist-db) offer a set of advanced security and authentication rules that are enforced in the application.

Firebase provides a flexible, expression-based rules language to easily define how data should be structured and when your data can be read from and written to. Combined with the app login service for authentication, we define who has access to what data and keep all of user’s personal information secure. The Security rules live on the Firebase servers and are automatically enforced at all times.

## Product Roadmap

We believe the Pre-Ignition app has a wider potential in terms of business sector, application scope and geographical coverage. 

In this section, we outline future possibilities for further development, eventually initiating a dialogue with interested stakeholders.

* Take further advantage of real-time features of the selected technology.  For instance, engaging users in peer sharing/learning/mentoring, rich multi-users online learning and trainings, linkages with impact investors,  etc,
* Project/Activity Monitoring, impact assessment, tracking of business performance over time - once registered in the app, it is easier to integrate monitoring/reporting into a richer user experience. 
* Improve the level of data certification, introducing for instance  different levels of certification (self assessment, partial verification by providing certified document via the app, full verification),
* Wider Sector coverage (non agri/agro)
* Wider geographical coverage

