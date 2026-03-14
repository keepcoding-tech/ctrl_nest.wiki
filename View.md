Views are responsible for **generating the final HTTP response content**.

They transform structured data received from controllers into:

* `HTML` pages
* `JSON` responses
* or other response formats

Views must remain focused on **presentation only** and must not contain business logic or database interaction.

---

## Location

Template-based views are located in:

```
templates/
```

Example structure:

```
templates/
└── example/
    └── index.html.ep
```

---

## Rendering

Views are rendered **only from controllers**.

Helpers and Validators must never call `render`.

Example:

```perl
return $self->render(
  template => 'example/index',
  data     => $data
);
```

Controllers may also render JSON directly:

```perl
return $self->render(
  status => 200,
  json   => $result
);
```

---

## Responsibilities

Views are responsible for:

* formatting output
* displaying data
* handling presentation concerns

---

## Restrictions

Views must not:

* access the database
* implement business logic
* perform validation
* modify application state

All decisions must be made before rendering.