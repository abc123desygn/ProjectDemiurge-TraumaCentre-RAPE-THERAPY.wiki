# GUIDE ON USING THE USER INTERFACE

## TXT2IMG TAB
<img width="1232" alt="Screenshot 2023-02-28 at 10 30 13 PM" src="https://user-images.githubusercontent.com/121518935/222030021-6b4a51ae-c5b0-4449-8fc2-4765eb2d5672.png">

### - Prompt
Type what you want to see and hit generate!


### - Negative prompt
Allows you to use another prompt of things the model should avoid when generating the picture. This works by using the negative prompt for unconditional conditioning in the sampling process instead of an empty string.


Original | Negative: purple | Negative: tentacles
-- | -- | --
![negative-base](https://user-images.githubusercontent.com/121518935/222031490-316e0829-ba56-47c2-9db4-b7531465b15b.png) |![negative-purple](https://user-images.githubusercontent.com/121518935/222031570-29568cd5-71ee-4c0b-a42d-8e94070bb299.png) |![negative-tentacles](https://user-images.githubusercontent.com/121518935/222031613-6d783633-16c8-41db-9e94-cc166e26cc8d.png)|  

### - CFG SCALE
The CFG scale adjusts how much the image looks closer to the prompt and/ or input image. If CFG Scale is greater, the output will be more in line with the input prompt and/or input image, but it will be distorted. On the other hand, the lower the CFG Scale value, the more likely it is to drift away from the prompt or the input image, but the better quality.

The value of the CFG scale and the fidelity between the prompt & output images are directly proportional to each other. The value of the CFG Scale and the quality of the output are inversely proportional to each other.

**EXAMPLE:**

Prompt: Portrait of Tom Cruise in red suit, 4k, high quality

![25-2048x1152](https://user-images.githubusercontent.com/121518935/222941212-ef07d56a-40bd-4869-93cf-3ff1eb50a58d.jpg)
At the same time, if you compare the image with the CFG value of 7 and the image with the CFG value of 18, the color and the portrait of the image with the CFG value of 18 are perfectly in line with the prompt. But, there is a lot of noise compared to the image with a CFG value of 7.

If you take images with CFG values of 9 and 10, though the face looks good, the color of the suit is completely different from the input prompt. The faces look oversaturated on images with CFG values above 12. According to me, the image with the CFG value of 7 looks more realistic.

### - SAMPLING STEPS


### - SAVE

### - ZIP

### - SEND TO IMG2IMG
Send the generated IMAGE to IMG2IMG for further editing/refining.

### - SEND TO INPAINT
Send the generated IMAGE to IMG2IMG INPAINT for further editing/refining.

### - Restore faces
Restores distorted faces.


### - Hires. fix
A convenience option to partially render your image at a lower resolution, upscale it, and then add details at a high resolution. By default, txt2img makes horrible images at very high resolutions, and this makes it possible to avoid using the small picture's composition. Enabled by checking the "Hires. fix" checkbox on the txt2img page.

## IMG2IMG TAB

IMG2IMG GENERATES AN IMAGE FROM A TEXT PROMPT AND A STARTING IMAGE. YOU CAN SEND THE STARTING IMAGE TO THE IMG2IMG TAB FROM THE TEXT2IMG TAB.

<img width="1239" alt="Screenshot 2023-02-28 at 10 32 58 PM" src="https://user-images.githubusercontent.com/121518935/222030470-fbdcfa4e-2709-4fd3-8b39-897f6bb685c2.png"> 

### Prompt
Type what you want to see and hit generate!


### Negative prompt
Allows you to use another prompt of things the model should avoid when generating the picture. This works by using the negative prompt for unconditional conditioning in the sampling process instead of an empty string.

### CLIP interrogator
Originally by: https://github.com/pharmapsychotic/clip-interrogator

CLIP interrogator allows you to retrieve the prompt from an image. The prompt won't allow you to reproduce this exact image (and sometimes it won't even be close), but it can be a good start.

![CLIP-interrogate](https://user-images.githubusercontent.com/121518935/222032083-0f0b2b42-69ba-48a3-9998-27e43d502cc5.png)

***


<img width="1233" alt="Screenshot 2023-02-28 at 10 33 28 PM" src="https://user-images.githubusercontent.com/121518935/222030465-6090701d-92fd-4b70-ac75-6f03762f764f.png">

### Attention/emphasis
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

