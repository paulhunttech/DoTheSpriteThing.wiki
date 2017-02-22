Add a using reference to a class.

    using DoTheSpriteThing;

Create the list of images to include in the sprite.

    IReadOnlyCollection<IImage> images = new List<IImage>
    {
        new ByteArrayImage("a", System.IO.File.ReadAllBytes(@"C:\Website\wwwroot\images\image.png"),    
    };

Generate the sprite.

    var spriteManager = new SpriteManager();
    spriteManager.CreateSprite(
        images,
        new SpriteSettings(
            @"C:\Website\wwwroot\images\sprites\sprite.png", 
            new SpriteSettings(@"C:\Website\wwwroot\images\sprites\sprite.png", "/images/sprites/sprite.png", @"C:\Website\wwwroot\css\sprite.css")
        );