# our first project

## codde are avaialable here

```javascript
const buttons =document.querySelectorAll('.button')
const body=document.querySelector('body')
buttons.forEach(function(button){
    button.addEventListener('click',function(e){
        body.style.backgroundColor=e.target.id;
    });
});
```