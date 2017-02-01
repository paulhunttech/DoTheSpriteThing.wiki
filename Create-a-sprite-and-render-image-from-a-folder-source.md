This example assumes there is an folder at wwwroot\images\sprite-images\ that contains two images called image-1.png and image-2.png.

## Create the sprite ##

In the controller, add a using reference.

    using DoTheSpriteThing;

In the controller action, create the sprite.

    var spriteManager = new SpriteManager();
    spriteManager.CreateSprite(
        @"C:\Website\wwwroot\images\sprite-images",
        new SpriteSettings(
            @"C:\Website\wwwroot\images\sprite.png", 
            "/images/sprite.png", 
            @"C:\Website\wwwroot\css\sprite.css"));

## Render the images ##

In the view, register the tag helper.

    @addTagHelper *, DoTheSpriteThing

In the HTML header, reference the generated CSS file.

    <link href="~/css/sprite.css" rel="stylesheet" />

In the HTML body, add spriteimg elements

    <spriteimg sprite-image-id="image-1.png" />
    <spriteimg sprite-image-id="image-2.png" />