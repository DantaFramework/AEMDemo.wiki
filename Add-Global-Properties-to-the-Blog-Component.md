So far, we've been extending from the **apps/danta/components/page/htmlbase** for page component and from **/apps/danta/components/section/base** for section component. When working on a project is preferable to create a project specific base component, this will allow us to add common characteristics to all our components. After we create our own base component we'll add a global dialog to it and, and finally make all our components extend from the new base component.    

1. 	Add a new component under the **/apps/danta-training/components/page** folder, use the following properties and values:

	Property  | Value
	:---     | :---
	Label | htmlbase
	Title | HTML Base Component for Training Project
	Super Type | danta/components/page/htmlbase
	Group | .hidden
	
	Leave all other properties blank and save.  

2. Delete the **htmlbase.jsp** file node that was created automatically. We don't want this script to override the Danta scripts.  
	http://localhost:4502/crx/de/index.jsp#/apps/danta-training/components/page/htmlbase/htmlbase.jsp  
    
3. Copy the **/apps/danta/components/page/htmlbase/cq:global_dialog** node and paste it under the newly create htmlbase component.

	http://localhost:4502/crx/de/index.jsp#/apps/danta/components/page/htmlbase/cq%3Aglobal_dialog  	

4. Go to the **/apps/danta-training/components/page/htmlbase/cq:global_dialog/content/items/column/items/text** node and rename it from **text** to **copyright**.

	http://localhost:4502/crx/de/index.jsp#/apps/danta-training/components/page/htmlbase/cq%3Aglobal_dialog/content/items/column/items/text  

5. Replace the following property from the **/apps/danta-training/components/page/htmlbase/cq:global_dialog/content/items/column/items/copyright** node
	
	Property  | Old Value | New Value
	:---     | :--- | :---
	fieldLabel | Text | Copyright Notice
	name | ./text | ./copyright

	http://localhost:4502/crx/de/index.jsp#/apps/danta-training/components/page/htmlbase/cq%3Aglobal_dialog/content/items/column/items/copyright 	

6. Go to the **/apps/danta-training/components/page/contentpage**  rendering component and modify the following property:

	Property  | Old Value | New Value
	:---     | :--- | :---
	sling:resourceSuperType | danta/components/page/htmlbase | danta-training/components/page/htmlbase

	http://localhost:4502/crx/de/index.jsp#/apps/danta-training/components/page/contentpage
	
	This will make our page rendering component extend from the htmlbase component we created.  	

7. Create a new **design** called **danta-design**, set the design to the sample page.  	
  http://localhost:4502/miscadmin#/etc/designs  

8. Reload the sample page. Find the global button on the bottom right corner and click on it. This dialog will store properties for the **global context**. Notice there are two fields: one is for the text property defined in the **danta/components/page/htmlbase**  (our project htmlbase component is extending from it), the other field is the one that will submit the **copyright**.  

	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/0df9c8bac948dcb0a6bc0b66adfb128a/i002.png" width="500">  

9.  Add a copyright notice and submit the dialog. Go and check the **/etc/designs/danta-design**  
  http://localhost:4502/crx/de/index.jsp#/etc/designs/danta-design  	

10. Browse for the **/etc/designs/danta-design/jcr:content/global** node. This node has been created by the global dialog and contains global properties. Global properties may be used by all project components. This is a special danta feature.

	http://localhost:4502/crx/de/index.jsp#/etc/designs/danta-design/jcr%3Acontent/global  	

11. Access the global properties using the global context. Add the following line at the bottom of your blog rendering script.

	```html
    <p><small>{% global.copyright%}</small></p>
	```  

	http://localhost:4502/crx/de/index.jsp#/apps/danta-training/components/section/blog/component.html
		
	Remember that the **global context** is shared by all components in your project. If you want to keep properties accesible in all pages but from a **single** component type, use the **design context** instead.  

12. Reload the sample page, now it should look like this.

	<img src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/d82e7b2dfc13de32bc31431e22755d27/global-properties-001.png" width="600">
	
	Try rendering the **global.copyright** property from another component, such as the title component.  
  
[Go back to Contexts](./Contexts)