So far, we've been extending from the **apps/danta/components/page/htmlbase** for page component and from **/apps/danta/components/section/base** for section component. When working on a project is preferable to create a project specific base component, this will allow us to add common characteristics to all our components. After we create our own base component we'll add a global dialog to it and, and finally make all our components extend from the new base component.    

1. 	Copy ***/apps/dantademo/components/page/htmlbase/cq:global_dialog/content/items/column/items/text***, paste, and rename it to **/apps/dantademo/components/page/htmlbase/cq:global_dialog/content/items/column/items/copyright**

2. Replace the following property from the **/apps/dantademo/components/page/htmlbase/cq:global_dialog/content/items/column/items/copyright** node
	
	Property  | Old Value | New Value
	:---     | :--- | :---
	fieldLabel | Text | Copyright Notice
	name | ./text | ./copyright	

3. Go to the **/apps/dantademo/components/page/home**  modify (if not already set) the following property:

	Property  | Old Value | New Value
	:---     | :--- | :---
	sling:resourceSuperType | danta/components/page/htmlbase | dantademo/components/page/htmlbase
	
	This will make our page rendering component extend from the htmlbase component we created.  	

4. Go to **/apps/dantademo/components/page/htmlbase/footer.html**, on line 3, replace the text with: 
	
  ```html
{%#if global.copyright%}
    {%global.copyright%}
{%else%}
    Copyright &copy; 2017 Tikal Technologies, Inc.
{%/if%}
  ```
Now, go to **/etc/designs/default/jcr:content/global**, you will see the value of copyright property.
	
Also, try rendering the **global.copyright** property from another component, such as the title component.  
  
[Go back to Contexts](./Contexts)