_This example assumes there is an folder at wwwroot\images\sprite-images\ that contains the images to be included in the sprite_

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