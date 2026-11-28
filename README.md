# Image Captioning with BLIP with Flickr8k dataset

This project compares three BLIP models using 1000 images from the Flickr8k dataset test split. Each row contains the image url and five human-written captions.

## Dataset

Flickr8k: https://huggingface.co/datasets/jxie/flickr8k

For the partial fine-tuning I used 1000 images form the training split and one human caption (the caption_0 of each image). For evaluation all the five references were used.

## Models

- Salesforce/blip-image-captioning-base: https://huggingface.co/Salesforce/blip-image-captioning-base

- My fine-tuned BLIP Base model, trained for one epoch, text encoder updated (Visual encoder frozen)

- omarsabri8756/blip-merged-lora-flickr-30k: https://huggingface.co/omarsabri8756/blip-merged-lora-flickr-30k

## How to run

1. Open BLIP.ipynb in Google Colab.
2. Select a GPU runtime. T4 GPU was used
3. Run the cells in order, starting with the dependency installation cell.

*The code is intended to use the weights and configurations directly from my drive folder, so
no retraining is required. However, if you would like to change the training part and save it into your own google drive folder, then you can enable the commented Google Drive setup, set 'model_folder' to a folder in your own drive, and run the training code. A new folder path is required to start the training, because the code loads the model if the folder already exists.
