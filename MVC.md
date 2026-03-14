This project uses [Mojolicious](https://mojolicious.org/) as its web framework.
As a result, the application follows the **Model-View-Controller (MVC)** architectural pattern.

MVC is a software design pattern originally introduced in *Smalltalk-80* for building graphical user interfaces.
It separates an application into three main components:

* **Model** → application data and business logic
* **View** → presentation layer (what the user sees)
* **Controller** → request handling and application flow

This separation improves code organization, testability, and maintainability.

---

### Classical MVC Flow

```
         +------------+    +-------+    +------+
Input -> | Controller | -> | Model | -> | View | -> Output
         +------------+    +-------+    +------+
```

In the classical interpretation:

* The **Controller** processes user input
* The **Model** performs data manipulation and business logic
* The **View** renders the final output

---

### MVC in Modern Web Frameworks

Modern web frameworks — *including Mojolicious* — use a slightly adapted version of MVC.

Some application logic is commonly placed inside controllers to simplify request handling and reduce boilerplate.

```
            +----------------+     +-------+
Request  -> |                | <-> | Model |
            |   Controller   |     
Response <- |                | <-> | View  |
            +----------------+     +-------+
```

In this project:

* A **Controller** receives an HTTP request
* It validates and prepares incoming data
* It communicates with the **Model** to retrieve or modify data
* It passes the resulting data to a **View** (template or renderer)
* The **View** generates the HTTP response

---

### Important Note

MVC is a **guideline, not a strict rule**.

The goal is not to follow the pattern mechanically, but to use it to produce:

* clearer responsibilities
* easier testing
* better long-term maintainability

In practice, small deviations are acceptable if they improve readability or reduce unnecessary complexity.
