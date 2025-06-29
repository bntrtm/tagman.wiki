 # Wiki

Click [here](https://github.com/bntrtm/lora-tag-manager/wiki/Tag-Management) to read up on how to use the Manager.

 ## What Lora Tag Manager Is (and, What It Isn't)

Lora Tag Manager is **not** an AI image generation model, nor llm, nor a LoRA model itself. It is a tool designed for dataset preparation _toward_ such ends.

The tag manager is, at the end of the day, a glorified text editor. In the most practical terms, it merely associates PNG images with text files (TXT) and equips users with the ability to edit those text files within a Graphical User Interface (GUI) while seeing the image on display. User entry is merely constrained to a long list of words and/or phrases separated by commas; words and phrases that users can then easily reference again to re-implement into other TXT entries ("Captions") loaded by the manager.

This allows the application to be a very useful tool for those who are looking for an efficient way to prepare datasets for Low Rank Adapation (LoRA) training, wherein particular descriptions of existing images within that dataset are imperative.

I built this tool when I became interested in doing a modicum of LoRA training for an AI image generation model. I wanted it to be able to better upscale old sprites from a long-running franchise of video games, but in order for it to do that, I needed it to be trained on more current and higher-resolution sprites consistent with the style that I wanted retained by that upscaling process. I had no interest in repeating tag entries for many TXT files in the dataset, and also needed to start my first personal software project for a [boot.dev](https://www.boot.dev/) assignment, so that is how this project was born.