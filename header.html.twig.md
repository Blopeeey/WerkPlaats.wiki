**header.html.twig** is a component that you can use to place a header on a page.
# Usage
```twig
{% include 'components/header.html.twig'
    with {
        title:"Example Title",
        text:"Memento Mori",
        button:{
            text:"Read more",
            link:"route"
        },
        video:{
            files:[
                {
                    "file": asset(''),
                    "type": "mp4"
                },
                {
                    "file": asset(''),
                    "type": "ogg"
                },
            ],
            captions:[
                {
                    "file": asset(''),
                    "lang": "en"
                },
            ],
            descriptions:[
                {
                    "file": asset(''),
                    "lang": "en"
                },
            ]
        }
    }
%}
```