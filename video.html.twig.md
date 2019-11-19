**video.html.twig** renders a video that you can put on a page or inside another component. The video is an HTML video element, with the `video` class. The component also offers the possibility to add captions and descriptions.

# Usage
## Direct Usage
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
## As a part of another component
```twig
{% include 'components/video.html.twig'
    with {video:video}
%}
```
# Accessibility notes
Please consider adding captions and descriptions to the video. People who can't see the content of the video might appreaciate captions and people who can't hear the video can use the descriptions.