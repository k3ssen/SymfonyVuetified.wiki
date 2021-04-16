# Twig functions

## `vue_add([key: string], [value])`
This twig-function lets you add serverside data into the the vue-data. Any data you put in it will be json-serialized. Note that this requires that objects must be JsonSerializable if you want to make them available to vue.

Example:
```twig
{{ vue_add('product', product) }}
```
Is the same as
```
<script>
    vue = {
        data: () => ({
            product: {{ product | json_encode | raw }}
        })
    }
</script>
```
You cannot use script-tags inside the element that is targetted by vue, but you *can*  use `vue_add` pretty much wherever you want.

## `get_vue_data()`
This twig method fetches the json object that contains all data added by `vue_data`. It is used in [_vue_script.html.twig](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/views/layout/_vue_script.html.twig) to load the data into the vue-object.

## `vue_store([key: string], [value])` & `get_vue_store()`
These methods are practically the same as `vue_add` and `get_vue_data`. It's simply a different variable, so it can be used in [vue-object-init.ts](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/assets/vue-object-init.ts) to treat it differently:
Data added by `vue_store` and fetched through `get_vue_store` will be loaded as Vue observable into the `$store` variable that can be accessed in any vue component.

## `vue_prop([key: string], [value])`
Same as `vue_add`, but it returns the key value, so you can make some code more concise:
```
{{ vue_add('product', product) }}
<some-component :product="product" ></some-component>
```
Can also be written as:
```
<some-component :product="{{ vue_prop('product', product) }}" ></some-component>
```

## `|vue` filter
As an alternative to `vue_prop` you can also use the `vue` filter:
```
<some-component :product="{{ product|vue('product') }}" ></some-component>
```
In case of objects, you could even omit the key:
```
<some-component :product="{{ product|vue }}" ></some-component>
```
It's all a matter of preference.

# Vue components

All vue-components in this bundle are prefixed with `sv-`, which you may have already guessed, stands for **S**ymfony**V**uetified. This should help you separate code from this bundle to other libraries like vuetify (which uses the `v-` prefix for its components)

## [`<sv-app>`](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/assets/components/SvApp.vue)

This component creates a minimal vuetify-layout. It's purpose for getting started quickly, but you'll probably want to overwrite this component with your own. You could use the following in your app.js:
`Vue.component('SvApp', () => import('./components/YourComponentHere'));`
Alternatively, you could overwrite [base-full-page.html.twig](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/views/layout/base-full-page.html.twig) and apply your own components there.

## [`sv-menu-item`](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/assets/components/SvMenuItem.vue)
**props:**
* `href` (string) - link to page.
* `icon` (string) - value that will be used inside <v-icon>.

Creating a menu in Vuetify requires a little too many components. This sv-menu-item component combines a few things to make your code for the menu look more clean.

## [`<sv-fetch>`](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/assets/components/SvFetch.vue)

**props:**
* `url` (string) - the url for the page to be fetched.
* `dataObjectName` (string, default: 'vue') - name of the vue-object to be applied to the component.
* `vueObjectName` (string, default: 'vueData') - name of the data object to be merged with the vue-data.
* `storeDataObjectName` (string, default: 'vueStoreData') - name of vue-data object to be applied to the `$store` observable.


With sv-fetch you can fetch an url into a component. Pages that you can fetch should contain a template and optionally contain a vue-object:
```
<template>
    <div>
        Some
    </div>
</template>
<script>
    window.vue = {
        data: () => ({
            delimiters: ['@{', '}'],
        }),
        // any vue-code you need
    }
    window.vueData = {{ get_vue_data() | raw }};
    window.vueStoreData = {{ get_vue_store() | raw }};
</script>
```
The [base-fetched-page.html.twig](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/views/layout/base-fetched-page.html.twig) takes care of this setup, so pages that extend this twig-file should be suitable for the sv-fetch component.
Note that the [base.html.twig](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/views/base.html.twig) also uses this file when a fetch-request is used, so extending base.html.twig should enable you to write pages that are suitable for both normal page loads as well being loaded into the sv-fetch component.

By fetching data into components you can do all sorts of crazy things! It's fun to experiment with, but be wary of using it too much: dynamic components via fetched components may be much harder to debug.


## [`<sv-form>`](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/assets/components/Form/SvForm.vue)
**props**
* `form` ([IForm](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/assets/components/Form/IForm.ts) object) - the json serialized form (including subforms) to be rendered.
* `labelSubmit` (string, default: 'save') - label for the submit button.
* `method` (string, default: 'post') - the method that should be used when submitting the form (e.g. 'get', 'put', 'post').
* you can provide additional attributes. These will be passed to `<v-form>`.

Together with the [VueForm](https://github.com/k3ssen/SymfonyVuetified/blob/master/Vue/VueForm.php) class, this component is the bridge between Symfony Forms and Vuetify. Whereas twig's `{{ form(form) }}` lets you render the form serverside, `<sv-form :form={{ form | vue }} /></sv-form>` lets you render the form clientside. 

This component creates a `<v-form>` and renders all fields inside. 