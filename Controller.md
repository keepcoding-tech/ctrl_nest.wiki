Controllers are responsible for handling **HTTP requests and responses**.

In this project, controllers act as the **entry point of the application logic**.
They coordinate request processing by validating input, calling helpers that contain business logic, and rendering the final response.

Controllers **must remain thin** and should not contain business logic or direct data manipulation.

---

## Creating a Controller

Controllers are located in:

```
lib
└── CtrlNest
    └── Controller
        └── Example.pm
```

A controller file must follow this structure:

```perl
package CtrlNest::Controller::Example;
use Mojo::Base 'Mojolicious::Controller', -signatures;

use CtrlNest::Helper::Example;
use CtrlNest::Validation::Example;

################################################################################

sub action {
  my $self = shift;

  # 1. Read request data
  my $param = $self->param('param');

  # 2. Validate input
  my $validation = validate_param($param);

  return $self->render(
    status  => 400,
    json    => $validation
  ) if $validation->{status} eq 'error';

  # 3. Call helper / business logic
  my $result = process_param($param);

  # 4. Render response
  return $self->render(
    status => 200,
    json   => $result
  );
}

################################################################################

1;
```

---

## Responsibilities

Controllers are responsible for:

* Receiving HTTP requests
* Extracting request parameters (query, body, headers, etc.)
* Validating incoming data using **Validators**
* Calling **Helpers** that implement business logic
* Rendering the HTTP response

---

## Rendering Responses

Controllers are the **only layer allowed to call `render`**.

This ensures:

* A single response strategy
* Predictable HTTP behavior
* Easier debugging and testing

Typical render patterns include:

### JSON response

```perl
return $self->render(
  status => 200,
  json   => $data
);
```

### Template response

```perl
return $self->render(
  template => 'example/index',
  data     => $data
);
```

---

## Keep Controllers Thin

Controllers should act as **traffic coordinators**, not as logic containers.

A good controller:

* Is short
* Reads like a request flow
* Delegates work to helpers and validators
* Clearly shows success and error paths

If a controller action becomes large or difficult to follow, it is a strong indicator that logic should be moved into a helper or validator.