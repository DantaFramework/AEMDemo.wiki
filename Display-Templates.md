Web applications use **MVC** architectures to separate business logic from the presentation view. When working on a web application that involves a lot of JavaScript, or complex projects which involve large amounts of client side, HTML manipulation with JavaScript can be difficult to maintain. Display templates are logic-less templates used in Web Parts that use search technology to show the results of queries made to the search index.  

Display Templates give structure to web applications by providing models with **key-value binding** and **custom events** that will notify of changes in data.

With Display Templates you represent your data as **models**, you don't have to write the glue code that looks into the DOM to find an element with a specific id, and update the HTML manually — when the model changes, the views simply update themselves. Increase reusability and ease the task of managing views.

Display Templates is an attempt to provide templates and views as the basis for creating dynamic templates with the minimal set of data-structuring (models and collections) and user interface. It offers true **separation of concerns** between presentation and business logic. Never requires a developer specialized in one domain to worry about intrusion from unrelated domains. Developers shouldn’t have to worry if results of their code’s calculations are presented faithfully and without modification at render time. Moreover, they shouldn’t have to think about whether refactoring some business logic might affect how it’s displayed.

## Use of standard HTML5

The main reason to use the fifth major revision of the Hypertext Markup Language (HTML5) only, is to allow **web page designers** focus solely on creating a well-designed site while **programmers** can focus solely on writing top-notch code. The two roles can have completely different workflows, testing regimes, and tool chains; yet still produce code that works together seamlessly. All the components have pure HTML, without any binding to backend APIs. The only dynamic elements use **Handlebars** semantics and are immediately recognized by any HTML developer.

## Use of Handlebars semantics

Handlebars is one of the most popular templating engines. It is powerful, simple to use and has a large community. It builds on top of Mustache so, anything that was valid in a Mustache template is valid in a Handlebars template. With Handlebars you build semantic templates effectively with no frustration, well known to front-end developers and widely adopted across the industry (including within parts of AEM).

Handlebars doesn’t allow you to write JavaScript or other directly within templates. Instead, it gives you minimal logic thanks to the use of helpers such as if, with, unless, each and more.

http://handlebarsjs.com/

## Danta Custom Delimiter {% %}

Handlebars by default uses the delimiter {{ }} for its expressions. To avoid collisions with other JavaScript frameworks that use the same expression, Danta uses the delimiter **{% %}**  instead.

### Example

Extracted from: /apps/dantademo/components/page/home

```html
<div class="container">
    {%include "title" resourceType="dantademo/components/section/title"%}
</div>

<div class="container content">
    {%include "root" resourceType="wcm/foundation/components/responsivegrid"%}
</div>
<div class="container">
    <div class="alert alert-dark" role="alert">
        <h3>Page properties</h3>
        <p>These properties are stored in {%page.path%}/jcr:content</p>
        <p>Content Model stored by Out-of-the-box Context Processor</p>
        <ul>
            <li>content.bgImage: {%content.bgImage%}</li>
            <li>content.bgposition: {%content.bgposition%}</li>
        </ul>
        <p>"page" Content Model, stored by custom Context Processor triggered by "dantademo" component category.
            This is accessible by all AEM components dropped on a page built with a template that has "dantademo" as one of xk config categories (xk_componentCategory)</p>
        <ul>
            <li>page.bgImage: {%page.bgImage%}</li>
            <li>page.bgposition: {%page.bgposition%}</li>
        </ul>
    </div>
</div>
```

## Danta Display Template Syntax

The templating language doesn’t allow you to write JavaScript or other directly within templates. Instead, it gives you minimal logic thanks to the use of helpers such as **if**, **with**, **unless**, **each** and some other expressions:

**Partials**  
```
{%> partial %}  
```
	
**Comments**  
```
{%! comment %}  
```

**Properties**

escapes HTML:   
```
{% content.propertyName %} 
```  
	
doesn’t escape HTML:   
```
{%{ content.propertyName }%} 
```

	
**Conditional Statements**  

If  
```
{%#if propertyName%}   
  Yes  
{%else%}   
  No  
{%/if%}  
``` 
		
Unless  
```
{%#unless propertyName%} 
  Content
{%/unless%} 
```
	
For each   

```
{%#each propertyName%}  
  List element: {%this%}    
  List element property: {% this.propertyName %} 
  or just {% propertyName%}  
  @first – true if it is the first iteration.  
  @last – true if it is the last iteration.  
{%/each%}
```  
	
**Change context**  
```
{%#with this.propertyName %} 
  Inside propertyName context
{%/with%}
```  
	
**Include Resource**  
```
{%#include “name” as=“path/to/resource”%}
```
	
**Include Client library**  
```
{% clientLibrary “categoryName1, categoryName2” type=“[css|js|categories]” cacheBuster=“[true|false]” minify=“[true|false]” %}
```

[Go back to home](./)