_This example assumes there is an folder at C:\Website\wwwroot\images\ that contains an image file called image1.png and a function called GetImageByteArray that returns a byte array representation of an image._

Add a using reference to a class.

    using DoTheSpriteThing;

Create the list of images to include in the sprite. Images can be loaded from the file system or from byte arrays.

    IReadOnlyCollection<IImage> images = new List<IImage>
    {
        new FileImage(new FileInfo(@"C:\Website\wwwroot\images\image1.png")),
        new ByteArrayImage("image2-png", GetImageByteArray())
    };

Generate the sprite.

    var spriteManager = new SpriteManager();
    spriteManager.CreateSprite(
        images,
        new SpriteSettings(
            @"C:\Website\wwwroot\images\sprites\sprite.png", 
            new SpriteSettings(
                @"C:\Website\wwwroot\images\sprites\sprite.png", 
                "/images/sprites/sprite.png", 
                @"C:\Website\wwwroot\css\sprite.css")
    );