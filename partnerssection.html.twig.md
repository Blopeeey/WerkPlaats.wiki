# Usage
```twig
{% include 'components/partnerssection.html.twig'
    with {
        partners:[
            {
                "image": asset('images/partner1.svg'),
                "name": "Partner name",
                "link":"route",
            },
            {
                "image": asset('images/partner2.svg'),
                "name": "Partner name",
                "link":"route",
            },
        ]
    }
%}
```