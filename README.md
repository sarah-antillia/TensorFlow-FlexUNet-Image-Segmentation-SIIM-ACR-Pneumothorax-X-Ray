<h2>TensorFlow-FlexUNet-Image-Segmentation-SIIM-ACR-Pneumothorax-X-Ray (2026/12/05)</h2>
Sarah T. Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Mediastinal Lymph Node CT Subset</b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and a 512x512-pixel PNG 
 <a href="https://drive.google.com/file/d/1m5BBcu_CucrFqD3OH1F2aofcn756O67F/view?usp=sharing">SIIM-ACR-Pneumothorax-X-Ray-ImageMask-Dataset.zip</a>
 which was derived by us from the Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/srimanthdhondy/siim-acr-pneumothorax">
SIIM-ACR-Pneumothorax
</a> by Srimanth Dhondy.
<br><br>
<hr>
<b>Actual Image Segmentation for SIIM-ACR-Pneumothorax-X-Ray Images of 512x512 pixels</b><br>
As shown below, the inferred masks resemble the ground-truth masks except for the first case. <br>
<br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/10436.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/10436.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/10436.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/10293.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/10293.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/10293.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/11564.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/11564.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/11564.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1. Dataset Citation</h3>
The dataset used here was derived from the following Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/srimanthdhondy/siim-acr-pneumothorax">
SIIM-ACR-Pneumothorax
</a> by Srimanth Dhondy.
<br><br>
The following explanation was taken the website above.
<br><br>
<b>About Dataset</b><br>
<b>
Dataset characteristics [Important information about the dataset]:</b>
<br>
Total number of images (chest X-rays) : 2669 <br>
Total number of masks (lung segmentation masks) : 2669 <br>
Number of images (chest X-rays) in training split : 2379 <br>
Number of masks (lung segmentation masks) in training split : 2379 <br>
Number of images (chest X-rays) in testing split : 290 <br>
Number of masks (lung segmentation masks) in testing split : 290 <br>
Image characteristics (chest X-ray image characteristics):<br>
- 1. Image Size : 1024 * 1024 <br>
- 2. Number of channels : 3 <br>
- 3. Image mode : RGB <br>
Mask characteristics (lung segmentation mask characteristics):<br>
- 1. Image Size : 1024 * 1024 <br>
- 2. Number of channels : 1 <br>
- 3. Image mode : Grayscale <br>
Total dataset size : 1.38 GB<br>
This dataset was taken from
<a href="https://www.kaggle.com/datasets/vbookshelf/pneumothorax-chest-xray-images-and-masks">
 https://www.kaggle.com/datasets/vbookshelf/pneumothorax-chest-xray-images-and-masks.
</a>
 As mentioned in the given link this is the Stage 1 training data.
<br><br>
<b>
This dataset is modified version of the above mentioned dataset. 
The modifications done to the dataset are as follows.
</b>
<br><br>
Modification 1 :This dataset only contains valid image mask pairs i.e., the original dataset contains approximately ~10k image mask pairs. But there a masks that are empty(all the pixel values are "zero" OR the mask is not containing foreground). Such image mask pairs have been removed from the dataset.
<br><br>
Modification 2 : The images (chest X-ray images) were originally in grayscale, but in here the images (chest X-ray images are in RGB.
<br><br>
<b>License</b><br>
Other (specified in description)
<br>
<br>
<h3>
2. SIIM-ACR-Pneumothorax-X-Ray ImageMask Dataset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this SIIM-ACR-Pneumothorax-X-Ray Segmentation model,
 please download  <a href="https://drive.google.com/file/d/1m5BBcu_CucrFqD3OH1F2aofcn756O67F/view?usp=sharing">
SIIM-ACR-Pneumothorax-X-Ray-ImageMask-Dataset.zip</a>. <br>
Expand the downloaded, and put it in dataset folder.
<br>
<pre>
./dataset
└─SIIM-ACR-Pneumothorax-X-Ray
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>SIIM-ACR-Pneumothorax-X-Ray Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/SIIM-ACR-Pneumothorax-X-Ray_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images in the training and valid datasets is large enough to use for the
 training set of our segmentation model.
<br><br>
The folder structure the original dataset is as follows.<br><br>
<pre>
./Ssiim-acr-pneumothorax-NEW
    ├─testing
    │   ├─input
    │   └─output
    │
    └─training
        ├─input
        └─output
</pre>
<b>Step 1</b><br>
We generated a downscaled 512x512-pixel renamed SIIM-ACR-Pneumothorax-X-Ray ImageMask Dataset from 
the 1024x1024-pixel image files in <b>input</b> folders and mask files in <b>output</b> folders.
<br><br>
<b>Step 2</b><br>
We generated the first FlexUNet model trained by the downscaled ImageMask Dataset. 
<br><br>
<b>Step 3</b><br>
We generated the first pseudo masks corresponding to the downscaled images by
applying a segmentation method of the first FlexUNet model obtained at Step 2.
<br><br>
<b>Step 4</b><br>
We regenerated new SIIM-ACR-Pneumothorax-X-Ray ImageMask Dataset
from the pseudo masks and the downscaled images.<br>
<br>
We iteratively repeated Step 2 to Step 4 two times to generate our own ImageMask Dataset.
<br><br>
<h3>2.3 Train Sample Images and Masks</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorFlowFlexUNet Model
</h3>
 We trained the SIIM-ACR-Pneumothorax-X-Ray TensorFlowFlexUNet model using the following
<a href="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
; You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 512
image_height   = 512
image_channels = 3
num_classes    = 2
base_filters   = 16
base_kernels   = (11,11)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_focal_dice_loss" and <a href="./src/dice_coef_multiclass.py">"dice_coef_hybrid"</a>.<br>
<pre>
[model]
loss           = "categorical_focal_dice_loss"
metrics        = ["dice_coef_hybrid"]
hybrid_alpha   = 1.6
hybrid_beta    = 0.4
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled the learning_rate_reducer callback and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified RGB color map dict for SIIM-ACR-Pneumothorax-X-Ray 2 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
; SIIM-ACR-Pneumothorax-X-Ray RGB color map dict for 1+1 classes.
;      Background: black,  Pneumothorax: white
rgb_map = {(0,0,0):0,(255,255,255):1,}
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br> 

As shown below, early in the model training, the predicted masks from our FlexUNet segmentation model showed 
discouraging results.
 However, as training progressed through the epochs, the predictions gradually improved. 
 <br> 
<br>
<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 16,17,18)</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 33,34,35)</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was stopped at epoch 35 by EarlyStoppingCallback.<br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/train_console_output_at_epoch35.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray</b> folder,
and run the following bat file to evaluate the TensorFlowUNet model for SIIM-ACR-Pneumothorax-X-Ray.<br>
<pre>
>./2.evaluate.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/evaluate_console_output_at_epoch35.png" width="1024" height="auto">
<br><br>Image-Segmentation-SIIM-ACR-Pneumothorax-X-Ray

<a href="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_focal_dice_loss) on this SIIM-ACR-Pneumothorax-X-Ray/test was low, but dice_coef_hybrid 
was not so high, as shown below.
<br>
<pre>
categorical_focal_dice_loss,0.0177
dice_coef_hybrid,0.9117
</pre>
<br>
<h3>
5. Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray</b> folder
and run the following bat file to infer segmentation regions for images using the trained TensorFlowUNet model for SIIM-ACR-Pneumothorax-X-Ray.<br>
<pre>
>./3.infer.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for SIIM-ACR-Pneumothorax-X-Ray Images of 512x512 pixels</b><br>
As shown below, the inferred masks look similar to the ground truth masks 
except for the fourth and fifth cases.<br>
<br>
<table>
<tr>
<th width="320" height="auto">Image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/10170.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/10170.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/10170.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/10532.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/10532.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/10532.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/11163.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/11163.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/11163.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/11339.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/11339.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/11339.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/11712.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/11712.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/11712.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/images/12168.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test/masks/12168.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/SIIM-ACR-Pneumothorax-X-Ray/mini_test_output/12168.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. Automated pneumothorax segmentation and quantification algorithm based on deep learning</b><br>
Wannipa Sae-Lim, Wiphada Wettayaprasit, Ruedeekorn Suwannanon, Siripong Cheewatanakornkul, Pattara Aiyarak<br>
<a href="https://www.sciencedirect.com/science/article/pii/S2667305324000589">
https://www.sciencedirect.com/science/article/pii/S2667305324000589
</a>
<br><br>
<b>2. Automated Pneumothorax Segmentation with a Spatial Prior Contrast Adapter</b><br>
Yiming Jia and Essam A. Rashed<br>
<a href="https://www.mdpi.com/2076-3417/15/12/6598">
https://www.mdpi.com/2076-3417/15/12/6598
</a>
<br><br>
<b>3. Pneumothorax Segmentation: Deep Learning Image Segmentation to predict Pneumothorax</b><br>
Karan Jakhar, Avneet Kaur, Dr Meenu Gupta<br>
<a href="https://arxiv.org/pdf/1912.07329">
https://arxiv.org/pdf/1912.07329</a>
<br><br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br><br>
