Context Processors allow code reuse. It's functionality should be abstracted as much as possible thus they can be used in several components.

1. Replace the **/apps/dantademo/components/section/text/component.html**  contents with the following script:

```html
<p class="{%content.cssClass%}">
    {%content.text%}
</p>
<p><small>Text last changed: {%date.lastModified%}</small></p>
```	
2. Reload **/editor.html/content/danta-demo.html**, see what happens to the content in the text component.

3. Go to **/apps/dantademo/components/section/text/xk.config** and modify the value of **xk_componentCategory**

	Property  | Old Value | New Value 
	:---     | :--- | :---
	xk_componentCategory | title | title, **date**    

4. Reload **/editor.html/content/danta-demo.html**, see what happens to the content in the text component.

[Go back to Context Processor Execution](./Context-Processor-Execution)