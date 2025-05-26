> Opening a good issue helps everyone understand, reproduce, and fix bugs or implement features quickly and efficiently. Please follow these guidelines when reporting a problem, requesting a feature, or asking a question.

## Before You Open an Issue

* **Search first**: Check if a similar issue already exists. It might have been reported or resolved.
* **Update dependencies**: Make sure you're using the latest version of the project and its dependencies.
* **Check your environment**: Confirm whether the issue persists on a clean install or outside your local environment.

## Reporting a Bug

Please include the following when submitting a bug:

* **Clear and descriptive title**
  e.g. `Session data lost when using secure cookies behind reverse proxy`

* **Steps to reproduce**
  A minimal, complete example is ideal:

  ```perl
  use Mojolicious::Lite;

  get '/' => sub {
    my $c = shift;
    $c->session(test => 123);
    $c->render(text => 'OK');
  };

  app->start;
  ```

* **Expected behavior**
  Describe what you *expected* to happen.

* **Actual behavior**
  Describe what *actually* happened, including error messages or logs if relevant.

* **Environment**
  Include:

  * Mojolicious version (`mojo version`)
  * Perl version
  * OS and platform (e.g. Linux, macOS, Windows)
  * Web server (e.g. morbo, hypnotoad, NGINX)

## Requesting a Feature

Please include:

* **What do you want to add or change?**
* **Why is it useful or necessary?**
* **Any existing workaround?**
* **Optional**: Sketch out a sample API, configuration, or code snippet.

## Asking a Question

If you’re unsure whether something is a bug or how to use a feature:

* Clearly explain what you're trying to achieve.
* Show code snippets if possible.
* Include any relevant error messages or unexpected behavior.

*Tip: For usage help, you can also check out [Mojolicious::Guides](https://mojolicious.org/perldoc/Mojolicious/Guides) and the [IRC channel](https://web.libera.chat/#mojo).*

## Issue Checklist

Before submitting, make sure you:

* [ ] Checked for existing issues.
* [ ] Included clear reproduction steps (for bugs).
* [ ] Provided relevant versions and environment details.
* [ ] Kept the report focused and concise.

---

Thanks for helping improve the project! Well-written issues save everyone time and lead to faster fixes and better features.