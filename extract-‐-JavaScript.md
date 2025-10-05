```js
let nodes = document.querySelectorAll(".timeline-item")

const data = []

nodes.forEach(it => {
    if (it.querySelector(".font-bold a") != null) {
        const entry = {
            "name": it.querySelector(".font-bold a").textContent.trim(),
            "date": it.querySelector(".underline").textContent,
            "public": it.querySelector("span.text-red-500") == null,
            "templateContent": it.querySelector(".trix-content") 
        }        
        if (entry.templateContent != null){
             entry.templateContent = entry.templateContent.innerHTML.trim()
        }
        data.push(entry)
    }
})

console.log(JSON.stringify(data))
```