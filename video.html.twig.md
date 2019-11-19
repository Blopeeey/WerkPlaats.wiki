# Usage
```twig
{% include 'components/video.html.twig'
    with {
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
    }
%}
```