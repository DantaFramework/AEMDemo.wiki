In the previous chapters we learned that the Danta Content Model is a powerful extension that collects and manages all content properties. 
Imagine a project with complex components and a lot of properties. Chances are that things get messy, especially if, by accident, you use the same property name multiple times. On the other hand you don’t always want to access property values by building a map.

To keep content access easy and clean Danta has introduced the concept of **contexts**. A context has two main purposes:  

* Structure the properties. Similar as you use “name spaces”. E.g. a context “widget” will contain all properties used for widgets, independently of components.
* Simplify the access of properties in component scripts by exposing the context as a kind of access object. E.g. if you define a context “widget”, you can access the property “regex” as "widget.regex".

The combination Content Model / Context Processor is often used with 3rd party integrations. E.g. you can use Context Processor to retrieve e-Commerce data and store expose them to any component script.


Currently the Danta templating framework comes with the following predefined contexts:

* **content**: tied to the current component context (i.e. the instance of the component); this is one of the most frequently accessed and manipulated contexts.  
* **page**: relates to the page that contains the request. Use this context for accessing properties such as page.title or page.path.  
* **global**: this is a special context unique to the Danta framework. This allows for global configuration for all pages that use or inherit from the same design. This is not to be confused with the design context below; this context looks to /etc/designs/{path/to/design}/global to retrieve ‘global’ properties.  
* **config**: another unique context of Danta; this context provides access to the properties that are made on a special node under the component definition (e.g. /apps/yourapp/components/section/component/xk.config). These properties act as a configuration for the component.   
* **component**: this context consists of the properties configured on the component node under /apps. It will be rare that this context is utilized, however it has been provided for more advanced component handling and rendering.
* **design**: a context tied to the typical AEM design mode. This is a broader context than content, but not as broad as global. See the AEM documentation for a better understanding of design mode.
* **list**: this context relates to components that create lists; such as components that use a multi-field.

### [Example for how to Add Global Properties to the Blog Component](Add-Global-Properties-to-the-Blog-Component)

[Go back to Home](./)