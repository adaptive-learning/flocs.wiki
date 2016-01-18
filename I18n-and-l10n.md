Decision: Language is determined purely from URL, no cookies, session state or browser setting is used. This is recommended e.g. by Google.

To access English version when developing: http://en.localhost:8000/

We are using `angular-translate` for frontend i18n: https://angular-translate.github.io/

Adding text key to a html template:
`<a ui-sref="home" translate>TITLE</a>`

And then provide translation in `src/common/locales/locale-*.cst.js`:

```
.constant('localeEn', {
  LOG_IN: 'Log in',
  TITLE: 'Adaptive programming',
  ...
});
```

Keep the locale files sorted by keys.

TBA: server side translations... (in models, in views/templates) + http://django-modeltranslation.readthedocs.org/en/latest/registration.html#precautions-regarding-registration-approach

