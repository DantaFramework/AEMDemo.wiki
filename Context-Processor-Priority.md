A typical project will consist of several Context Processors that extend from the same abstract classes. We have now seen how to control when a Context Processor will execute, but we have yet to see how we can ensure the order in which Context Processors will run.

## **priority()** method

Sometimes, we'll need to run Context Processors in a particular order. We'll want to make sure the **content model** has gone through the appropriate processing before is ready to be read/modified by some other context processors.

You can control the execution order of Context Processors by overriding the priority() method that is provided by the AbstractContextProcessor. This method returns an integer value and the higher the numeric value, the higher the priority and hence the sooner the Context Processor gets executed.
There are five standard (integer) priorities defined by the Danta Constants:

* Constants.LOW_PRIORITY (default value) 
* Constants.MEDIUM_PRIORITY
* Constants.HIGH_PRIORITY
* Constants.HIGHER_PRIORITY
* Constants.HIGHEST_PRIORITY  

In the majority of cases, not overriding the priority method is acceptable as most Context Processors should run with LOW_PRIORITY. However, if you need to ensure that a set of context processors run in a particular order you should use the LOW_PRIORITY as a starting point and increment or reduce from there.

## [Example of How To Override the priority() method](How-To-Override-the-priority-method)


[Go back to home](./)