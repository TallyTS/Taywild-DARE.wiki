# Overview

The `TextEffect System` is a `TextMeshPro` rich text extension, using the Link attribute to achieve some custom text effects such as Rainbow Text, Wave Text, and Character Jiggle.

![Custom Text Effects](https://user-images.githubusercontent.com/38575320/218213942-313cf0a6-8a28-49ab-b7c9-a4be82fa7f08.gif)

## Limitations
A downside to using this approach is that multiple of these text effects cannot be embedded within each other, for example, Rainbow Wave Text is not natively supported by simply nesting the links. However, if this functionality is desired, combinations of effects can be achieved by requesting such features from [Max](https://github.com/Wolf1938), and the code for each effect would be added to a new link effect.

## Usage
`TextMeshPro` rich text links are used in the same way as the rest of the rich text features. Add `<link="EFFECT NAME">` preceding any region you would like the effect to take place, replacing [EFFECT NAME] with the name of the effect you wish to invoke. Note: all effect names are case sensitive and use lowerCamelCase. Add `</link>` to close the region.

The `TextEffect System` executes in the editor so you will be able to preview your fancy text without having to enter play mode and triggering the `Dialogue System`.

***
### rainbow
![Rainbow Text Effects](https://user-images.githubusercontent.com/38575320/218217712-03e2b5ef-e43d-4673-bfa8-f87ba8119989.gif)

### wave
![Wave Text Effects](https://user-images.githubusercontent.com/38575320/218217751-ca4abb7b-3652-43c6-8c6d-20f0211536fb.gif)

### jiggle
![Jiggle Text Effects](https://user-images.githubusercontent.com/38575320/218217687-36346838-20e3-4e9f-8ad6-9c6588cff259.gif)

### type_speed_
![Text Effect Type Speed](https://user-images.githubusercontent.com/38575320/218596622-f9227cae-9674-4955-8129-26d03444d99f.gif)

![Text Effect Type Speed](https://user-images.githubusercontent.com/38575320/218596626-25a2aa01-2184-444b-998f-655e1c29284c.PNG)

### wait_
![Text Effect Wait](https://user-images.githubusercontent.com/38575320/218596628-ae2e81bb-b6e4-48a1-89b1-70354c25d09b.gif)

![Text Effect Wait](https://user-images.githubusercontent.com/38575320/218596630-b3f5bfce-0fff-4e10-bb49-4b8f7b2fa25d.PNG)
