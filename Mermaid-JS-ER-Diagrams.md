1. create a basic html file for your diagram with the following markup, or simply copy the example.html file  
```HTML
<!DOCTYPE html>
<html>
    <head>
        <title>Example ER Diagram</title>
        <script type="module">
            import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs';
          </script>
    </head>
    <body>
        <pre class="mermaid">
            erDiagram
        </pre>
    </body>
</html>
```
1. underneath `erDiagram`, you can create the entity sets and relationships  
1. the pattern for an entity set is (data types are not needed at this stage):  
```JavaScript
course{
    id
    title
    credit_hours
}
```
1. create entity relations with the following connectors  