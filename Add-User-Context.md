# Exercise - Add User Context Processor 

1. Go back to your blog component script. Add the following line at the bottom:

	```html 
	<button type="button">Comment as {% content.user %} </button>  
	```  
	The **content.user** property does not exist yet, but we'll add it dynamically using a **context processor**.    

2. Reload the page to see how the button looks before the information is added by the **content processor**.
	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/beed2b043084e46aee634ad9c6f6104c/user-context-processor-001.png" width="700"></img>
	
3. Open the Danta project supplied by the training instructor.  

4. Under the project folder **demobundle/src/main/java/danta.aemdemo/contextprocessors** create a new Java class file named **AddUserContextProcessor.java**  

5.  Add the following code

	```javascript
  	package danta.aemdemo.contextprocessors;

	import danta.api.ContentModel;
	import danta.api.ExecutionContext;
	import danta.api.exceptions.ProcessException;
	import danta.core.contextprocessors.AbstractContextProcessor;
	import org.apache.felix.scr.annotations.Component;
	import org.apache.felix.scr.annotations.Service;
	import org.apache.jackrabbit.api.security.user.User;
	import org.apache.sling.api.SlingHttpServletRequest;
	import static danta.aem.Constants.SLING_HTTP_REQUEST;

	@Component
	@Service
	public class AddUserContextProcessor 
		extends AbstractContextProcessor {

		@Override
		public void process(final ExecutionContext executionContext, final ContentModel contentModel) 
			throws ProcessException {

			try {
				SlingHttpServletRequest request = (SlingHttpServletRequest) executionContext.get(SLING_HTTP_REQUEST);
				User user = request.getResource().getResourceResolver().adaptTo(User.class);
				contentModel.set("content.user", user.getID());
			} catch (Exception e) {
				throw new ProcessException(e);
			}
		}
	}
	```
	
	This creates a new context processor that will be triggered on **all Danta component requests** (scripts ending in **.d** ). The **process()** method is the code that will be executed. In this case we'll add a new property to the **Content Model**: the user making the requests.  

6. Build and deploy the project by running the following maven command on the project root path:  
	`mvn clean install -PautoInstallBundle`  
	
	This will build and deploy the bundle into the JCR. Sling will install the bundle into the OSGi container afterwards.  
	
7. A new bundle should have been created called **aemdemo** in Apache Felix. Go to the **/system/console** and make sure the bundle has been installed and is working correctly. Check that the newly created context processor is available as a service.  

	http://localhost:4502/system/console/bundles/danta.aemdemo  
	
8. Refresh your sample page and see how the **content.user** property is available in the **content model** and has now been rendered.  
	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/a838eba6c062b3c5c259acd769922772/user-context-processor-002.png" width="700"></img>
	
9. Remember, this new property has been added dynamically to **ALL** requests making use of the Danta script engine. Play with this new property by rendering it inside some other components, such as the **title** component.  

[Go back to the chapter](/context-processors.md)