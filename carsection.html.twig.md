**carsection.html.twig** is a component that renders information accompanied by a small icon.
# Usage
## Including this component
Including the component within your twig template can be done with:
```twig
{% include 'components/carsection.html.twig'
    with {
        cars:[
            {
                "icon": asset('images/example.svg'),
                "title": "car name",
                "text": "Tell me something fun about this car"
            },
        ]
    }
%}
```
### Setting the section values
When including the component, you can set the data that should be displayed with a value named `cars`. `cars` is an array containing twig literals, serving as a de facto two-dimensional array. Each key in `cars` must have an `icon`, `title` and `text`.
```twig
with {
    cars:[
        {
            "icon": asset('images/example.svg'),
            "title": "car name",
            "text": "Tell me something fun about this car"
        },
        {
            "icon": asset('images/example.svg'),
            "title": "second car",
            "text": "Tell me something scary about this car"
        },
        {
            "icon": asset('images/example.svg'),
            "title": "third car",
            "text": "Tell me something cool about this car"
        },
    ]
}
```