To start using Vue in Twig should be easy enough by following [Symfony's guide "Enabling Vue.js"](https://symfony.com/doc/5.3/frontend/encore/vuejs.html), but after this you're pretty much on your own. There's ton of information about Vue and there's ton of information about Symfony, but guides for combining them are few, repeating eachother and often use cumbersome approaches.

Here's a (somewhat opiniated) overview of different approaches:
| Approach | Pros | Cons |
|-|-|-|
| 1) Using `data-` attribues | - It is easy to understand <br> - It is easy to setup | - Extra code in html and vue <br> - Extra effort in finding where data is coming from |
| 2) Creating a Single Page App and use API's | - No need for messing around in Twig <br> - Potentially faster applications | - You're missing out on the benefits Twig has to offer <br> - Need for API's for just about everything |
| 3) Creating your Vue instance in Twig | - More control/flexibility <br> - Easier to see how data is passed from Twig to Vue | - Lots of javascript-code in Twig <br> - Difficult to re-use code |
| 4) Creating your vue object in Twig | - Maximum control/flexibility <br> - Easier to see how data is passed from Twig to Vue | - More difficult to understand <br> - Potentially harder to debug |

Like always the best approach depends on your needs and one appraoch doesn't necessarily exclude the other. If you want a single page app and/or needed to create API's anyway, then you'll probably want the second approach. Actually, in that case you might want to create a separate front-end application.

The first approach is what I've seen in many guides. It is fine for a small example, but it feels like these guides are encouraging to stick with an approach that was once introduced by jQuery. Also, when passing down json, you might run into trouble: `data-info="{"price": 50}"` won't work and `data-info='{"message": "granny's spoiling"}'` won't work either. And what about computed properties? You can create these in a vue-component, but you won't be able to directly use them inside Twig.

The third and fourth approaches are more suited to those who want to keep utilizing Twig, want to use more Vue than a single component, and don't want to create vue-components for tiny bits of logic, such as a computed property.

## Creating a Vue instance in twig

At moment of writing there are few guides explaining this, so let's give a small example:

```twig
{% block body %}
    <div id="vue-app">
        <p v-if="seconds > 5">
            @{ seconds } seconds have past.
        </p>
    </div>
{% endblock}

{% block javascripts %}
    {{ parent() }}
    <script>
        new Vue({
            el: '#vue-app',
            delimiters: ['@{', '}'],
            data: () => ({
                seconds: 0,
            }),
            created() {
                setInterval(() => { this.seconds++; }, 1000);
            },
        });
    </script>
{% endblock %}
```

If you're only using Vue on a limited amount of pages this approach might be best for you. Once you need to this for every page, you'll want a more generic approach. This is where using a vue-object comes in.

## Creating a vue object in twig

Instead of creating the instance in Twig you can create an object only. Inside your javascript file (`assets/app.js` for example) you use this object to create the Vue instance. The same javascript-block in Twig would look like below:
```
{% block javascripts %}
    <script>
        vue = {
            el: '#vue-app',
            delimiters: ['@{', '}'],
            data: () => ({
                seconds: 0,
            }),
            created() {
                setInterval(() => { this.seconds++; }, 1000);
            },
        };
    </script>
    {{ parent() }}
{% endblock %}
```
Note that the `{{ parent() }}` is called after creating the vue-object, so this way the object should be available when your app.js is loaded.

Once you start using an object, you can make alterations to it before you create an instance out of it. If you always use the same `#vue-app` and delimiters, then you can put that inside your app.js
```
new Vue(Object.merge({
    el: '#vue-app',
    delimiters: ['@{', '}'],
}, vue))
```
