# Create a Date Context

We'll add another context as just as we did before. However, we want to make use of it only when needed. We want to control **when** the context processor should be run. We'll use the **Abstract Check Component Category ContextProcessor** to help us with this decision.

1. Reopen the Danta project. Under the project folder **src/main/java/danta/aemdemo/contextprocessors/** create a new Java class file named **AddDateContextProcessor.java**  

2.  Add the following code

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

    import java.util.GregorianCalendar;
    import java.util.Set;
    import java.text.DateFormat;
    import java.text.SimpleDateFormat;
    import org.apache.sling.api.resource.ValueMap;

    import static danta.Constants.*;
    import static danta.aem.Constants.*;

    @Component
    @Service
    public class AddDateContextProcessor
            extends AbstractCheckComponentCategoryContextProcessor {

        @Override
        public Set<String> anyOf() {
            return Sets.newHashSet("date");
        }

        @Override
        public void process(final ExecutionContext executionContext, final ContentModel contentModel)
                throws ProcessException {
            try {
                final SlingHttpServletRequest request = (SlingHttpServletRequest) executionContext.get(SLING_HTTP_REQUEST);
                final ValueMap props = request.getResource().getValueMap();

                DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
                GregorianCalendar lastModified = (GregorianCalendar) props.get("jcr:lastModified");

                dateFormat.setCalendar(lastModified);
                contentModel.set("date.lastModified",dateFormat.format(lastModified.getTime()));

            } catch (Exception e) {
                throw new ProcessException(e);
            }
        }
    }
	```
	
	This creates a new context processor that will be triggered on component requests containing the **date** category (in the xk.config node).  

3. Build and deploy the project by running the following maven command:  
	`mvn clean install -Pdeploy-aem-package`  
	
	This will build and deploy the bundle into the JCR. Sling will install it afterwards.  

4. Replace the **/apps/danta-training/components/section/blog/component.html**  contents with the following script:

	```html
    <h3>{%property "content.title" defaultValue="New blog entry" %}</h3>
    <p>
        {%{ content.text }%}
        
        
        <small>Last modification: {%date.lastModified%}</small>
    </p>
    
    <button type="button">Comment as {% user.given-name %} {% user.last-name %} </button>  
	```	

5. Reload the sample page. Notice how the **date** context is not available. This is because the **blog** component is not part of the **date** category.  
  <img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/b820c7bf362b649cfafbace4bd914811/date-context-001.png" width="600"/>  

6. Copy the **xk.config** from the **/apps/danta/components/section/base** component. Paste into the blog component root node.
  http://localhost:4502/crx/de/index.jsp#/apps/danta/components/section/base/xk.config  

4. Go to the **/apps/danta-training/components/section/blog/xk.config** node and add modify the following property:

	Property  | Old Value | New Value 
	:---     | :--- | :---
	xk_componentCategory | component, content, design, page, styling, global | component, content, design, page, styling, global, **date**  

4. Refresh your sample page and see how the *date.lastModified* property is available in the *content model* and has now been rendered.
  <img width="600" src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/6011ff2da28a7c7e00b9b2b78b434279/date-context-002.png"/>  

[Go back to Context Processor Execution](./Context-Processor-Execution)