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