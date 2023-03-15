**Welcome to the ProjectDemiurge wiki!**


# INTRO

### GOOGLE COLAB
The document you will be using is not a static web page, but an interactive environment called a Colab notebook that lets you write and execute code.

The requirements to run this SOFTWARE are quite high so we will be using Colaboratory. Colab notebooks execute code on Google's high end cloud servers, meaning you can leverage the power of Google hardware, including GPUs and TPUs, regardless of the power of your machine. All you need is a browser. You can also use this notebook to set up ProjectDemiurge SOFTWARE locally instead of on the cloud. Colab runtimes are also ephemeral (meaning everything you installed/put on the system gets erased each and every time you disconnect and delete a session), but your data will be saved to your Google drive. The free tier of Google Colab requires no subscription and gives you a fair amount of free compute units that renew. If you need more compute units or access to faster more powerful machines you can purchase a subscription for the PRO or PRO+ version of Google Colab [HERE](https://colab.research.google.com/signup). You can also purchase compute units as needed without a subscription (prepaid). To use Google Colab first sign up for a free Google Gmail account (you also get a free Google Drive to store your files) [HERE](https://accounts.google.com/signup). 

Google Colab runs on a pre-configured **Linux** Ubuntu system with **Python** Pre-Installed.



NOTE: FOR THIS WIKI THE SUBJECT USED TO TRAIN THE A.I WILL BE SHREK.

# STEPS TO USING TRAUMA CENTER:

### A) BASIC GUIDE: 
* STEPS 1-6 SHOULD RUN NO PROBLEM. YOU DON'T HAVE TO DO ANYTHING BUT RUN THE CELL. **(STRAIGHTFORWARD)**
* STEP 7 SELECT WHICH ControlNet module you want to install. You have the option to install all modules. **(STRAIGHTFORWARD)**
* IN STEP 8 YOU RUN THE CELL AFTER YOU ENTER A SESSION NAME OR PROVIDE A SESSION LINK. **(STRAIGHTFORWARD)**
* IN STEP 9A YOU UPLOAD PICTURES OF THE SUBJECT. 7B AND 7C ARE OPTIONAL **(STRAIGHTFORWARD)**
* **CELL 10 IS THE ONLY CELL THAT MIGHT TAKE SOME WORK (THOUGH I TRY TO PROVIDE THE BEST DEFAULT VALUES FOR THE AVERAGE PHOTO). SEE SECTION ON TUNING HYPERPARAMETERS.**

* STEPS 11: RUN THE CELL AND CLICK THE LINK. THIS STEP LAUNCHES THE USER INTERFACE **(STRAIGHTFORWARD)**

* STEP 12: RUN THE CELL AND REMOVE ANY UNWANTED SESSIONS. **(STRAIGHTFORWARD)**.

### B) IN DEPTH GUIDE: 

## 1.1 OPEN NOTEBOOK AND CONNECT TO THE RUNTIME. RUN THE FIRST CELL (INSTRUCTIONS). 

Running this cell will generate the instructions if they aren't already printed. This is an optional cell.




<img width="1341" alt="Screenshot 2023-03-15 at 7 33 35 AM" src="https://user-images.githubusercontent.com/121518935/225297311-e4643962-3002-4cd7-a684-ec69c6eb0cc7.png">



## 1.2 RUN THE NEXT CELL (MOUNT GOOGLE DRIVE). 
You will be asked to sign in with your Google account. YOUR GOOGLE DRIVE WILL BE USED TO STORE THE IMAGES YOU UPLOAD AS WELL AS THE FILE THAT WILL BE USED TO GENERATE IMAGES OF THE SUBJECT. AFTER TRAINING THE A.I ON A SUBJECT YOU CAN SAVE THIS FILE TO DO FURTHER TRAINING OR TO GENERATE MORE IMAGES. TO LOAD A PREVIOUS SESSION ENTER THE SESSION NAME IN THE CREATE/LOAD SESSION CELL.



<img width="1340" alt="Screenshot 2023-03-15 at 7 37 12 AM" src="https://user-images.githubusercontent.com/121518935/225297952-7279162a-cd45-47ac-a634-ede1e8aa97c1.png">


After signing in you will be returned to the notebook where we can start running our next cells.

## 2. (run the cell) INSTALL DEPENDENCIES 1. 
After gdrive mounting you will run the Dependencies cell

## 3. (run the cell) INSTALL DEPENDENCIES 2.
Skip this cell if you are loading a previous session that contains a trained model. If you want to load a previous a session enter the session name in the next cell (CREATE/LOAD SESSION).

## 4. (run the cell) INSTALL DEPENDENCIES 3.


## 5. (run the cell) Conversion.

## 6. (run the cell) INSTALL DEPENDENCIES 4.

## 7. (run the cell) INSTALL ControlNet Extension.
Select an module from the dropdown menu. You have the option to install **ALL** ControlNet modules. If you run out of space on you Google Drive you can delete modules to clear space (ControlNet modules stored MyDrive > sd > stable-diffusion-webui > extensions on your Google Drive).


<img width="1341" alt="Screenshot 2023-03-15 at 7 38 39 AM" src="https://user-images.githubusercontent.com/121518935/225300629-880b013e-5618-49d4-98c2-1c35fed2c181.png">


## 8. CREATE/LOAD SESSION
Time to create a session, the session name (**Session_Name**) can be anything you want as you only use it to load previously trained models to retrain/use. If you use a previous **Session_Name** that session will be loaded. If you use a new **Session_Name** a new session will be created.  I usually just name it the same as my **instance token**. If you use **Session_Name** leave **Session_Link_optional** blank and vice versa. Use **Session_Link_optional** only if you want to use a Session stored on a Google Drive that isn't the Google Drive connected to the runtime in **step 1**. Run the cell after you input the session name.



Important: Don’t use spaces in the session name. Instead, use _ or -.

**EXAMPLE 1**

<img width="1342" alt="Screenshot 2023-03-15 at 7 50 00 AM" src="https://user-images.githubusercontent.com/121518935/225300849-45913d68-a09c-4676-9793-b6e64da01405.png">




**EXAMPLE 2**

![208593518-538167d1-6072-4acd-9b98-cc697a83d59a](https://user-images.githubusercontent.com/121518935/221379815-6d1edbee-8e36-4dff-be12-fc49bef47af9.jpg)



## 9. UPLOAD IMAGES

### A) UPLOAD INSTANCE IMAGES

<img width="1249" alt="Screenshot 2023-03-03 at 9 38 08 PM" src="https://user-images.githubusercontent.com/121518935/222869643-71f7f371-0406-45e5-a77a-98bcb7fba47c.png">


### Choosing Images

When choosing images, it’s recommended to keep the following in mind to get the best results:

* Upload a variety of images of your subject. If you’re uploading images of a person, try something like 70% close-ups, 20% from the chest up, 10% full body, so Stable Diffusion also gets some idea of the rest of the subject and not only the face.
Try to change things up as much as possible in each picture. This means:

* Varying the body pose

* Taking pictures on different days, in different lighting conditions, and with different backgrounds

* Showing a variety of expressions and emotions

* When generating new images, whatever you capture will be over-represented. For example, if you take multiple pictures with the same green field behind you, it’s likely that the generated images of you will also contain the green field, even if you want a dystopic background. This can apply to anything, like jewelry, clothes, or even people in the background. If you want to avoid seeing that element in your generated image, make sure not to repeat it in every shot. On the other hand, if you want it in the generated images, make sure it’s in your pictures more often.

* It’s recommended that you provide 10 images of what you’d like to train the A.I on to get great results, when training on faces.

* Using old images from around the same time will result in the subject looking younger (the age the were in the old pictures) in the generated images.


### Cropping Images

Before the images can be processed they must first be resized. This notebook includes an automatic smartcrop but if it doesn't work I highly recommended cropping your images down to 512x512 before uploading for training to avoid any unexpected results. An easy method of doing this is using a website like https://www.birme.net/


### Labeling Images (Identifier)

once your images are resized you will need to rename them all to the same unique identifier this will be how you call upon your style/subject in stable diffusion after the training , an easy way to rename all your files on Windows is to select all the ones you need to rename then hit F2 and rename to whatever you want the **identifier** to be this should rename all files to **identifier (1) identifier (2)** and so on. For this wiki I will be using shrk for shrek. It is best to use a word that isn't a real word for the identifier. All images should be the in same format (e.g .jpg, .jpeg, .png etc). Use a variety of different images preferably in  a variety of different lighting situations (mostly close ups (face/shoulders), then some mid shots, few full body shots). make sure your identifier isn't a real word.

The identifier is the phrase you number your instance images (images of subject) with. You can generate images with or without your subject. You use unique identifier if you want the software to generate images of the subject as you describe. If you labeled your images with the identifier "phtmejhn" e.g phtmejhn (1).jpg, phtmejhn (2).jpg, phtmejhn (3).jpg then you would use the phrase "phtmejhn" in your PROMPT to generate images of your subject. If you labeled your images with the identifier "picosro" e.g picosro (1).jpg, picosro (2).jpg, picosro (3).jpg then you would use the phrase "picosro" in your PROMPT to generate images of your subject.





**Additional Options:**


**Remove_existing_instance_images:** If you already uploaded some images, but want to remove them to run the cell and upload other images again, then that’s what Remove_existing_instance_images is for. If you want to keep the previously uploaded images, then uncheck that box.

**IMAGES_FOLDER_OPTIONAL:** If you have a folder on your Google Drive that already contains your images, then just provide the path to it and then run the cell, instead of uploading the images from your computer.

**Crop_images:** Check this if you haven’t already cropped them yourself. They’ll be cropped in squares, and you can set the crop size yourself. It’s left to 512 by default because 512 x 512 px is the usual image dimension used.

**A note on training multiple subjects:**

Training multiple subjects of the same gender on the same model is may lead to blending between them. 
To mitigate blending of multiple subjects, it may help using UNet_Learning_Rate: 2e-6 instead of the default 5e-6. However. It is recommended that training a subject on a separate model may give better results.


![208595856-2e806936-92e8-4781-ad4b-52aac1fe2ec8](https://user-images.githubusercontent.com/121518935/221380551-34a0c7d5-4295-485e-a1b1-30ec5ae2a211.jpg)

### Uploading Images
Now we should be ready to upload our instance images to do so just hit play on the instance images cell and at the bottom you should see options to upload or cancel the upload.

![208600246-d41a0247-8ee8-40ba-bbbb-11ec2eada612](https://user-images.githubusercontent.com/121518935/221379305-338c7e29-f827-4351-b7d5-890545d72d65.jpg)

Once completed your next option is to upload concept images these images will be used as heavy regularisation and should be similar to what you are training on to help the model create images of your trained subject in many different poses or backgrounds that aren't in the instance images essentially helping to not overfit your model.

## B) CAPTIONS (Optional)
Opens a tool to manually create captions or edit existing captions of the instance images.

* For each training image, create a text file with the same filename (e.g. "train1.jpg" > "train1.txt")

* Describe each training image manually — don't use automatic captioning via CLIP/BLIP

* Describe the content of each training image in great detail — don't describe the style

* My images mostly contained faces, and I mostly used this template:

* * a [closeup?] of a [emotional expression] [race] [young / old / X year old] [man / woman / etc.],

* * with [hair style and color] and [makeup style],

* * wearing [clothing type and color]

* * while [standing / sitting / etc.] near [prominent nearby objects],

* * [outside / inside] with [blurry?] [objects / color ] in the background,

* * in [time period]

For example: "a surprised caucasian 30 year old woman, with short brown hair and red lipstick, wearing a pink shawl and white shirt, while standing outside, with a ground and a house in the background, in the 1950s"

* Use the instance prompt "keyword [filewords]" and the class prompt "[filewords]"


### C) UPLOAD CONCEPT IMAGES FOR REGULARIZATION (OPTIONAL)
Concept images are like **class images** but during training they are treated as instance images without including the identifier and **trained only to the text encoder** to help with diversity and variety. Concept images are essentially like class images but during training they are treated as instance images without including the identifier and trained only to the text encoder to help with diversity and variety. Class images are Regularization images for **PRIOR-PRESERVATION LOSS** to prevent overfitting. To learn more about prior-preservation loss (with examples) see the section on TIPS FOR TUNING HYPERPARAMETERS. **CONCEPT IMAGES** replace class images, and they act as heavy **REGULARIZATION**.

The filename doesn’t matter for concept images or the resolution. All that matters is the content of the image.

**EXAMPLE**: you use 10 instance pictures of a specific person in a garage using the identifier “crrrr“, without concept images. At inference, most of the output when you use the term “crrrr” or even person will be a person inside a garage, because the terms person and garage are overwritten by the embeddings from the instance images when training the text encoder.

Now you start over with the same instance images, but this time you add 200 concept images of different cars in different places, you set the text_encoder_concept_steps to 1500 steps, and now the text encoder receives more information about the token “car” and able to put it in different situations. At inference you will get relatively diverse situations for the car whilst keeping the same characteristics of the trained car.

## 10. TRAINING A.I TO RECOGNIZE SUJECT

<img width="1342" alt="Screenshot 2023-03-15 at 7 51 06 AM" src="https://user-images.githubusercontent.com/121518935/225301198-ecdcce9e-919f-42a3-aba1-e0580d138fbf.png">


**IN THIS STEP YOU NEED TO TUNE HYPERPARAMETERS. SEE THE CRASH COURSE (TUTORIAL) ON TUNING HYPERPARAMETERS FOR MORE DETAILS.**



The **text_encoder** is really finicky and can be frustrating to mess around with if you overtrain on your first run you'll have to retrain the model all together the 350 default is a really good starting point (for a style maybe try starting at 150 and test the model to see if it needs a little more training)

The **concept_text_encoder** is a recent addition to the notebook again read Ben's brief explanation about it and just test from there if you have any findings to share start a discussion thread :)

You most likely won’t have to touch these options if this is your first time, but we’ll still explain them just in case:

**Resume_Training**: You’ll check this box if you want to continue training the model after you’ve tested it.

**UNet_Training_Steps**: These are the training steps (also referred to as iterations or epochs) that the model undergoes during the training process. Each step involves passing images through the model, computing the loss, and updating the model’s weights to improve its performance.

**UNet** is a popular neural network architecture that Stable Diffusion uses to identify the different components within an image. A neural network architecture is like the blueprint that tells the computer how to connect all its different parts so it can learn how to draw the lines correctly.

SETTINGS

**UNet_Learning_Rate**: The learning rate is how quickly a model learns.

**Text_Encoder_Training_Steps**: The training steps for the text encoder. [

**Text_Encoder_Concept_Training_Steps**: This is if you’re using concept images. 

**Text_Encoder_Learning_Rate**: The learning rate for the text encoder. 

**External_Captions**: To use external captions for images just write a .txt file with the same name as the corresponding image, and upload the .txt files along with the images. 

**Style_Training**: This is for when you’re training styles. I’m not sure what different it makes yet. Will update when I do.
Resolution: The resolution of the images you’re training the model on. I have only tested with 512px.

**Save_Checkpoint_Every_n_Steps**: This option enables you to save the fine-tuned model at different points during the training. This is useful if you suspect that the number of steps you’ve set is too many, and it will overtrain Stable Diffusion. Overtraining is where the model will end up generating almost exactly the pictures you gave it, which means it won’t generate original work.

**Save_Checkpoint_Every**: the model will save the model each X steps you set. If you set it to 500 it will save it at 500, then 1000, then 1500 and so on.

**Start_saving_from_step**: this is the minimum amount of steps from which DreamBooth will start to save the model.
Disconnect_after_training: You may want to leave it to train the model and forget about it. Google Colab free might not let you use a GPU for the rest of the day if you use it for too long, and Colab Pro uses up units. If you know you won’t be around when it’s done training, then best check this box.

Once all your settings are in hit the play button and wait for the training to complete.

![208623229-bd67891c-b830-4eff-8eab-6b42f0223083](https://user-images.githubusercontent.com/121518935/221379340-f9845595-d709-4680-a7f9-0c1ab48d86f5.jpg)

Once completed it will convert into a ckpt that can be found in your gdrive under fast-dreambooth/Sessions/shrk but we don't need to go there.

## 11. LAUNCH USER INTERFACE (TO GENERATE IMAGES).
In the next cell "Test the trained model" you have the option to load a previous session by naming it or load a custom ckpt from a gdrive directory but if you just finished a training session it will default load that newly trained model so no need to mess with those settings.

We have a few options:

If you have just fine-tuned the model for the first time, and want to test your newly created model, then just run the Test the trained model cell. No need to fill out anything.

**Previous_Session**: If you have previously fine-tuned a different Stable Diffusion model that you want to test, then insert the 

**Previous_Session**. Since I’m assuming this is our first time, you can leave this empty.

**Use_Custom_Path**: If you have a model you want to load that’s in some folder in your Google Drive, then check Use_Custom_Path and after you run the cell, you’ll see a field to provide the path to your model.
You can leave Use_localtunnel unchecked. This is how our link will be generated for us to access the Stable Diffusion WebUI. When unchecked, it uses the servers of [Gradio.app](https://gradio.app/) to generate an URL, like you’re seeing in the screenshot above. If it’s checked, then it uses a service called [localtunnel](https://loca.lt/). We have both these options available in case one of them doesn’t work.

When you run the cell, it will take about 5 minutes to launch the User Interface to be ready to use. When it’s done, you’ll see some URLs like https://31767n39-6e5b-46fe.gradio.live when Use_localtunnel is left unchecked, and https://fancy-spies-punch-34-150-175-108.loca.lt when leaving it’s checked.

Click it, and then you can start using Stable Diffusion to generate our images. The user interface will open in a new tab, and you can start generating images right away.



![208640096-747e85dc-aa65-4a8e-bea4-3b7440e1f3f0](https://user-images.githubusercontent.com/121518935/221379373-5051ec77-2861-4e52-8829-0aa80660b607.jpg)

With the use_gradio_server option you will see two URL I usually use the public share link through this server when this setting is unticked it will use local tunnel to connect which will only give one URL.

At this point you're pretty much there you should have your trained model loaded into the USER INTERFACE now it's time to get testing, try just asking it to generate your token at first. Now you can generate your images with your subject.

NOTE: THE LINK TO THE USER INTERFACE MAY BE DIFFERENT FOR EACH SESSION. 

**The USER INTERFACE should look like this:**

<img width="744" alt="Screenshot 2023-03-15 at 7 55 22 AM" src="https://user-images.githubusercontent.com/121518935/225301987-fcb9285d-8aaf-4368-98cd-69ba1a55e439.png">


## 12. CLEAR FREE SPACE ON YOUR GOOGLE DRIVE (OPTIONAL).
When you're finished generating images you can run this cell and delete Sessions you no longer want on your Google Drive to clear space. If you delete your trained model you will have to start over the training again if you want to generate images (or used another trained model).


