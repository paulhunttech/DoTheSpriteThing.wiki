In the controller, add a using reference.

    using DoTheSpriteThing;

In the controller action, create the sprite.

    IReadOnlyCollection<IImage> images = new List<IImage>
    {
        new ByteArrayImage("a", System.IO.File.ReadAllBytes(@"C:\Website\wwwroot\images\image.png"),    
    };

    var spriteManager = new SpriteManager();
    spriteManager.CreateSprite(
        images,
        new SpriteSettings(
            @"C:\Website\wwwroot\images\sprites\sprite.png", 
            new SpriteSettings(@"C:\Website\wwwroot\images\sprites\sprite.png", "/images/sprites/sprite.png", @"C:\Website\wwwroot\css\sprite.css")
        );