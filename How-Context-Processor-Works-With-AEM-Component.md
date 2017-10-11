The following example is applicable to both AEM section (or content) and page components.

### Take Predefine Layout - Danta component as an example: /apps/dantademo/components/section/predefinedlayoutdanta

```html 
{%#if content.heading %}
<h1>{%content.heading%}</h1>
{%/if%}
{%#if content.blurb %}
<div>{%content.blurb%}</div>
{%/if%}
{%#if content.list %}
    {%#if content.layout_List %}
        {%> layout_List %}
    {%/if%}
    {%#if content.layout_Table %}
        {%> layout_Table %}
    {%/if%}
    {%#if content.layout_Paragraph %}
        {%> layout_Paragraph %}
    {%/if%}
{%/if%}
{%#unless content.heading %}
    {%#unless content.blurn %}
        {%#unless content.layout_List %}
            Test Danta Component
        {%/unless%}
    {%/unless%}
{%/unless%}
```  
The component's dialog has three main data
* heading (textfield; content.heading)
* blurb (textarea; content.blurb)
* style (select option; not shown above)

In the above html codes, there are 3 extra data:
* list (content.list)
* layout_List (content.layout_List)
* layout_Table (content.layout_Table)
* layout_Paragraph (content.layout_Paragraph)

### Take a look at the context processor: danta.aemdemo.contextprocessors.TestDantaDemoContextProcessor (located in: demobundle/src/main/java/danta/aemdemo/contextprocessors)

We see that content.list was created from a hardcoded JSONArray of JSONObject. In real life, this "list" can be data that read from a database somewhere.

The "layout_{style}" is created from the value of "style" (in the dialog), prefixed by "layout_".

We also have a case where we might want to manipulate data based on some value comparison. For instance, on line 63, we check if the value of "heading" equals "test me", we prefix it with "My test me heading: " and subfix it with " ..."

### So, how does the "Predefined Layout -Danta" component invokes danta.aemdemo.contextprocessors.TestDantaDemoContextProcessor context processor?

In /apps/dantademo/components/section/predefinedlayoutdanta, there's a node named: **xk.config** (/apps/dantademo/components/section/predefinedlayoutdanta/xk.config). This node has a property named **xk_componentCategory** (takes value of array of string). Right now one of its value is: **predefinedlayout**.

In **danta.aemdemo.contextprocessors.TestDantaDemoContextProcessor**, on line 27, the value of **Set<String> ANY_OFF** is **predefinedlayout**.

That's how AEM section/page components invokes Danta's context processor.

**Please refer to other AEM section/page components and Danta's context processor for more examples. Remember that context processor can be reused via "xk_componentCategory"***

[Go back to Context Processor](./Context-Processors)