# TIPS ON TUNING HYPERPARAMETERS

**Hyperparameters** in this notebook are the values that you can change in the training step (see image below). The default values should work fine (for a training set of 10 images) but if they don't you need to change some of the values before running the training step (This is called **HYPERPARAMETER** TUNING). You need to tune hyperparameters if subject generated in the images don't look like the subject in real life. If you need to tune **Hyperparameters** the main **Hyperparameters** that you need to focus on are:

* **U-Net Training steps** 🤖
* **U-Net Learning rate** 🤖
* **Text encoder Training steps** 🤖
* **Text encoder Learning rate** 🤖

The rest of the Hyperparameters should be okay.

**NOTE: The number of training images used also affect training results.**


<img width="1342" alt="Screenshot 2023-03-15 at 7 51 06 AM" src="https://user-images.githubusercontent.com/121518935/225454606-8f6d287d-b6ad-4b40-9439-a3eb5bebfd4d.png">


**NOTE: THIS GUIDE IS SAFE FOR WORK (SFW). IT CONTAINS NO ADULT CONTENT.**

Step 10 is where you tune hyperparameters before training (if needed). This article serves as a guide to tuning hyperparameters if the default hyperparameter values don't work well.

In experiments to analyze the effect of different settings in ProjectDemiurge (including TraumaCentre). This post presents our findings and some tips to improve your results when fine-tuning the A.I.

Before we start, please be aware that this method should never be used for malicious purposes, to generate harm in any way, or to impersonate people without their knowledge. Models trained with it are still bound by the [CreativeML Open RAIL-M license](https://huggingface.co/spaces/CompVis/stable-diffusion-license) that governs distribution of Stable Diffusion models.

## Overfitting and Underfitting? 🤖
Overfitting and underfitting are two of the biggest reasons why machine learning algorithms and models don't get good results. Understanding why they emerge in the first place and taking action to prevent them may boost your model performance on many levels. Let’s better explore the difference between overfitting and underfitting through a hypothetical example.
Assume two children must take a math exam. Due to time constraints, the first child only learned addition and was unable to learn subtraction, multiplication, or division. The second child had a phenomenal memory but was not very good at math, so instead, he memorized all the problems in the problem book. During the exam, the first child solved only addition-related math problems and was not able to tackle math problems involving the other three basic arithmetic operations. On the other hand, the second child was solely capable of solving problems he memorized from the math problem book and was unable to answer any other questions. In this case, if the math exam questions were from another textbook and included questions related to all kinds of basic arithmetic operations, both children would not manage to pass it.
Machine learning algorithms sometimes demonstrate behavior similar to these two children. There are times when they learn only from a small part of the training dataset (similar to the kid who learned only addition). In such cases, the model is underfitting. In other cases, machine learning models memorize the entire training dataset (like the second child) and perform superbly on known instances but fail on unseen data. In situations like this, the model is overfitting. Overfitting and underfitting are two essential concepts in machine learning and can both lead to poor model performance.

### What is underfitting? 🤖
Underfitting occurs when a model is not able to make accurate predictions based on training data and hence, doesn’t have the capacity to generalize well on new data. Another case of underfitting is when a model is not able to learn enough from training data, making it difficult to capture the dominating trend (the model is unable to create a mapping between the input and the target variable).
Machine learning models with underfitting tend to have poor performance both in training and testing sets (like the child who learned only addition and was not able to solve problems related to other basic arithmetic operations both from his math problem book and during the math exam).


### What is overfitting? 🤖
A model is considered overfitting when it does extremely well on training data but fails to perform on the same level on the validation data (like the child who memorized every math problem in the problem book and would struggle when facing problems from anywhere else). An overfitting model fails to generalize well, as it learns the noise and patterns of the training data to the point where it negatively impacts the performance of the model on new data. If the model is overfitting, even a slight change in the output data will cause the model to change significantly. Models that are overfitting usually have low bias and high variance.

### **TL;DR: Recommended Settings**

* TraumaCentre tends to overfit quickly. To get good-quality images, we must find a 'sweet spot' between the number of training steps and the learning rate. We recommend using a low learning rate and progressively increasing the number of steps until the results are satisfactory.

* TraumaCentre needs more training steps for faces. In our experiments, 800-1200 steps worked well when using a batch size of 2 and LR of 1e-6.

* Prior preservation is important to avoid overfitting when training on faces. For other subjects, it doesn't seem to make a huge difference.

* If you see that the generated images are noisy or the quality is degraded, it likely means overfitting. First, try the steps above to avoid it. If the generated images are still noisy, use the DDIM scheduler or run more inference steps (~100 worked well in our experiments).

* Training the text encoder in addition to the UNet has a big impact on quality. Our best results were obtained using a combination of text encoder fine-tuning, low LR, and a suitable number of steps. However, fine-tuning the text encoder requires more memory, so a GPU with at least 24 GB of RAM is ideal. Using techniques like 8-bit Adam, fp16 training or gradient accumulation, it is possible to train on 16 GB GPUs like the ones provided by Google Colab or Kaggle.

* Fine-tuning with or without EMA produced similar results.

* Class images are **Regularization** images for **prior-preservation loss** to prevent overfitting. 

* **Prior preservation loss** proved as a weak method for **regularizing** the model, **CONCEPT IMAGES** are implemented to replace class images, and they act as heavy **regularization**. They force the text encoder to widen its range of diversity after getting narrowed by the instance images. Concept images are like class images but during training they are treated as instance images without including the identifier and trained only to the text encoder to help with diversity and variety. The filename doesn’t matter for concept images or the resolution. All that matters is the content of the image.


**Learning Rate Impact**

TraumaCentre overfits very quickly. To get good results, tune the learning rate and the number of training steps in a way that makes sense for your dataset. In our experiments (detailed below), we fine-tuned on four different datasets with high and low learning rates. In all cases, we got better results with a low learning rate.


## Experiments Settings

All experiments were conducted with the AdamW optimizer on 2x 40GB A100s. We used the same seed and kept all hyperparameters equal across runs, except LR, number of training steps and the use of prior preservation.

For the first 3 examples (various objects), we fine-tuned the model with a batch size of 4 (2 per GPU) for 400 steps. We used a high learning rate of 5e-6 and a low learning rate of 2e-6. No prior preservation was used.

The last experiment attempts to add a human subject to the model. We used prior preservation with a batch size of 2 (1 per GPU), 800 and 1200 steps in this case. We used a high learning rate of 5e-6 and a low learning rate of 2e-6.

Note that you can use 8-bit Adam, fp16 training or gradient accumulation to reduce memory requirements and run similar experiments on GPUs with 16 GB of memory.

## Cat Toy
High Learning Rate (5e-6)

![1_cattoy_hlr](https://user-images.githubusercontent.com/121518935/221382076-aef8283f-58a2-48a4-88f2-53a3a78d630a.jpg)

## Low Learning Rate (2e-6)

![2_cattoy_llr](https://user-images.githubusercontent.com/121518935/221382101-b93642d5-21aa-4648-b596-9056111ee5cf.jpg)


## Pighead

High Learning Rate (5e-6). Note that the color artifacts are noise remnants – running more inference steps could help resolve some of those details.

![3_pighead_hlr](https://user-images.githubusercontent.com/121518935/221382153-84bdb37d-6222-40d5-ab05-1e679fcb47ee.jpg)

Low Learning Rate (2e-6)

![4_pighead_llr](https://user-images.githubusercontent.com/121518935/221382176-6da725c3-d1dd-48ac-8f7e-838109e6c450.jpg)

# Mr. Potato Head

High Learning Rate (5e-6). Note that the color artifacts are noise remnants – running more inference steps could help resolve some of those details.

![5_potato_hlr](https://user-images.githubusercontent.com/121518935/221388373-6c958c86-3612-4c49-99f6-fcd1a728818d.jpg)

Low Learning Rate (2e-6)

![6_potato_llr](https://user-images.githubusercontent.com/121518935/221388387-236c8998-11e3-43ea-a37f-7c44f66c1aa9.jpg)


## Human Face

We tried to incorporate the Kramer character from Seinfeld into Stable Diffusion. As previously mentioned, we trained for more steps with a smaller batch size. Even so, the results were not stellar. For the sake of brevity, we have omitted these sample images and defer the reader to the next sections, where face training became the focus of our efforts.

## Summary of Initial Results

To get good results using **TraumaCentre**, it's important to tune the learning rate and training steps for your dataset.

High learning rates and too many training steps will lead to overfitting. The model will mostly generate images from your training data, no matter what prompt is used.
Low learning rates and too few steps will lead to underfitting: the model will not be able to generate the concept we were trying to incorporate.
Faces are harder to train. In our experiments, a learning rate of 2e-6 with 400 training steps works well for objects but faces required 1e-6 (or 2e-6) with ~1200 steps.

Image quality degrades a lot if the model overfits, and this happens if:

* The learning rate is too high.
* We run too many training steps.
* In the case of faces, when no prior preservation is used, as shown in the next section.

## Using Prior Preservation when training Faces

Prior preservation is a technique that uses additional images of the same class we are trying to train as part of the fine-tuning process. For example, if we try to incorporate a new person into the model, the class we'd want to preserve could be person. Prior preservation tries to reduce overfitting by using photos of the new person combined with photos of other people. The nice thing is that we can generate those additional class images using the Stable Diffusion model itself! The training script takes care of that automatically if you want, but you can also provide a folder with your own prior preservation images.

**Prior preservation, 1200 steps, lr=2e-6.**

![7_faces_with_prior](https://user-images.githubusercontent.com/121518935/221382255-ccecc512-c2ec-490f-99c6-04f6cb282db8.jpg)


**No prior preservation, 1200 steps, lr=2e-6.**

![8_faces_no_prior](https://user-images.githubusercontent.com/121518935/221382283-7db22b91-e6ca-419b-8ac3-cb624dad4d33.jpg)

## Fine-tuning the Text Encoder

The original research paper describes a method to fine-tune the UNet component of the model but keeps the text encoder frozen. However, we observed that fine-tuning the encoder produces better results. We experimented with this approach after seeing it used in other implementations, and the results are striking!

**Frozen text encoder**

![f_froxen_encoder](https://user-images.githubusercontent.com/121518935/221388184-b9c2b2dc-b4bc-49d2-81ae-3d745bdae9a3.jpg)


**Fine-tuned text encoder**

![g_unfrozen_encoder](https://user-images.githubusercontent.com/121518935/221388201-a4e829dc-389d-4de5-b3ec-cd855dfbb01f.jpg)

Fine-tuning the text encoder produces the best results, especially with faces. It generates more realistic images, it's less prone to overfitting and it also achieves better prompt interpretability, being able to handle more complex prompts.

