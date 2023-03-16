Sprite assets are added to your GameContent bundle under the `Graphics/pages` directory. Each subdirectory of `pages` is considered a separate texture page, and each Aseprite file contained within that folder is a sprite asset that belongs to that texture page.

Aseprite files are utilized for a few reasons, but the most important one is the data that can be scraped from the individual layers. Each AM2E Sprite has an origin and optional "attach points."

To define the sprite's origin, add a layer called '_origin' and draw a single pixel as the origin on the first frame.

To define the sprite's attach points, add a layer called `_attach_name` where 'name' is replaced with the desired name of your attach point. Your sprite may contain multiple of these. Each attach point's position updates per-frame if you draw a pixel for it on each frame. Think of it as an "extra origin" that you can set to move with other parts of the sprite in its animation.

If you want to know how this all works on the backend you can just watch this video lol https://youtu.be/DHgZ_4Ogkl4