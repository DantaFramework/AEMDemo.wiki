So far, we have all components going through our Context Processor, however we may not need a particular processing on all components. Even at times, we may not need such processing if the component context changes (e.g. the request has a different selector).   Having Context Processors running indiscriminately is a waste of resources and it's possible to end up with an undesired result. 

## accepts() method

Danta implements an **accepts()** method in all its context processors. This method controls **when** the context processor should run. In order to avoid unnecessary processing, an **accepts()** method should be overriden. Such method will trigger the context processor to be run when it returns true, otherwise the process is not executed. The default response from **accepts()** method is true.

The accepts() method should be fast in execution. Remember that, even if the **process()** method is not run, the **accepts()** method will be executed on **every component request**.

## [Example of How to Override the accepts() method](How-to-Override-the-accepts-method)

Danta provides some other **Context Processor Abstracts** to help you with the decision on when to trigger a specific context processor:

## Abstract Basic Path Context Processor

Receives a root path and will be executed when any resource which path starts with the defined root path is resolved.

## Abstract Check Component Category ContextProcessor

Each component can have one or more categories set in its properties, these categories define which context processors must be executed when the component is resolved.

The context processor has three configuration modes that define when it is going to be executed, each mode receives a list of categories, below you find the configuration modes and how each mode evaluates its categories list:


* **Any of**  
Executes when a component configuration contains any of the listed categories.
* **All of**  
Executes when a component configuration contains all of the listed categories.
* **None of**  
Executes when a component configuration contains none of the listed categories.
Notice that the configuration modes can be combined to refine the execution criteria.

## Abstract Resource Type Check ContextProcessor

Receives one or many resource types to configure the execution.

Executes whenever a resource that matches at least one of the configured resource types is resolved.

## Abstract HTML Page Required ContextProcessor
This is an extension of the AbstractCheckComponentCategoryContextProcessor that has configured two default categories:

* Page
* Htmlpage

This means that any context processor that extends this type of context processor will be executed by any resource that belongs to the categories “page” or “htmlpage”.

## [Example of How to Create a Date Context](How-To-Create-a-Date-Context)
## [Example of How to Reuse a Context Processor](How-To-Reuse-a-Context-Processor)

[Go back to Home](./)