# Terminology

This page lists and explains important terms and concept used in preignition.

## Tenant 
Multi-tenancy is an architecture in which a single instance of a software application serves multiple customers. Each customer is called a tenant. Tenants is given the ability to customize some parts of the application, such as color of the user interface (UI) or business rules, but they cannot customize the application's code.

## Program
In preignition, tenants customize their part of the application under a program entry and its settings. 
For example, the Agrobusiness booster (ABB) is a program.    

## Program Coverage
A program is deployed in several countries. We call this deployment a Program Coverage: it is a physical implementation of a program in a specific country (for example, ABB Bangladesh).  
A user of the application (e.g. an entrepreneur filling-in the readiness survey) will register his information (e.g user profile, business profile, readiness survey information) against - at least - one program coverage [see here on how it is actually working](misc#register-user-against-program-coverage).

## Steward
Some users have additional rights with regards to information registered against a program coverage. We call them steward. They have access to business information, business analytics, can initiate events/communication with users belonging to the same program coverage. 

>![assigning stewardship to program coverage.](images/admin-settings-coverage.png)*assigning stewardship to program coverage.*
