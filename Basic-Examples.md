## Basic Examples

```html
<lite-vimeo videoid="364402896"></lite-vimeo>
<!-- or, for unlisted videos -->
<lite-vimeo videoid="364402896/8d5a941a12" unlisted></lite-vimeo>
<!-- and/or, for custom placeholders -->
<lite-vimeo
	videoid="364402896/8d5a941a12"
	unlisted
	customPlaceHolder="some-url.webp"
></lite-vimeo>
```

## Add Video Title

```html
<lite-vimeo videoid="364402896" videotitle="This is a video title"></lite-vimeo>
```

## Change "Play" for Locale

```html
<lite-vimeo
	videoid="364402896"
	videoplay="Mire"
	videotitle="El vídeo más fantástico en tódo el mundo"
></lite-vimeo>
```

## Style It

Height and Width are responsive in the component.

```html
<style>
.style-it {
    width: 400px;
    margin: auto;
}
</style>
<div class="style-it">
    <lite-vimeo videoid="364402896"></lite-vimeo>
</div>
```

## AutoLoad with IntersectionObserver

Uses Intersection Observer if available to automatically load the Vimeo iframe when scrolled into view.

```html
<lite-vimeo videoid="364402896" autoload></lite-vimeo>
```

## Auto Play (requires AutoLoad)

```html
<lite-vimeo videoid="364402896" autoload autoplay></lite-vimeo>
```