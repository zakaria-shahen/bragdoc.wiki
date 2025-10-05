```js
let nodes = document.querySelectorAll(".timeline-item")


const data = []


nodes.forEach(it => {
    if (it.querySelector(".font-bold a") != null) {
        const entry = {
            "title": it.querySelector(".font-bold a").textContent.trim(),
            "date": it.querySelector(".underline").textContent,
            "private": it.querySelector("span.text-red-500") != null,
            "content": it.querySelector(".trix-content") 
        }        
        if (entry.content != null){
             entry.content = entry.content.innerHTML.trim()
        }
        data.push(entry)
    }
})

console.log(JSON.stringify(data))
```