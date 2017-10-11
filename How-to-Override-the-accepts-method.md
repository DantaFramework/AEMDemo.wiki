1. Copy & paste **/apps/dantademo/components/section/text** in the **/apps/dantademo/components/section** folder, and rename it /apps/dantademo/components/section/footer Use this properties:

	Property  | Value
	:---     | :---
	Label | footer
	Title | Footer Component
	Super Type | danta/components/section/base
	Group | Danta AEM Demo

2. Rename the **footer.jsp** to **component.html**.  Replace the contents with the following:

  ```html
    <p>Logged as:{%user.id%}</p>
    <p><small>{% global.copyright %}</small></p>
  ```

3. Add the **footer** to your rendering component **/apps/dantademo/components/page/contentpage/content.html**
  ```html
    <p><b>Title:</b> {%page.jcr:title%}</p>
    <p><b>Template:</b> {%page.cq:template%}</p>
    <p><b>Resource Type:</b> {%page.sling:resourceType%}</p>
    
    {%include "title" resourceType="danta-training/components/section/title"%}
    {%include "par" resourceType="foundation/components/parsys"%}
    {%include "footer" resourceType="danta-training/components/section/footer"%}
  ```

4. Reload the sample page. The bottom of the page should look like this.
	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/533ee1994a206e79f0bc65275f5da310/accepts-method-001.png" width="700"></img>
	
	The **user** context we created inside the context processor is available to all Danta components.

5. Go to your project folder, navigate to the **demobundle/src/main/java/danta.aemdemo/contextprocessors** path and open the Java class named **AddUserContextProcessor**

6.  Replace the file contents with the following code  

	```javascript
    	package danta.aemdemo.contextprocessors;

	import danta.aem.Constants;
	import danta.api.ContentModel;
	import danta.api.ExecutionContext;
	import danta.api.exceptions.ProcessException;
	import danta.core.contextprocessors.AbstractContextProcessor;
	import org.apache.felix.scr.annotations.Component;
	import org.apache.felix.scr.annotations.Service;
	import org.apache.jackrabbit.api.security.user.User;
	import javax.jcr.RepositoryException;
	import org.apache.sling.api.SlingHttpServletRequest;
	import static danta.aem.Constants.SLING_HTTP_REQUEST;

	@Component
	@Service
	public class AddUserContextProcessor 
		extends AbstractContextProcessor {
		
		@Override
        public boolean accepts (final ExecutionContext executionContext) {
			final SlingHttpServletRequest request=(SlingHttpServletRequest) executionContext.get(Constants.SLING_HTTP_REQUEST);
			final String resourceType=request.getResource().getResourceType();

			if (resourceType.startsWith("danta-training/components/section/blog")) {
				return true;
			}

			return false;
		}

		@Override
		public void process(final ExecutionContext executionContext, final ContentModel contentModel) 
			throws ProcessException {
			
			try {
				final SlingHttpServletRequest request = (SlingHttpServletRequest) executionContext.get(SLING_HTTP_REQUEST);
				final User user = request.getResource().getResourceResolver().adaptTo(User.class);
				
				final String userId=user.getID();
				final String lastName=user.getProperty("./profile/familyName")!=null?user.getProperty("./profile/familyName")[0].getString():"";
				final String givenName=user.getProperty("./profile/givenName")!=null?user.getProperty("./profile/givenName")[0].getString():"";
				
				
				contentModel.set("user.id", userId);
				contentModel.set("user.last-name", lastName);
				contentModel.set("user.given-name", givenName);
				
			} catch (Exception e) {
				throw new ProcessException(e);
			}
		}
	}	
	```

	The **accepts()** method will let the context processor to be run only when the resourceType starts with **danta-training/components/section/blog**. This means that, currently, the **blog** component is the only one that fulfills this requirement.  

7.  Build and deploy the project by running the following maven command:  
	`mvn clean install -Pdeploy-aem-package`  

8. Reload the sample page and notice how the **footer** does not have access to the **user** context anymore. The context processor is no longer running for this component.
	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/fd226798cc19f862b530cb2c778df663/accepts-method-002.png" width="700"></img>

[Go back to the chapter](/flow-control.md)