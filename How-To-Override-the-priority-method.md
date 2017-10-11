Until now, we have created **context processors** without paying too much attention about the order they will be running. The **priority()** method will allow us to control the **processing order**.  

1. Find the class **/src/main/java/danta/aemdemo/contextprocessors/AddDateContextProcessor.java** in the sample project.  
    
2.  Add the following method inside your class.

	```javascript
    @Override
    public int priority() {
        return LOW_PRIORITY;
    }	
	```
    **LOW_PRIORITY** is the default value, however is always a good idea to define it, even when using the default.  

2. Create a new class under the **/src/main/java/danta/aemdemo/contextprocessors**, name the class **AddRelativeDateContextProcessor**.   

3.  Add the following code inside your class.

	```javascript
    package danta.aemdemo.contextprocessors;

    import com.google.common.collect.Sets;
    import danta.core.contextprocessors.AbstractCheckComponentCategoryContextProcessor;
    import danta.api.ContentModel;
    import danta.api.ExecutionContext;
    import danta.api.exceptions.ProcessException;
    import org.apache.felix.scr.annotations.Component;
    import org.apache.felix.scr.annotations.Service;
    import org.apache.sling.api.SlingHttpServletRequest;

    import java.util.Set;
    import java.util.GregorianCalendar;
    import org.apache.sling.api.resource.ValueMap;

    import static danta.Constants.*;
    import static danta.aem.Constants.*;

    @Component
    @Service
    public class AddRelativeDateContextProcessor
            extends AbstractCheckComponentCategoryContextProcessor {

        @Override
        public Set<String> anyOf() {
            return Sets.newHashSet("relative-date");
        }

        @Override
        public int priority() {
            return LOW_PRIORITY - 1;
        }

        @Override
        public void process(final ExecutionContext executionContext, final ContentModel contentModel)
                throws ProcessException {
            try {
                final SlingHttpServletRequest request = (SlingHttpServletRequest) executionContext.get(SLING_HTTP_REQUEST);
                final ValueMap props = request.getResource().getValueMap();
                final GregorianCalendar lastModified = (GregorianCalendar) props.get("jcr:lastModified");
                final GregorianCalendar today = new GregorianCalendar();

                if (lastModified.get(GregorianCalendar.YEAR)==today.get(GregorianCalendar.YEAR) && lastModified.get(GregorianCalendar.DAY_OF_YEAR)==today.get(GregorianCalendar.DAY_OF_YEAR))
                        contentModel.set("date.lastModified","today");

            } catch (Exception e) {
                throw new ProcessException(e);
            }
        }
    }
	```  
	This code will set the **date.lastModified** as "today" when the motification date is today. Otherwise it will leave it as is. See that the priority is one less than the AddDateContextProcessor, meaning that it will be run after it.  

4. Build and deploy the project by running the following maven command:  
	`mvn clean install -PautoInstallBundle`  
	
	This will build and deploy the bundle into the JCR. Sling will install it.  

4. Go to the **/apps/danta-training/components/section/blog/xk.config** node and add/modify the following property:

	Property  | Old Value | New Value 
	:---     | :--- | :---
	xk_componentCategory | component, content, design, page, styling, global, date | component, content, design, page, styling, global, date, **relative-date**  

5. The result should be something like this. 
	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/bea7b6326204e9166b872b4c82ea2a82/priority-method-001.png" width="600"/>
 
	We can be sure that the AddRelativeDateContextProcessor is being run **after** the AddDateContextProcessor, since it is overwriting it's values.  See how the title is still showing the date in the usual format.

[Go back to Context Processor Priority](./Context-Processor-Priority)