# Introduction
Microservices architecture is an approach in which a single application is composed of many loosely coupled and independently deployable smaller components, or services.

# What are microservices?
Microservices (or microservices architecture) are a cloud native architectural approach in which a single application is composed of many loosely coupled and independently deployable smaller components, or services. These services typically
```go
- have their own technology stack, inclusive of the database and data management model;_
- communicate with one another over a combination of REST APIs, event streaming, and message brokers; and_
- are organized by business capability, with the line separating services often referred to as a bounded context._
```
While much of the discussion about microservices has revolved around architectural definitions and characteristics, their value can be more commonly understood through fairly simple business and organizational benefits:
```go
- Code can be updated more easily - new features or functionality can be added without touching the entire application
- Teams can use different stacks and different programming languages for different components.
- Components can be scaled independently of one another, reducing the waste and cost associated with 
  having to scale entire applications because a single feature might be facing too much load.
```

Microservices might also be understood by what they are not. The two comparisons drawn most frequently with microservices architecture are monolithic architecture and service-oriented architecture (SOA).

The difference between microservices and monolithic architecture is that microservices compose a single application from many smaller, loosely coupled services as opposed to the monolithic approach of a large, tightly coupled application.


![](https://github.com/Faisal-CSE/Tech-Documentation/blob/master/monolithic_vs_micro.png)