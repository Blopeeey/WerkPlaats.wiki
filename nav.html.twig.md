**nav.html.twig** is a component used to render navigation on a page.

# Usage
## Including the component
The component is automatically included in any twig template that extends `base.html.twig`, but if you want to include the component somewhere else, you can do it with:
```twig
{% include 'components/nav.html.twig' with {navType:navType} %}
```

## Setting the navigation type
Inside your twig template, you can set a variable named `navType`. Here you can set what type of navigation the page requires. If the value is not recognised or if the variable is not set, the navigation will be rendered as default navigation.
```twig
{% set navType = 'header' %}
```
### navigation types
* **default** - The navigation renders with a white background and black text. the appearance of the navigation does not change when scrolling through the page.
* **header** - The navigation renders with a transparent background and white text unless the page is scrolled down, then the background will turn white and the text black.

## Adding navigation links
Inside the `nav.html.twig` file, a variable named `navOptions` is declared. This variable contains all the menu links in the navigation. `navOptions` is an array containing twig literals, serving as a de facto two-dimensional array. Each option inside `navOptions` must have a displayed text, which is declared in `text` and a route, which is declared in `link`.
```twig
{% set navOptions = [
    {"text": "link 1", "link":"route_1"},
    {"text": "link 2", "link":"route_2"},
    {"text": "link 3", "link":"route_3"},
]
%}
```