1. Reopen the **AddUserContextProcessor** java class.  

5.  Replace the contents of the file with the following code:

	```javascript
	package danta.aemdemo.contextprocessors;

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
	
	This will create a new structure inside the **content model**, we call this structure a **context**.  **Properties** inside a **content model** are organized into **contexts**.  The newly created **user context** contains information about the user accessing the pages.

3. Build and deploy the project by running the following maven command:  
	`mvn clean install -Pdeploy-aem-package`
	
	This will build and deploy the bundle into the JCR. Sling will install it.  

4. Go to the **/system/console** and make sure the bundle is working correctly.
	http://localhost:4502/system/console/bundles/danta.aemdemo  

5. Open the rendering script of your blog component and replace the bottom line (the button tag) with the following one:

	```html
	<button type="button">Comment as {% user.given-name %} {% user.last-name %} </button>  
	```    
	http://localhost:4502/crx/de/index.jsp#/apps/danta-training/components/section/blog/component.html  

5. Refresh your sample page and see how the new **context** has retrieved the information of the logged user (given and last name):

	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/8d06d411538fdcd255edfc6daa2b43d8/user-context-001.png" width="400"></img>

6. Test your component by logging in as a different user (one with a name and last name), just make sure the user has read access to the sample page.   

Note: A user context, like the one being shown here, may be used in **author** mode without running into problems. However, in **publish** mode it's preferred to have that information available on the client side, so you may cache your pages more efficiently.  
  
[Go back to Context Processor](./Context-Processors)