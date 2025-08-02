## Dependencies
This code requires the following:
* Python 3.7 or greater
* PyTorch 1.8 or greater

## Environment installation 
```bash
conda create -n mcr python=3.8
pip install -r requirements.txt
```
## Prepare dataset
Create a folder `data/CIN_data/`.

Download the CIN annotations from [here](https://drive.google.com/drive/folders/1RId8PI3KKMKVPE4vuCBFU1ugZI_wfe7m?usp=sharing). This will create a folder `cin_annotations` inside the `datasets` folder.

Download the Localized narrative caption vocabulary `flk30k_LN.json` [json file](https://drive.google.com/file/d/1D_E6tnqBeYlnBfD_rHGEAHyD1Bj7VXt5/view?usp=sharing) to `datasets/`.  

Download the Localized narrative captions `flk30k_LN_label.h5` [hdf5 file](https://drive.google.com/file/d/1pBVPpgMTAerQY5Sq_JMrUOGJMhaYPbG0/view?usp=sharing) to `datasets/`.

Download [train_features_compress.hdf5](https://drive.google.com/file/d/1ABnF0SZMf6pOAC89LJXbXZLMW1X86O96/view?usp=sharing)(6GB), [val features_compress.hdf5](https://drive.google.com/file/d/1iK-yz6PHwRuAciRW1vGkg9Bkj-aBE8yJ/view?usp=sharing), and [test features_compress.hdf5](https://drive.google.com/file/d/1pjntkbr20l2MiUBVQLVV6rQNWpXQymFs/view?usp=sharing) to `datasets/faster_rcnn_image_features`.


Download [train_detection_dict.json](https://drive.google.com/file/d/1_S-zyKF7F8SIEht6V66Sqbsz9TBqzY-P/view?usp=sharing), [val_detection_dict.json](https://drive.google.com/file/d/1KmyG0mghwydkb7pEwxDjItwZvNi_DRA4/view?usp=sharing), and [test_detection_dict.json](https://drive.google.com/file/d/1-r4u45EyxY7uaIk6VxCZxCiBxaOlaTC2/view?usp=sharing) to `datasets/faster_rcnn_image_features`.

Download [train_imgid2idx.pkl](https://drive.google.com/file/d/1n9AobA8u6hk_MSs7o3bl-IImsE45A1kV/view?usp=sharing), [val_imgid2idx.pkl](https://drive.google.com/file/d/1A3vXqIfbOj837WS7AUih50rSPmTqZwrn/view?usp=sharing), and [test_imgid2idx.pkl](https://drive.google.com/file/d/1ziEExW2XB_Ru6ctLI8KLHOQOjBFUVfMl/view?usp=sharing)  to `datasets/faster_rcnn_image_features`.

(Optional) Download the processed mouse traces `flk30k_LN_trace_box` for the flickr30k localized narrative captions from [here](https://drive.google.com/file/d/17m7Y9TV1K3erMPJGbIIGSF1SBuc2OBbn/view?usp=sharing) 

## Generate textual triplet 
```bash
cd triplets_generate
python run.py
```
You should install gentopia to run the generation. For more details, please refer to [here](https://github.com/Show-han/Zeroshot_REC)


The followings are some error you may meet when running this code:
Error 1:
OpenAI API error: "You tried to access openai.ChatCompletion, but this is no longer supported in openai>=1.0.0"
Solution: Gentopia currently supports only versions of OpenAI below 1.0.0.

Error 2:
Error: Windows is not supported yet in the migration CLI
Solution: Install WSL (Windows Subsystem for Linux). Refer to: [here](https://github.com/openai/openai-python/discussions/742)

Error 3:
Error: pexpect.spawn and pexpect.run() are only available on POSIX, not on Windows
Solution: In the code, replace pexpect with wexpect.

## Inference
```bash
python eval/main.py --input_file your narration path --triplets_file your textual triplet path --clip_model ViT-B/32 --enable_lora --lora_path pre_trained model path --workers 1 --batch-size 1 --output_file your output path --chain_save_dir coreference chains save path --device 0
```
## Evaluation
```bash
python eval/evaluator.py
```
## Acknowledgements
Part of code is adapted from [Semi-MCR](https://github.com/VICO-UoE/CIN-SSL) and [VR-CLIP](https://github.com/Show-han/Zeroshot_REC)
