---
description: >-
  In Floyo, every connection between nodes has a color. These colors tell you
  what kind of data is flowing through the workflow. Learn the colors and you
  can instantly read a workflow.
---

# Connections & color coding

## Common color codes

* <mark style="background-color:yellow;">Yellow - CLIP</mark>\
  Converts your text into "AI language" that the model can understand.
* <mark style="background-color:red;">Red - VAE</mark>\
  Acts like a portal between the AI world and the visible image. Needed to decode or encode between pixels and latent space.
* <mark style="background-color:blue;">Blue - RGB Image</mark>\
  Standard images in pixel space. What you see when you export or preview.
* <mark style="background-color:$danger;">Pink - Latent Space</mark>\
  Images in their compressed "AI-native" form. This is where the magic happens.
* <mark style="background-color:orange;">Orange - Conditioning</mark>\
  Control data like pose, depth maps, or segmentation. Used to guide generation without changing your prompt.
* <mark style="background-color:green;">Green - String</mark>\
  Basic text inputs like filenames, folder paths, or simple values.
* <mark style="background-color:purple;">Purple - AI Model</mark>\
  Your actual model file - diffusion models, checkpoints, LoRAs, or other trained weights.
* <mark style="background-color:blue;">Teal - ControlNets</mark>\
  Used specifically for sending ControlNet data through your workflow.\
  Each color gives you a clue about what's happening in your workflow.



## Connection flow

Every node has inputs on the left and outputs on the right.\


* Inputs (left side): These are the values or data that gets sent into the node. You connect something into these.
* Outputs (right side): These are the results the node produces. You connect these out to other nodes.\


Think of it like a river, data flows from left to right through the connected strings. If a node isn’t doing anything, check if something’s missing on its left input side. \
\
Each connection must match the data type, which is where colour coding helps. Blue goes into blue, yellow into yellow, and so on.\
\
You don’t have to memorize anything, once you get used to reading colours from left to right, the whole system becomes second nature.\
\
