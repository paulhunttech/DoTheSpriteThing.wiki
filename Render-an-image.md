## Render an image ##

In the view, register the tag helper.

    @addTagHelper *, DoTheSpriteThing

In the HTML header, reference the generated CSS file.

    <link href="~/css/sprite.css" rel="stylesheet" />

In the HTML body, add spriteimg elements

    <spriteimg sprite-image-id="image-1-png" />
    <spriteimg sprite-image-id="image-2-png" />