# Usage
```twig
{% include 'components/videosection.html.twig'
    with {
        videos:[
            {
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
                        {
                            "file": asset(''),
                            "lang": "nl"
                        },
                    ],
                    descriptions:[
                        {
                            "file": asset(''),
                            "lang": "en"
                        },
                        {
                            "file": asset(''),
                            "lang": "nl"
                        },
                    ]
                },
                "title": "Sample title",
                "text":"Some text",
                "link": "route",
                "linkText": "Read more"
            },
        ]
    }
%}
```