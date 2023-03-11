# GUIDE ON USING THE USER INTERFACE

## TXT2IMG TAB
<img width="1232" alt="Screenshot 2023-02-28 at 10 30 13 PM" src="https://user-images.githubusercontent.com/121518935/222030021-6b4a51ae-c5b0-4449-8fc2-4765eb2d5672.png">

### - Prompt
Type what you want to see and hit generate!


**NOTE: Adding attention/emphasis in prompt**

Using () in the prompt increases the model's attention to enclosed words, and [] decreases it. You can combine multiple modifiers:

![attention-3](https://user-images.githubusercontent.com/121518935/222941428-a6fee071-87c4-4ce8-bf25-4f71bd49ea8c.jpg)
Cheat sheet:

* a (word) - increase attention to word by a factor of 1.1
* a ((word)) - increase attention to word by a factor of 1.21 (= 1.1 * 1.1)
* a [word] - decrease attention to word by a factor of 1.1
* a (word:1.5) - increase attention to word by a factor of 1.5
* a (word:0.25) - decrease attention to word by a factor of 4 (= 1 / 0.25)
* a \(word\) - use literal () characters in prompt
With (), a weight can be specified like this: (text:1.4). If the weight is not specified, it is assumed to be 1.1. Specifying weight only works with () not with [].

If you want to use any of the literal ()[] characters in the prompt, use the backslash to escape them: anime_\(character\).


### - Identifier
the identifier is the phrase you number your instance images (images of subject) with. You can generate images with or without your subject. You use unique identifier if you want the software to generate images of the subject as you describe. If you labeled your images with the identifier "phtmejhn" e.g phtmejhn (1).jpg, phtmejhn (2).jpg, phtmejhn (3).jpg then you would use the phrase "phtmejhn" in your **PROMPT** to generate images of your subject. 

**EXAMPLE 1:** So if you would like to generate an image of your subject in a suit (and you used the phrase **phtmejhn** to label images) then you could type: 

> PROMPT **phtmejhn in a suit.**

**EXAMPLE 2:**
If you labeled your images with the identifier "picosro" e.g picosro (1).jpg, picosro (2).jpg, picosro (3).jpg then you would use the phrase "picosro" in your PROMPT to generate images of your subject.

> PROMPT **picosro in a suit.**


### - Token 
The **token** is a phrase that you use to activate the particular style in ProjectDemiurge. To use it just type the **token** into the **prompt** box when you type what you want to see (It is recommended that you use it at the beginning of your prompt). Be sure use your token when you type in your prompt! The tokens for **ProjectDemiurge** are as follows:

* **RetrowaveStudio (2 Styles)**

> (Synthwave) token 1 - 'snthwve style'

> (Inkpunk) token 2 - 'nvinkpunk'

So if you would like to generate an image of your subject  in a suit in RetrowaveStudio (and you use the phrase **phtmejhn** to label images) then you could type: 

> **nvinkpunk phtmejhn in a suit.**

OR

> **snthwve style phtmejhn in a suit.**


* **Modeling Agency A**

> token - modelshoot style

**EXAMPLE USAGE: (MODELING AGENCY A)**
![MODELSHOOT SAMPLE B](https://user-images.githubusercontent.com/121518935/223868283-aa4fcec4-6a94-49df-894f-fda940fdc646.jpeg)

* **Modeling Agency B**

> token - timeless style

* **Modeling Agency C**

> token - portrait+ style

**EXAMPLE USAGE:**
![MODELING AGENCY C SAMPLE B](https://user-images.githubusercontent.com/121518935/223868383-956175f4-fc96-418b-a13e-f45fc35a33e3.jpeg)


* **Modeling Agency D**

> token - analog style

* **Modeling Agency E**

> token - lnkdn photography

* **TraumaCentre**

> NON TOKEN REQUIRED


### - Negative prompt
Allows you to use another prompt of things the model should avoid when generating the picture. This works by using the negative prompt for unconditional conditioning in the sampling process instead of an empty string.


Original | Negative: purple | Negative: tentacles
-- | -- | --
![negative-base](https://user-images.githubusercontent.com/121518935/222031490-316e0829-ba56-47c2-9db4-b7531465b15b.png) |![negative-purple](https://user-images.githubusercontent.com/121518935/222031570-29568cd5-71ee-4c0b-a42d-8e94070bb299.png) |![negative-tentacles](https://user-images.githubusercontent.com/121518935/222031613-6d783633-16c8-41db-9e94-cc166e26cc8d.png)|  

### - WIDTH 
Sets the width of the generated images

### - HEIGHT 
Sets the height of the generated images

### BATCH SIZE
Batch size is the number of images generated each time. Since the final images are very dependent on the random seed, it is always a good idea to generate a few images at a time. This way, you can get a good sense of what the current prompt can do.

Recommendation: Set batch size to 4 or 8.


### - CFG SCALE
The CFG scale adjusts how much the image looks closer to the prompt and/ or input image. If CFG Scale is greater, the output will be more in line with the input prompt and/or input image, but it will be distorted. On the other hand, the lower the CFG Scale value, the more likely it is to drift away from the prompt or the input image, but the better quality.

The value of the CFG scale and the fidelity between the prompt & output images are directly proportional to each other. The value of the CFG Scale and the quality of the output are inversely proportional to each other.

Classifier Free Guidance scale is a parameter to control how much the model should respect your prompt.

**1 – Mostly ignore your prompt.**

**3 – Be more creative.**

**7 – A good balance between following the prompt and freedom.**

**15 – Adhere more to prompt.**

**30 – Strictly follow the prompt.**

Below are a few examples of increasing the CFG scale with the same random seed. In general, you should stay away from the two extremes – 1 and 30.

Recommendation: Start with 7. Increase if you want it to follow your prompt more.

**EXAMPLE:**

Prompt: Portrait of Tom Cruise in red suit, 4k, high quality

![24-2048x1152](https://user-images.githubusercontent.com/121518935/223868891-fd72e40a-c18f-437c-b36f-896ac82f2dd9.jpg)
![25-2048x1152](https://user-images.githubusercontent.com/121518935/222941212-ef07d56a-40bd-4869-93cf-3ff1eb50a58d.jpg)
At the same time, if you compare the image with the CFG value of 7 and the image with the CFG value of 18, the color and the portrait of the image with the CFG value of 18 are perfectly in line with the prompt. But, there is a lot of noise compared to the image with a CFG value of 7.

If you take images with CFG values of 9 and 10, though the face looks good, the color of the suit is completely different from the input prompt. The faces look oversaturated on images with CFG values above 12. According to me, the image with the CFG value of 7 looks more realistic.

### - SEED
A number that affects the generated images. a different seed will generate different variations within the generated images. The random seed determines the initialize noise pattern and hence the final image.

Setting it to -1 means using a random one every time. It is useful when you want to generate new images. On the other hand, fixing it would result in the same images in each new generation.

How to find the seed used for an image if you use random seed? In the dialog box, you should see something like:

Steps: 20, Sampler: Euler a, CFG scale: 7, Seed: 4239744034, Size: 512×512, Model hash: 7460a6fa


Simply copy this seed value to seed input box. If you generate more than one image at a time, the seed value of the second image is this number incremented by 1, and so on. Alternatively, click the recycle button to reuse the seed from the last generation.

Recommendation: Set to -1 to explore. Fix to a value for fine-tuning.



### - SAMPLING STEPS

Quality improves as the sampling step increases. Typically 20 steps with Euler sampler is enough to reach a high quality, sharp image. Although the image will still change subtly when stepping through to higher values, it will become different but not necessarily higher quality.

Recommendation: 20 steps. Adjust to higher if you suspect quality is low.

### - HIRES. FIX
A convenience option to partially render your image at a lower resolution, upscale it, and then add details at a high resolution. By default, txt2img makes horrible images at very high resolutions, and this makes it possible to avoid using the small picture's composition. Enabled by checking the "Hires. fix" checkbox on the txt2img page.



### - SAVE

### - ZIP

### - SEND TO IMG2IMG
Send the generated IMAGE to IMG2IMG for further editing/refining.

### - SEND TO INPAINT
Send the generated IMAGE to IMG2IMG INPAINT for further editing/refining.

### - Restore faces
Restores distorted faces.


## IMG2IMG TAB

<img width="1239" alt="Screenshot 2023-02-28 at 10 32 58 PM" src="https://user-images.githubusercontent.com/121518935/222030470-fbdcfa4e-2709-4fd3-8b39-897f6bb685c2.png"> 

### - Prompt
Type what you want to see and hit generate! (Same as prompt in the txt2img tab).


### - Negative prompt
Allows you to use another prompt of things the model should avoid when generating the picture. This works by using the negative prompt for unconditional conditioning in the sampling process instead of an empty string.

### - CLIP interrogator
Originally by: https://github.com/pharmapsychotic/clip-interrogator

CLIP interrogator allows you to retrieve the prompt from an image. The prompt won't allow you to reproduce this exact image (and sometimes it won't even be close), but it can be a good start.

![CLIP-interrogate](https://user-images.githubusercontent.com/121518935/222032083-0f0b2b42-69ba-48a3-9998-27e43d502cc5.png)

### - Img2Img Tabs

Within the img2img tab there are also 5 tabs (scroll down):
1. img2img
2. sketch
3. inpaint
4. inpaint sketch
5. inpaint upload

<img width="1233" alt="Screenshot 2023-02-28 at 10 33 28 PM" src="https://user-images.githubusercontent.com/121518935/222030465-6090701d-92fd-4b70-ac75-6f03762f764f.png">

**IMG2IMG** 

IMG2IMG GENERATES AN IMAGE FROM A TEXT PROMPT AND A STARTING IMAGE. YOU CAN SEND THE STARTING IMAGE TO THE IMG2IMG TAB FROM THE TEXT2IMG TAB. IMG2IMG Deconstructs an input image using a reverse of the Euler diffuser to create the noise pattern which is then used to construct the input prompt. First drop the initial image in the box below the prompt fields then type what you want to see generated with from that image.

**EXAMPLE:**
Original Image | Generated Image (Prompt: "A fantasy landscape, trending on artstation") | 
-- | -- |
![download (4)](https://user-images.githubusercontent.com/121518935/224484477-b4527cc4-78e7-4598-87d5-077ccec27b51.png)| ![download (5)](https://user-images.githubusercontent.com/121518935/224484486-b79d36ee-e3ab-4aa0-ad33-6ca1e8ffa239.png)|  




**SKETCH (2ND IMG2IMG TAB)**

The Sketch tab allows you to use a sketch and a text prompt to generate another image.

**PROMPT:** 'A man with golden armor, and mask, rises from the sands, a shiny golden magical staff in one hand, Artstation, Cinematic, Golden Hour, Sunlight, detailed, elegant, ornate, desert, rocky mountains, a big shiny white sun in the background, Illustration, by Weta Digital, sandstorm, Painting, Saturated, Sun rays'. 

![img2img-warrior](https://user-images.githubusercontent.com/121518935/224203012-ec1b9e90-3e15-4853-9590-060ad787e0f8.jpg)

**INPAINT (3RD IMG2IMG TAB)**

Inpainting allows you to select a section of the image and edit it with a text prompt. Draw a mask over a part of the image, and that part will be in-painted.

![inpainting](https://user-images.githubusercontent.com/121518935/224495087-e076514d-2064-40cf-ad7e-a5de2a674991.png)


PROMPT: A CUTE PANDA ON A BENCH
![maxresdefault](https://user-images.githubusercontent.com/121518935/224486844-ea237fca-5c05-4780-9990-645e56062ee4.jpg)

Options for inpainting:

* draw a mask yourself in the User Interface editor

* erase a part of the picture in an external editor and upload a transparent picture. Any even slightly transparent areas will become part of the mask. Be aware that [some editors](https://docs.krita.org/en/reference_manual/layers_and_masks/split_alpha.html#how-to-save-a-png-texture-and-keep-color-values-in-fully-transparent-areas) save completely transparent areas as black by default.

* change mode (to the bottom right of the picture) to "Upload mask" and choose a separate black and white image for the mask (white=inpaint).

**INPAINT SKETCH (4TH IMG2IMG TAB)**

Inpaint sketch allows you to select a section of the image and edit it with a sketch.


**INPAINT UPLOAD (5TH IMG2IMG TAB)**

Inpaint upload allows you to upload a mask image and which allows you to edit the affected regions with a text prompt.









### - ControlNet 
ControlNet doesn’t have its own tab in the User Interface. Instead it’ll show up as a its own section at the bottom of the txt2img and the img2img tabs. To use ControlNet type "[controlnet]" in the prompt after loading the control image in the ControlNet section.

Scroll down and expand this section either in the txt2img tab or the img2img tab.

NOTE: CONTROLNET AND IMG2IMG ARE NOT THE SAME THING.

![2023-02-23-16_04_27-Stable-Diffusion](https://user-images.githubusercontent.com/121518935/224205228-92c5a82c-75c2-4ae3-ba5d-693e0e8eea09.png)


To-dos:

1. Check “Enable“
2. Select a Preprocessor and then select the corresponding Model (eg. openpose & control_openposer-fp16).

**ControlNet with Canny Edge**

![ControlNet-0-770x692](https://user-images.githubusercontent.com/121518935/224424453-706aa4ef-3c0c-46ad-abfc-a3d79bc49207.jpg)


Prompt: "bird"
![p1](https://user-images.githubusercontent.com/121518935/224207823-aaa6ec10-b15e-42e9-a5b4-ea902629be23.png)

Prompt: "cute dog"
![p2](https://user-images.githubusercontent.com/121518935/224207908-9f5efb5c-7b21-4e2c-943d-8bb060923675.png)

**ControlNet with M-LSD Lines**
Prompt: "room"
![p3](https://user-images.githubusercontent.com/121518935/224208042-7c1170db-2517-4f3f-b88d-fe847b9c2474.png)

Prompt: "building"
![p4](https://user-images.githubusercontent.com/121518935/224208117-28494ea4-99bf-4b5f-b2c6-198d6f357705.png)


**ControlNet with HED Boundary**

Prompt: "oil painting of handsome old man, masterpiece"
![p5](https://user-images.githubusercontent.com/121518935/224208263-e8731e82-5be7-478c-abf6-6d89201b17d3.png)

Prompt: "Cyberpunk robot"
![p6](https://user-images.githubusercontent.com/121518935/224208435-e0037234-16cd-4d41-836c-8e446fe7a0dd.png)

**ControlNet with User Scribbles**

Draw scribbles outside the UI (using your favorite drawing software, for example, MS Paint, mobile phone) and then import the scribble image.

Prompt: "turtle"

![p7](https://user-images.githubusercontent.com/121518935/224208655-fa668e5e-6892-4fda-b794-3c7418173979.png)

**ControlNet with Human Pose**

input an image and then the Openpose will detect the pose for you.

![ControlNet-3-770x439](https://user-images.githubusercontent.com/121518935/224424655-e4a42523-9147-460d-93ac-c79314a1e839.jpg)
![ControlNet](https://user-images.githubusercontent.com/121518935/224424658-7c53e938-a590-4f2d-8cab-e4e808e0f130.jpg)


Prompt: "Chief in the kitchen"
![p11](https://user-images.githubusercontent.com/121518935/224208869-e9012404-292c-488a-90d2-f622dbb3c71a.png)

Prompt: "An astronaut on the moon"

![p12](https://user-images.githubusercontent.com/121518935/224208934-bf4dac05-f009-4124-a311-205d01862db7.png)

**ControlNet with Semantic Segmentation**
input an image and then a model called Uniformer will detect the segmentations for you.

Prompt: "House"

![p13 (1)](https://user-images.githubusercontent.com/121518935/224209272-dff48278-306d-4278-8073-c3dbaf8e8fe3.png)

Prompt: "River"

![p14](https://user-images.githubusercontent.com/121518935/224209320-b10cb967-6768-47f4-aacd-8e6beb2673fa.png)

**ControlNet with Depth**

Prompt: "Stormtrooper's lecture"

![p15](https://user-images.githubusercontent.com/121518935/224209555-f1de0e2a-caf5-42b1-a05a-9f8b94eefe91.png)

**ControlNet with Normal Map**

Prompt: "Cute toy"

![p17](https://user-images.githubusercontent.com/121518935/224209711-9663fe10-41ee-4d81-bf2f-1a5baa86a1e8.png)

Prompt: "Plaster statue of Abraham Lincoln"

![p18](https://user-images.githubusercontent.com/121518935/224209792-0466fb89-c445-4d14-8c2b-27664232b2e6.png)


**EXAMPLE: CONTROLNET IN IMG2IMG TAB**


Same as always. Drag and drop the image you want to use into the normal img2img input area. To use ControlNet add [controlnet] to your prompt.

Here I’ll use an image of Darth Vader:

![2023-02-23-16_07_20-NVIDIA-GeForce-Overlay-1](https://user-images.githubusercontent.com/121518935/224205793-d4dca9f2-99f2-47b7-bf8e-7b5cde44437d.png)

Then scroll down to the ControlNet section. Drag and drop your controller image into the ControlNet image input area.

The controller image is what you will actually use to constrain/control the result. What you’re using for this image really depends on what model you are using.

For example, if you’re using the OpenPose model, the controller image will contain the actual pose you want.

As an example, I’m going to use this image of a man on a bus:

![2023-02-23-16_14_57-Stable-Diffusion](https://user-images.githubusercontent.com/121518935/224205890-3c580543-850a-4650-9278-e7bd3e67280d.png)

You won’t actually see the original pixels of this controller image reflected in the final image.

The only thing that matters is what information the ControlNet model you choose processes from this image (scroll down and click Preview annotation result to see what information the ControlNet model extrapolates from the controller image).

Remember to write a prompt! I’m taking a few thematic and stylistic elements from my original image, using the ControlNet image to control the pose, and finally using the prompt to really drive things home:

**PROMPT:** [controlnet] darth vader sitting on bus looking at his phone wearing black gloves, new york city passing by outside. 

Press Generate:

![00079-562447729](https://user-images.githubusercontent.com/121518935/224206070-1ecf083d-ceb5-49c5-9a45-b8c5debc2455.png)

Keep in mind OpenPose is one of many models, each with different possiblities and applications. I recommend you download and test all the models for yourself!




***





