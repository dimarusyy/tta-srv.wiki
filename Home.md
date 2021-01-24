#General Information
## Motivation
Many people are cooperating with customers and do some job for them as a contactors.
The job itself is formalized as a list of tasks people are doing bases on some requirements and constraints.

For example, technical writer do multiple translations of texts during workday and each translation is a task that is completed and should be accepted by customer and paid.

We are going to allow people, working on contract basics to report their time they spent for completing a task; and the same time we want to give 
guarantees for customer task is not being cheated by an employee.

## Roles
* employee - a person that is doing a job for customer
* customer - a person or organization that requested some job to be done by employee
* task - a time-limited job

## Solution
The goal could be achieved by installing special software (Agent) that allows employee to report time being spent for specific task and reporting this time to a server (Backend Service) periodically.

## Requirements
* allow customer to create/assign tasks for employee 
* specify constraint for task (working hours, task duration, etc)
* allow user to start/stop time tracking activity
* gather user activity (mouse moves, keyboard, etc)
* stop tracking activity if idle
* deliver user activity to Backend Service
* work in offline mode

## Supported OS
* Windows
* Linux
* MacOS X

## Limitations
* Delivering reports during some time-frame requires connection of Agent to Backend Service

# Architectural Design
## Components
![Components](https://github.com/dimarusyy/tta-srv/blob/master/docs/components.jpg)

## Agent 
![Sequence Diagram](https://github.com/dimarusyy/tta-srv/blob/master/docs/AS%20-%20sequience.jpg)
![Use-case Diagram](https://github.com/dimarusyy/tta-srv/blob/master/docs/AS%20-%20use-case.jpg)

