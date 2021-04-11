`<sv-form :form="{{ form | vue }}" /></sv-form>` lets you render a Symfony Form clientside. It renders a `<v-form>` with all fields inside. 

## props
* `form` ([IForm](https://github.com/k3ssen/SymfonyVuetified/blob/master/Resources/assets/components/Form/IForm.ts) object) - the json serialized form (including subforms) to be rendered.
* `labelSubmit` (string, default: 'save') - label for the submit button.
* `method` (string, default: 'post') - the method that should be used when submitting the form (e.g. 'get', 'put', 'post').
* you can provide additional attributes. These will be passed to `<v-form>`.

## slots

**actions**  
Let's you overwrite the submit-button.
```
<sv-form :form="{{ form | vue }}" ref="form" />
    <div slot="actions">
        <v-btn color="primary" type="submit">Submit</v-btn>
        <v-btn color="warning" type="button" @cancel="$refs.form.reset()">Cancel</v-btn>
    </div>
</sv-form>
```

**default** { children: IForm[], ...children }  
Default slot that lets you provide sub-forms yourself, e.g. to change the order or make some alterations. Every subform is being passed as object with the name of that subform.

If you have a form with fields 'name', 'price' and 'description' you could use the default slot like this:

```
<sv-form :form="{{ form | vue }}" v-slot="{ children, name, price }">
    <v-row>
        <v-col>
            <sv-form-widget :form="name">
        </v-col>
        <v-col>
            <sv-form-widget :form="price ">
        </v-col>
    </v-row>
    <sv-form-widget v-for="(child, key) in children" :key="key" :form="child"><!-- renders the rest of this form -->
</sv-form>
```

**subform_[name]** { subform: IForm[] }  
Lets you override a specific subform, which can be useful if you don't need to change the order of the form, but simply want to modify a single field:

```
<sv-form :form="{{ form | vue }}" v-slot="{ children, name, price }">
    <template v-slot:subform_name="{ subform }">
        <p>Some text before the name field.</p>
        <sv-form-widget :form="subform ">
    </template>
</sv-form>
```