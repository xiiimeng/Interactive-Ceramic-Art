# Interactive Ceramic Art by Ximeng: 
Bringing Ancient Chinese Life to Museums with AI through LoRA Model Training in Stable Diffusion
![1](Image/1.png)
## Motivation
There are some problems during using stable diffusion to generate images. For example many generated images exhibit issues like random stamps, blurred text, poor quality, and inconsistent styles. Additionally, it is challenging to generate images of ceramics with plants inside as historical artifacts in museums are often displayed empty.

![problems](Image/problems.png)


## Concept
This project aims to create an interactive experience in museums where visitors can draw on empty ceramics, generating images of these ceramics adorned with plants using AI technology. By training a LoRA model within the Stable Diffusion framework, I enhance the quality and consistency of these generated images, reflecting the historical use of ceramics. This interactive exhibit not only educates visitors about the practical and aesthetic roles of ceramics in ancient Chinese life but also fosters an appreciation for the cultural and artistic sensibilities of the past. Through this project, I bridge the gap between historical artifacts and modern audiences, encouraging a deeper connection with the traditions and lifestyles of the ancients.

## Experiment Timeline
![timeline](Image/timeline.png)
- ①　DeepDream+StyleTransfer: The output is interesting, but the quality of image is quite low.
- ②　Stable Diffusion: The quality of the images generated varies greatly.
- ③　Stable Diffusion: In order to control the stability of the generated images, the focus was on generating ceramic pots containing plants.
- ④　Stable Diffusion: Text to image using own LoRA model
- ⑤　Stable Diffusion: Image to image using own LoRA model 

### 00_StableDiffusion_local
There are some problems while running locally. For example, there will be random stamps, blurred text, poor quality, and inconsistent styles while generating Chinese-style paintings. So, training my own Lora model can solve this problem, so I use webUI to train it more easily.

### 01_Dataset_Maker
- Link to Guide: [https://civitai.com/models/22530](https://civitai.com/models/22530)
- Link to Create LoRA model: [https://www.youtube.com/watch?v=Un9SHPVAAbE](https://www.youtube.com/watch?v=Un9SHPVAAbE)

Clear the dataset

![Example](Image/dataset.png)

To ensure the accuracy of the results, regulate the pictures to the same size and remove the pictures that are distracting.

- Running the notebook in colab: [https://colab.research.google.com/drive/153V0rMZt4BXTzuSMgcCt2w2uGoDw65j_#scrollTo=cBa7KdewQ4BU](https://colab.research.google.com/drive/153V0rMZt4BXTzuSMgcCt2w2uGoDw65j_#scrollTo=cBa7KdewQ4BU)

### 02_Lora_trainer
- Running the notebook in colab: [https://colab.research.google.com/drive/1_fAO6vDdp2jR1-hGZM8kYXoONeV5keh6#scrollTo=OglZzI_ujZq-](https://colab.research.google.com/drive/1_fAO6vDdp2jR1-hGZM8kYXoONeV5keh6#scrollTo=OglZzI_ujZq-)

Download your `project_name.safetensors` in the output document and put your LoRA model in the direction: `stable-diffusion-webui/models/Lora/project_name.safetensors`.

### 03_stable-diffusion-webui
Running `webui.sh` in the `03_stable-diffusion-webui` document, the website will pop up.

**Output: Image to Image**
**Recommend Parameter**
- Prompt: `<lora:PottedPlant_withBird_NoBackground-05:1> a potted plant flower bird a bonsai tree`
- Sampler: `DPM++ 2M`
- Step: `20`
- Size: `400 * 600`
![output](Image/output.png)
- Bits Per Pixel: `32`
- Color: `Truecolour with alpha`
- Dimensions: `1942 x 748`
- Interlaced: `Yes`

### 04_shap_e
I try to use image to 3D, but the result is not good enough.
<div style="display: flex; justify-content: space-between;">
    <img src="Output/Image-to-3d/1.png" alt="Image 1" style="width: 200px; height: 260px; object-fit: cover;"/>
    <img src="Output/Image-to-3d/1.gif" alt="Image 2" style="width: 200px; height: 260px; object-fit: cover;"/>
    <img src="Output/Image-to-3d/2.png" alt="Image 1" style="width: 200px; height: 260px; object-fit: cover;"/>
    <img src="Output/Image-to-3d/2.gif" alt="Image 2" style="width: 200px; height: 260px; object-fit: cover;"/>
</div>

 ## Museum
 ![museum](Image/museum.png)
 In the museum, visitors can draw plants on an interactive installation, which generates paintings of potted plants. Additionally, with the help of holographic projection, the generated plants can be projected onto the artifacts.
Through this project, I aim to bridge the gap between historical artifacts and modern audiences, encouraging a deeper connection with the traditions and lifestyles of the ancients.

 ## Introduction Video
https://drive.google.com/file/d/1-aLT1UM2Dz7DlStVa4NtQGdI7lIeMVA1/view?usp=sharing