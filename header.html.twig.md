**header.html.twig** is a component that you can use to place a header on a page.
# Usage
```twig
{% include 'components/header.html.twig'
    with {
        title:"Sample title",
        text:"memento mori",
        button:{
            text:"Read more",
            link:"route"
        },
        video:asset('images/example.mp4')
    }
%}
```