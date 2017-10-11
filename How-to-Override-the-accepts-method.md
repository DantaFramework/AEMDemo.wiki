1. Copy & paste **/apps/dantademo/components/section/text** in the **/apps/dantademo/components/section** folder, and rename it /apps/dantademo/components/section/footer Use this properties:

	Property  | Value
	:---     | :---
	Label | footer
	Title | Footer Component
	Super Type | danta/components/section/base
	Group | Danta AEM Demo

	Remove all files/nodes and keep only **xk.config** and **component.html**.

2. Replace the content of **component.html** with the following:

  ```html
    <p>Logged as:{%user.id%}</p>
    <p><small>{%{ global.copyright }%}</small></p>
  ```

3. In **/apps/dantademo/components/page/home**, add footer.html
  ```html
<footer class="footer">
    <div class="container">
        {%include "title" resourceType="dantademo/components/section/footer"%}
    </div>
</footer>
  ```
Reload /editor.html/content/danta-demo.html

4. Add the context processor below to demobundle/src/main/java/danta/aemdemo/contextprocessors in your Danta maven project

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
import org.apache.sling.api.SlingHttpServletRequest;

import static danta.aem.Constants.SLING_HTTP_REQUEST;

@Component
@Service
public class UserContextProcessor extends AbstractContextProcessor {

    @Override
    public boolean accepts (final ExecutionContext executionContext) {
        final SlingHttpServletRequest request=(SlingHttpServletRequest) executionContext.get(Constants.SLING_HTTP_REQUEST);
        final String resourceType=request.getResource().getResourceType();

        return resourceType.startsWith("dantademo/components/section/footer");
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
5. Now, go to **/apps/dantademo/components/section/predefinedlayoutdanta/component.html** and add the following code at the top of the file, then reload /editor.html/content/danta-demo.html
```html
<p><strong>Logged as:{%user.id%}</strong></p>
```

6. Finally, go to **danta.aemdemo.contextprocessors.UserContextProcessor**, change line 24 to 
```javascript
return resourceType.startsWith("dantademo/components/section/predefinedlayoutdanta");
```

7. Run maven install (**mvn clean install -Pdeploy-aem-package***)

8. Reload /editor.html/content/danta-demo.html and observe what happens in the footer.

[Go back to Context Processor Execution](./Context-Processor-Execution)