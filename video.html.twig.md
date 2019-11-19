**video.html.twig** renders a video that you can put on a page or inside another component. The video is an HTML video element, with the `video` class. The component also offers the possibility to add captions and descriptions.

# Usage
## Direct usage
You can add files to the video component. The files are ordered as you order them in the component. Each file must have an asset specified in the `file` field, as well as a file type in the `type` field. Both the captions and the descriptions require a file in the `file` field and a language in the `lang` field.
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
You can pass values from your parent component (the component you're working on) to the child component (the video component). Remember that your parent component must receive the same type of data to correctly pass the data to the video component. You could use the `video` variable from the Direct usage chapter for your component and pass those values to the video component.
```twig
{% include 'components/video.html.twig'
    with {video:video}
%}
```
# Accessibility notes
Please consider adding captions and descriptions to the video. People who can't see the content of the video might appreciate captions and people who can't hear the video can use descriptions.