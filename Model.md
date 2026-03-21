In this project, the Model layer is implemented through **Helpers** and **Validators**.

They encapsulate business logic, validation logic, and database interaction, allowing controllers to remain thin and focused on HTTP concerns.

Database ResultSets and ORM details are documented separately.

---

## Location

Helpers and Validators are located under:

```
lib
└── CtrlNest
    ├── Helper
    │   └── Example.pm
    └── Validator
        └── Example.pm
```

---

## Creating a Helper

Helpers implement **business logic and database orchestration**.

A helper must follow this structure:

```perl
package CtrlNest::Helper::Example;
use Mojo::Base -base;

use Exporter 'import';
our @EXPORT = qw(help);

###############################################################################

sub help {
  # $self is passed from the controller
  # Required to access application services (e.g. database)
  my ($self, $id, $expected_param) = @_;

  return { status => INVALID, error => 'Missing id' }
    unless defined $id;

  return { status => INVALID, error => 'Missing parameter' }
    unless defined $expected_param;

  # Access the database
  my $row = $self->db->resultset('Example')->get_by_id($id);

  return { status => INVALID, error => 'Record not found' }
    unless defined $row;

  return { status => INVALID, error => 'Parameter mismatch' }
    unless $row->param == $expected_param;

  return {
    status => SUCCESS
  };
}

###############################################################################

1;
```

---

## Helper Responsibilities

Helpers are responsible for:

* Implementing business workflows
* Coordinating database operations
* Performing domain-level checks
* Returning structured results

Helpers **may access the database** via `$self`.

Helpers must **never render HTTP responses**.

---

## Passing `$self`

Controllers must pass `$self` when calling a helper.

Example:

```perl
my $result = help($self, $param1, $param2);
```

This allows helpers to access:

* database connections
* configuration
* application services

---

## Creating a Validator

Validators implement **reusable input validation logic**.

They follow the same file structure as helpers:

```perl
package CtrlNest::Validator::Example;
use Mojo::Base -base;

use Exporter 'import';
our @EXPORT = qw(
  validate
);

################################################################################

sub validate {
  my ($param1, $param2) = @_;

  return {
    status => INVALID,
    error  => 'First parameter is required'
  } unless defined $param1;

  return {
    status => INVALID,
    error  => 'Second parameter is required'
  } unless defined $param2;

  return {
    status => INVALID,
    error  => 'First parameter exceeds maximum length'
  } if length($param1) >= PARAM_MAX_LENGTH;

  return {
    status => INVALID,
    error  => 'Second parameter exceeds maximum length'
  } if length($param2) >= PARAM_MAX_LENGTH;

  return {
    status => SUCCESS,
    data => { 
      param1 => $param1, 
      param2 => $param2 
    }
  };
}

################################################################################

1;
```

---

## Return Type

Validators should only return two types:

Fail:

```perl
return {
  status => INVALID,
  error => 'Error message as string'
}
```

Success:

```perl
return {
  status => SUCCESS,
  data => $validated_obj # or 'undef' if not applicable
}
```

## Validator Responsibilities

Validators are responsible for:

* Verifying request parameters
* Enforcing input constraints
* Returning predictable validation responses

Validators must:

* Not access the database
* Not perform business logic
* Not have side effects

They must remain **pure validation utilities**.

---

## Design Principles

This structure is designed to:

* Keep controllers small and readable
* Centralize business logic
* Prevent uncontrolled database access
* Encourage reusable validation
* Improve testability

As the project grows, maintaining strict separation between Controllers, Helpers, and Validators helps avoid architectural drift.
