# Art Direction
- The original intention was to achieve a stylized two dimensional look to the game. To achieve that, objects would be only defined by their shape, texture and by using a flat (only ambient) shading - so no shadows. 
- During development, the lack of shadows hindered the platforming part of the game and so a simplified per-fragment shading was returned to most of the materials.

## Characters
- Mousketeer - It's a musketeer mouse that fights evil animals and predators, what more can I say. My two main inspirations were the Puss in Boots and Quill from the game Moss.

<img src=https://github.com/user-attachments/assets/0cd368be-f5b4-45bb-bd48-1f074181c2b2 width=45%> <img src=https://github.com/user-attachments/assets/0cb36a20-51ef-4a44-b108-a94e2d7eca14 width=45%>

- Toad - the main baddie of the game, is actually a combination of a toad and a frog.

<img src=https://github.com/user-attachments/assets/6fa62c78-61b0-43ba-b3c9-26a2dcd2771a width=45%> <img src=https://github.com/user-attachments/assets/964c1d7f-981e-4aa9-8c4d-919e4740f257 width=45%>

- Training Dummy - Inanimate training purpose object brought to life by some form of magic. Almost like an automaton - controlled linear movements, but also commands some magic in it’s attacks - whirlwind and the summoning of boulders.

<img src=https://github.com/user-attachments/assets/ea376b8e-2cf2-4d9a-8cd2-2d916a378cc1 width = 90%>

- All characters have a solid outline made using their inverted hulls to make them stand out and hopefully contribute to the intended two dimensional feel of the visuals

## Environment

- The main character is just a mouse (though a badass one) so everything was scaled to be appropriate to it’s size.
- All the level layouts were part of the initial design phase so I only came up with themes for those levels and made appropriate assests for platforms, obstacles, dangers and decorations.
- A pond seemed to me the most appropriate for the Toad encounter.
- The tutorial level was very specific about its layout and I couldn’t figure out how to make it feel like a natural environment other than it being just a trapped dungeon/old cellar.

## Models

- All the objects are at a mid to high poly level of topology, because clear shape outlines are important for this style. Still keeping it to quads for better bone deformation.
- Mousketeer: 23k tris - first model made, the most detailed one, possibly went a bit overboard
- Dummy: 4k tris
- Toad: 3.8k tris

<img src=https://github.com/user-attachments/assets/f4a9388e-f6ff-4ab3-ab87-58b642a4d38f width = 48%> <img src=https://github.com/user-attachments/assets/a4784fa3-5214-4dad-b387-cf6aaca549fb width= 45%>
<img src=https://github.com/user-attachments/assets/2c4bec11-6d0d-4099-9954-7a3756489d0f width = 50%>

- The environmental assets were all on the lower side for polygon count

<img src=https://github.com/user-attachments/assets/1f0da76f-5525-4c1b-a9ed-6a4f54f10817 width=75%>
<img src=https://github.com/user-attachments/assets/7f262aa3-b183-4a4e-9b88-30bf7012e6ba width=75%>

## Textures
- All the object materials were either a solid colour or a single albedo texture.
- The goal of these textures was to bring in some illusion of depth to the models, but also for it to be visibly flat when the viewing angle changes.
- The textures were hand painted using a limited colour palette and usually only a single hue with 3 value variations per material - Shadow colour, midtone and highlight.

## Rigging
- All the characters recieved fairly complex rigs with both IK and FK chains for limbs and other appendages and also additional constraints that allow for stretch in the bones. They were built out of rigify’s metarig building blocks and then extended and altered further to meet the needs of the model’s features.

<img src=https://github.com/user-attachments/assets/c16c7f60-fb33-4bc7-b034-ac795d5a3101 width = 53%> <img src=https://github.com/user-attachments/assets/b8f9028d-e0b6-415d-bd4f-584b0c6ea32f width= 37%>

<img src=https://github.com/user-attachments/assets/ca9ccde4-1e40-4a7f-8992-8cc52359f051 width= 45%> <img src=https://github.com/user-attachments/assets/618f652e-8e46-4eb4-9dbe-90f3529d90c1 width = 45%>

<img src=https://github.com/user-attachments/assets/758a8fac-84fd-4ed3-b34e-8a9d36659581 width = 45%>
<img src=https://github.com/user-attachments/assets/503e5114-ba84-4bcd-a7ba-3549819e43d2 width=45%>

## Animations
- Mouseketeer - He is the main character and I was trying to portray him through the animations as an experienced and sure fighter.
- Toad - Frogs and toads are pretty passive creatures, though when they move they do it in a burst of speed. Our toad isn’t purely natural so he is a bit more sluggish at times, but can do more threatening actions. Toads can’t actually jump that much but look way meaner that frogs. Still, most of my references for the motions were that of frogs. Fun fact - Frogs have evolved to be really incredible at initiating a jump, but not so much at landing. So they often land head first, bonking their heads while landing.
- Dummy - My idea for them was to be some form of magically possessed inanimate training objects, with almost an automaton quality to them. So their motions are unnaturally linear only with slight overshoots and corrections.

- Possibly the most important animations for this game are the attack animations of the bosses. They need to be recognizable and somewhat menacing, so that player learns to react to them.
- All the attacks were split into three stages: Anticipation (something bad is about to happen), Attack(Oh, it’s happening) and Recovery(It happened, now is an opportunity to strike back).
- For each of the characters, all of their attack anticipations have to be unique and easily recognisable. I made sure that each anticipation pose has an unique and distinct shape to it.

![toad_antic_shapes](https://github.com/user-attachments/assets/b4a8bec5-d82d-44f4-bf9a-a65c31234fa4)
![dummy_antic_shapes](https://github.com/user-attachments/assets/55993f56-6e76-4858-a853-8be87215d49e)

- Some of the animations 

![idle](https://github.com/user-attachments/assets/2e0cdc1f-72e9-4ffe-80fc-e8e9ec1b2926)
![stab](https://github.com/user-attachments/assets/cc74a390-7c13-48ae-ab42-80041ec530a1)

![swipe](https://github.com/user-attachments/assets/6bafc695-f3ea-499e-b0f6-fb2b4c70c244)
![slam](https://github.com/user-attachments/assets/6e312573-45ac-4f39-8d48-83123642e024)

![slash](https://github.com/user-attachments/assets/48af7c70-fe48-4c8c-9115-3e1ba5f7c1ee)


- Note: A lot of the animations were left only in a blocking stage due to time constraints and other priorities in the project - so only key poses for each motion were keyed and their transitions were left in a near-default bezier interpolation.

## VFX
- In this project I utilised both the builtin particle systems and custom mesh uv offset based effects


<img src=https://github.com/user-attachments/assets/c364cf4e-acb1-4c98-bff1-e5dd1f4ab1f0 width=32%> <img width=32% alt="glow" src="https://github.com/user-attachments/assets/766b9a56-dfa4-4687-b243-49b8d5f81149" /> <img src=https://github.com/user-attachments/assets/3e3294fd-3739-4057-a62e-3099c2b13d3e width=32%>
![bubble](https://github.com/user-attachments/assets/5c8fb5e1-0631-40b0-a437-2d779370dc82)

<img src=https://github.com/user-attachments/assets/b2a72b49-d110-4559-b2bf-661a40483add width=40%> <img src=https://github.com/user-attachments/assets/5b976bc0-f6d7-43a9-a2cc-6569aa20f9c7 width=40%>
![stun](https://github.com/user-attachments/assets/e2a57dca-9297-47b0-818f-b5b9c68a159c)

<img width="33%" alt="helix_mesh" src="https://github.com/user-attachments/assets/00729d3b-5fad-4ce3-a793-f3cf59a5b103" />
<img width="33%" alt="helix_textured" src="https://github.com/user-attachments/assets/dc373c3e-417d-45ff-9698-2defddf0489d" />

![stun-whole](https://github.com/user-attachments/assets/71cd16b1-3d97-449e-a19d-d0fe95cf89ff)


