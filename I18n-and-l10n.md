Decision: Language is determined purely from URL, no cookies, session state or browser setting is used. This is recommended e.g. by Google.

To access English version when developing: http://en.localhost:8000/

## Frontend I18N

We are using `angular-translate` for frontend i18n: https://angular-translate.github.io/

Adding text key to a html template:
`<a ui-sref="home" translate>TITLE</a>`

For parameters, use `translate` filter: `<input placeholder="{{'USER.USERNAME' | translate}}"/>`

## Frontend L10N

And then provide translation in `src/common/locales/locale-*.cst.js`:

```
.constant('localeEn', {
  LOG_IN: 'Log in',
  TITLE: 'Adaptive programming',
  ...
});
```

Keep the locale files sorted by keys.

## Backend I18N

TBA: server side translations... (in models, in views/templates) + http://django-modeltranslation.readthedocs.org/en/latest/registration.html#precautions-regarding-registration-approach

Register a field as multilingual:
```python
from modeltranslation import translator
from .instructions_model import InstructionsModel

@translator.register(InstructionsModel)
class InstructionsTranslationOptions(translator.TranslationOptions):
    fields = ('text',)
    fallback_values = '[MISSING TRANSLATION]'
```

## Backend L10N
```
"model": "practice.instructionsmodel",
"fields": {
    "flow_factor": 255,
    "text_en": "Your task is to get the robot to the treasure box.",
    "text_cs": "Úkolem hry je dostat robota k truhle s pokladem."
}
```

Language is determined automatically from the request current language:
```
In [1]: InstructionsModel.objects.first().text
Out[1]: 'Your task is to get the robot to the treasure box.'    

In [2]: from django.utils.translation import activate
In [3]: activate('cs')

In [4]: InstructionsModel.objects.first().text
Out[4]: 'Úkolem hry je dostat robota k truhle s pokladem.'

In [5]: InstructionsModel.objects.first().text_en
Out[5]: 'Your task is to get the robot to the treasure box.'
```


