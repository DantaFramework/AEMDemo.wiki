Context Processors allow code reuse. It's functionality should be abstracted as much as possible thus they can be used in several components.

1. Replace the **/apps/danta-training/components/section/title/component.html**  contents with the following script:

	```html
    <h3>
      {%#if content.title%} 
        {%content.title%}
      {%else%} 
        {%page.title%}
      {%/if%}
    </h3>
    <p><small>Title last changed: {%date.lastModified%}</small></p>
	```	

3. Copy the **xk.config** from the **/apps/danta/components/section/base/xk.config** component. Paste into the page component root node.
  http://localhost:4502/crx/de/index.jsp#/apps/danta/components/page/htmlbase/xk.config  

4. Go to the **/apps/danta/components/section/base/xk.config** node and add modify the following property:

	Property  | Old Value | New Value 
	:---     | :--- | :---
	xk_componentCategory | component, content, design, global, page, styling | component, content, design, global, page, styling, **date**    

5. Refresh your sample page and see how the **date.lastModified** property is available in the title component **content model** and has now been rendered.
  <img width="700" src="https://github.com/DantaFramework/AEMDemo/blob/feature/packageshare/uploads/b3db66b99bce6f7b86b7060e1ff6bf55/reuse-001.png"/>  

[Go back to Context Processor Execution](./Context-Processor-Execution)