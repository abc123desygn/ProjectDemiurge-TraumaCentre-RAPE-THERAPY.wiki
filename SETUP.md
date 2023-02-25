**Welcome to the ProjectDemiurge-TraumaCentre-RAPE-THERAPY wiki!**

The document you are reading is not a static web page, but an interactive environment called a Colab notebook that lets you write and execute code.

The requirements to run this SOFTWARE are quite high so we will be using Colaboratory. Colab notebooks execute code on Google's cloud servers, meaning you can leverage the power of Google hardware, including GPUs and TPUs, regardless of the power of your machine. All you need is a browser. You can also use this notebook to set up TRAUMA CENTRE locally instead of on the cloud. 

NOTE: FOR THIS WIKI THE SUBJECT USED TO TRAIN THE A.I WILL BE SHREK.

### STEPS TO USING TRAUMA CENTER:

1. OPEN NOTEBOOK AND CONNECT TO THE RUNTIME.

2. RUN THE FIRST CELL (MOUNT GOOGLE DRIVE). You will be asked to sign in with your Google account. YOUR GOOGLE DRIVE WILL BE USED TO STORE THE IMAGES YOU UPLOAD AS WELL AS THE FILE THAT WILL BE USED TO GENERATE IMAGES OF THE SUBJECT. AFTER TRAINING THE A.I ON A SUBJECT YOU CAN SAVE THIS FILE TO DO FURTHER TRAINING OR TO GENERATE MORE IMAGES. TO LOAD A PREVIOUS SESSION ENTER THE SESSION NAME IN THE CREATE/LOAD SESSION CELL.

![208588423-5b0957c7-bbb6-4e9d-9148-0ee75ecc2225](https://user-images.githubusercontent.com/121518935/221379607-e81ba57f-6606-4571-95e9-cc8890f7df46.jpg)

After signing in you will be returned to the notebook where we can start running our next cells.

3. (run the cell) INSTALL DEPENDENCIES: After gdrive mounting you will run the Dependencies cell

4. (run the cell) INSTALL DEPENDENCIES 2.


5. Time to create a session, the session name (**Session_Name**) can be anything you want as you only use it to load previously trained models to retrain/use I usually just name it the same as my instance token. If you use **Session_Name** leave **Session_Link_optional** blank and vice versa. Use **Session_Link_optional** only if you want to use a Session stored on a Google Drive that isn't the Google Drive connected to the runtime in **step 1**.


![208593518-538167d1-6072-4acd-9b98-cc697a83d59a](https://user-images.githubusercontent.com/121518935/221379815-6d1edbee-8e36-4dff-be12-fc49bef47af9.jpg)



6. Now this part is very important for training we need instance_images these are the images of the subject/style you wish to train. This notebook includes smartcrop but if it doesn't work I highly recommended cropping your images down to 512x512 this size for training to avoid any unexpected results, an easy method of doing this is using a website like https://www.birme.net/

once your images are resized you will need to rename them all to the same unique identifier this will be how you call upon your style/subject in stable diffusion after the training , an easy way to rename all your files on Windows is to select all the ones you need to rename then hit F2 and rename to whatever you want the token to be this should rename all files to token (1) token (2) and so on. For me I will be using shrk for shrek. It is best to use a word that isn't a real word for the identifier. All images should be the in same format (e.g .jpg, .jpeg, .png etc). Use a variety of different images preferably in  a variety of different lighting situations (mostly close ups (face/shoulders), then some mid shots, few full body shots).

![208595856-2e806936-92e8-4781-ad4b-52aac1fe2ec8](https://user-images.githubusercontent.com/121518935/221380551-34a0c7d5-4295-485e-a1b1-30ec5ae2a211.jpg)


Now we should be ready to upload our instance images to do so just hit play on the instance images cell and at the bottom you should see options to upload or cancel the upload.

![208600246-d41a0247-8ee8-40ba-bbbb-11ec2eada612](https://user-images.githubusercontent.com/121518935/221379305-338c7e29-f827-4351-b7d5-890545d72d65.jpg)

Once completed your next option is to upload concept images these images will be used as heavy regularisation and should be similar to what you are training on to help the model create images of your trained subject in many different poses or backgrounds that aren't in the instance images essentially helping to not overfit your model.


7. ### LET THE TRAINING BEGIN

**IN THIS STEP YOU NEED TO TUNE HYPERPARAMETERS. SEE THE CRASH COURSE (TUTORIAL) ON TUNING HYPERPARAMETERS FOR MORE DETAILS.**

This is where the magic happens first off I recommend just reading through what Ben has written for the explanation of each section.

Starting at the Unet I usually set this low to start with maybe 1000-1500 it's quite hard to overtrain the unet so starting low is good you can always come back and retrain it more for your desired result.

The text_encoder is really finicky and can be frustrating to mess around with if you overtrain on your first run you'll have to retrain the model all together Ben's 350 default is a really good starting point (for a style maybe try starting at 150 and test the model to see if it needs a little more training)

The concept_text_encoder is a recent addition to the notebook again read Ben's brief explanation about it and just test from there if you have any findings to share start a discussion thread :)

Once all your settings are in hit the play button and wait for the training to complete.

![208623229-bd67891c-b830-4eff-8eab-6b42f0223083](https://user-images.githubusercontent.com/121518935/221379340-f9845595-d709-4680-a7f9-0c1ab48d86f5.jpg)

Once completed it will convert into a ckpt that can be found in your gdrive under fast-dreambooth/Sessions/shrk but we don't need to go there.

In the next cell "Test the trained model" you have the option to load a previous session by naming it or load a custom ckpt from a gdrive directory but if you just finished a training session it will default load that newly trained model so no need to mess with those settings.

![208640096-747e85dc-aa65-4a8e-bea4-3b7440e1f3f0](https://user-images.githubusercontent.com/121518935/221379373-5051ec77-2861-4e52-8829-0aa80660b607.jpg)

With the use_gradio_server option you will see two URL I usually use the public share link through this server when this setting is unticked it will use local tunnel to connect which will only give one URL.

At this point you're pretty much there you should have your trained model loaded into the USER INTERFACE now it's time to get testing, try just asking it to generate your token at first. Now you can generate your images with your subject.

NOTE: THE LINK TO THE USER INTERFACE MAY BE DIFFERENT FOR EACH SESSION. 

