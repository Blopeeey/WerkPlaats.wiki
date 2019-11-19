**partnerssection.html.twig** renders a list of organisations on a page. If correctly configured it will display a logo and clicking the logo will send the user to another page.

# Usage
To use this component, include it into your twig template. The partners are stored in `partners`, which is an array of twig literals, serving as the equivalent of a two-dimensional array. Each partner can have a logo, which is stored in `image`, a name, stored in `name` and a link stored in `link`.

```twig
{% include 'components/partnerssection.html.twig'
    with {
        partners:[
            {
                "image": asset('images/partner1.svg'),
                "name": "Partner name",
                "link": "route",
            },
            {
                "image": asset('images/partner2.svg'),
                "name": "Partner name",
                "link": "route",
            },
        ]
    }
%}
```