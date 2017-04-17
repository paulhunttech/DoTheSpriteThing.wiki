## 5.0.0 ##

- **Enhancement**: An image quality can be specified for each image in the sprite. This is a breaking change because previously image quality was forced to 75% but now it is set to 100% unless a specific value is set.

## 4.2.0 ##

- **Enhancement**: A hover image can be specified for each image in the sprite, including placeholders.

## 4.1.1 ##

- **Change**: LGPL licence added to NuGet package.

## 4.1.0 ##

- **Change**: Placeholder image changed.

## 4.0.0 ##

- **Enhancement**: Placeholder images are now supplied in a separate list.
- **Enhancement**: Placeholder image is now displayed if an image does not exist on disk.

## 3.0.0 ##

- **Enhancement**: Size can now be set for each image.
- **Enhancement**: A placeholder image can now be set for each image.

## 2.1.1 ##

- **Change**: Improved efficency of sprite creation. Thanks to [dlemstra](https://github.com/dlemstra) for the tip.

## 2.1.0 ##

- **Enhancement**: Added quality option sprite settings.

## 2.0.1 ##

- **Fix**: Image positions in CSS were calculated incorrectly there were images with null data.

## 2.0.0 ##

- **Enhancement**: Added parameter to CreateSprite that specifies the filename of an image to use when the image data is null.

## 1.0.3 ##

- **Change**: Full stops in the name of the file are replaced with dashes when used as the image ID.

## 1.0.2 ##

- **Change**: The name of the file is used as the image ID when creating a sprite from a folder. Previously the full file path was used.

## 1.0.1 ##

- **New**: Initial release.