# Installation guide
## Requirment
node version 

### A beautiful UI Kit and Admin for Tailwind CSS and VueJS.

Start your development with a Free Tailwind CSS and VueJS UI Kit and Admin. Let Vue Notus amaze you with its cool features and build tools and get your project to a whole new level.

Vue Notus is Free and Open Source. It features multiple HTML and VueJS elements and it comes with dynamic components for VueJS.

It is based on [Tailwind Starter Kit](https://www.mlabfactory.it/learning-lab/tailwind-starter-kit/presentation?ref=vn-github-readme) by Mlab Factory, and it is build with both presentation pages, and pages for an admin dashboard.

Speed up your web development with a beautiful product made by <a href="https://creative-tim.com/" target="_blank">Mlab Factory </a>.
If you like bright and fresh colors, you will love this Free Tailwind CSS Template! It features a huge number of components that can help you create amazing websites.

### Installations
* Clone the repository on your computer with the command git clone git@github.com:BudgetControl/Pwa.git.
* Enter the repository directory with the command cd Pwa.
* checkout on the last stable version branch for dev environment
* Copy file .env.example on .env 
* You have three ways for execute pea application on local machine
* 1 Install node JS on you machine and run `nom run install:clean`
* 2 Creation of the dockerfile container with Node JS
   docker-compose -f docker-compose.yml -f docker-compose.node.yml up -d
* 3 Creation of the dockerfile container with Apache (PROD environment )
   docker-compose -f docker-compose.yml up -d
  * you must edit the /etc/host file with dev.budgetcontrol.cloud 127.0.0.1
* Wait composer install into docker container are finished
* Enjoy
   insert url http://localhost

# Infrastructure
## Overview
The application is based on [Vue Notus](https://github.com/creativetimofficial/vue-notus) fork 
BudgetControl is a front-end application built using the Vue.js framework. Vue.js is a progressive JavaScript framework for building user interfaces, known for its simplicity and flexibility. In BudgetControl, Vue.js plays a crucial role in creating a dynamic and responsive user experience.

## Key Features of Vue.js in BudgetControl
### 1. Component-Based Architecture
Vue.js follows a component-based architecture, allowing the application to be broken down into modular and reusable components. This makes the codebase more maintainable and facilitates the development of complex user interfaces.

## 2. Reactive Data Binding
Vue.js utilizes reactive data binding, enabling real-time updates to the user interface whenever the underlying data changes. This ensures a seamless and interactive experience for users as they interact with different features within BudgetControl.

## 3. Single Page Application (SPA) Capabilities
BudgetControl leverages Vue Router to implement a single-page application (SPA) architecture. This enables smooth navigation between different views without the need for full page reloads, resulting in a faster and more responsive user interface.

## 4. State Management with Vuex
The application state is managed efficiently using Vuex, the state management library for Vue.js. Vuex provides a centralized store for managing state across components, making it easier to handle shared data and maintain consistency in the application.

## 5. Form Handling and Validation
Vue.js simplifies form handling and validation in BudgetControl. The framework's reactivity makes it straightforward to manage form inputs and perform real-time validation, ensuring data integrity and a user-friendly experience.

## 6. API Communication with Axios
To interact with the back-end services, BudgetControl uses Axios, a promise-based HTTP client. Vue.js seamlessly integrates with Axios, allowing the application to make asynchronous requests to the server for data retrieval and updates.

## 7. Custom Directives and Filters
Vue.js allows the creation of custom directives and filters, providing flexibility in enhancing the application's functionality. BudgetControl leverages these features to implement custom behaviors and formatting options tailored to the specific needs of the financial management application.