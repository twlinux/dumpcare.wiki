1. Notice that [flask](http://flask.pocoo.org/) is a [dependency](https://github.com/twlinux/dumpcare/blob/cac30726ae670e676cdf3c26239e13aef8b11e06/dumpcare.py#L4).
2. [`flag.txt`](https://github.com/twlinux/dumpcare/blob/cac30726ae670e676cdf3c26239e13aef8b11e06/dumpcare.py#L9) is being used as `app.secret_key`.
3. HTTP POST to `/maga` will return a page that [displays user input](https://github.com/twlinux/dumpcare/blob/cac30726ae670e676cdf3c26239e13aef8b11e06/dumpcare.py#L37).
4. The function `render_template_string` is [called](https://github.com/twlinux/dumpcare/blob/cac30726ae670e676cdf3c26239e13aef8b11e06/dumpcare.py#L19).
5. [Flask documentation](http://flask.pocoo.org/docs/0.12/templating/)

> Flask leverages Jinja2 as template engine.

6. [Jinja templates](http://jinja.pocoo.org/) uses mustaces (aka handlebars or double braces) for substituting variables.

7. Flask exposes [global variables](http://flask.pocoo.org/docs/0.12/templating/#standard-context) to jinja2.
8. [`flask.config`](http://flask.pocoo.org/docs/0.12/config/#builtin-configuration-values) variable holds a key-value pair to app.secret_key.
9. Submit `{{config}}` into the `phone` text field on the form on `/index.html`. Flag is revealed in output.


If you google "python flask exploit," this is the first result: https://nvisium.com/resources/blog/2015/12/07/injecting-flask.html