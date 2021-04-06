# What is SymfonyVuetified?

SymfonyVuetified is a [Symfony](https://symfony.com/) bundle combined with some javascript assets to make it easy to use [Vue](https://vuejs.org/) in Twig. On top of Vuejs the [Vuetify](https://vuetifyjs.com/) library is used.

## Background information / Motivation
To start using Vue in Twig should be easy enough by following [Symfony's guide "Enabling Vue.js"](https://symfony.com/doc/5.3/frontend/encore/vuejs.html), but after this you're pretty much on your own. There's ton of information about Vue and there's ton of information about Symfony, but guides for combining them are few, repeating eachother and often use cumbersome approaches.

Here's a (somehwat opiniated) overview of different approaches:
| Approach | Pros | Cons |
|-|-|-|
| 1) Using `data-` attribues | - It is easy to understand <br> - It is easy to setup | - Extra code in html and vue <br> - Extra effort in finding where data is coming from |
| 2) Creating a Single Page App and use API's | - No need for messing around in Twig <br> - Potentially faster applications | - You're missing out on the benefits Twig has to offer <br> - Need for API's for just about everything |
| 3) Creating your Vue instance in Twig | - More control/flexibility <br> - Easier to see how data is passed from Twig to Vue | - Lots of javascript-code in Twig <br> - Difficult to re-use code |
| 4) Creating your vue object in Twig | - Even more control/flexibility <br> - Easier to see how data is passed from Twig to Vue | - Potentially harder to keep track of what is happing where <br> - Harder to debug when making mistakes |

Like always the best approach depends on your needs and one appraoch doesn't necessarily exclude the other. If you want a single page app and/or needed to create API's anyway, then you'll probably want the second approach. Actually, in that case you might want to create a separate front-end application.

The first approach is what I've seen in many guides. It is fine for a small example, but it feels like these guides are encouraging to stick with an approach that was once introduced by jQuery. Also, when passing down json, you might run into trouble: `data-info="{"price": 50}"` won't work and `data-info='{"message": "granny's spoiling"}'` won't work either. And what about computer properties? You can create these in a vue-component, but you won't be able to directly use them inside Twig.

The third and fourth approaches are more suited to those who want to keep utizing Twig, want to use more Vue than a single component, and don't want to create vue-components for tiny bits of logic, such as a computed property.

## Creating a Vue instance in twig

At moment of writing there are few guides explaining this, so let's give a small example:

```twig
{% block body %}
    <div id="vue-app">
        <p v-if="seconds > 5">
            More than 5 seconds have past.
        </p>
    </div>
{% endblock}

{% block script %}
    <script>
        new Vue({
            el: '#vue-app',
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