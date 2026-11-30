# Image Captioning with BLIP with Flickr8k dataset

This project compares four BLIP models using 1000 images from the Flickr8k dataset test split. Each row contains the image and five human-written captions.

## Dataset

Flickr8k: https://huggingface.co/datasets/jxie/flickr8k

For the partial fine-tuning I used 1000 images from the training split and one human caption (the caption_0 of each image), also I trained the model for 15 epochs and 1 epoch for comparison. For evaluation all the five references were used.

## Models

- Salesforce/blip-image-captioning-base: https://huggingface.co/Salesforce/blip-image-captioning-base

- My fine-tuned BLIP Base model, trained for fifteen epochs, text decoder updated (Visual encoder frozen)
  
- My fine-tuned BLIP Base model, trained for one epoch, text decoder updated (Visual encoder frozen)

- omarsabri8756/blip-merged-lora-flickr-30k: https://huggingface.co/omarsabri8756/blip-merged-lora-flickr-30k

## How to run

1. Open BLIP.ipynb in Google Colab.
2. Select a GPU runtime. T4 GPU was used
3. Run the cells in order, starting with the dependency installation cell.

*The code is intended to use the weights and configurations directly from my drive folder, so
no retraining is required. However, if you would like to change the training part and save it into your own google drive folder, then you can enable the commented Google Drive setup, disable the gdown cell, set 'model_folder' to a folder in your own drive, and run the training code. A new folder path is required to start the training, because the code loads the model if the folder already exists.

Finally, the one-epoch model's score where recorded from a previous evaluation and were manually added in this Jupyter notebook. If you want to access my fine-tuned BLIP Base model trained for one epoch, be sure to change the model_folder to 'Path("/content/model-blip")', update the automatically calculated row label in the comparison table and use the following url for the 'folder_url': https://drive.google.com/drive/folders/1cz-JQ8_wxMI--w6gZW62lPnSoifc_E0j?usp=drive_link
