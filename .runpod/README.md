![LTX 2.5 for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfyui-ltx-video/develop/docs/banner.png)

**A filmmaking studio for Lightricks' LTX 2.5.** Turn photos, text or audio into video with sound, extend shots, change camera angles and relight scenes, all in ComfyUI. Everything installs itself: no terminal, no downloads by hand.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This Hub listing sets it up for you. You pay while it runs, so **Terminate** it when you're done.

## Before you start (one time, 5 minutes)

1. Sign up at [huggingface.co](https://huggingface.co/join) and accept the terms on **each** of these pages (they're approved separately):
   [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5), [Gemma 4](https://huggingface.co/Comfy-Org/gemma-4), [Ingredients IC-LoRA](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Ingredients).
2. Create a **Read** token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
3. In Runpod open **Settings → Secrets**, add a secret named exactly **`HUGGINGFACE_TOKEN`** and paste the token.

## Start in 4 steps

1. Click **Deploy**, pick the **Pod** option, choose an **A100 80 GB** and keep the **200 GB** disk (150 GB minimum).
2. Open the Pod's **Logs**. The first start downloads about **43 GB** of models. Don't stop the Pod while it downloads.
3. Wait until the logs say ComfyUI is ready.
4. Click **Connect → HTTP 8000 (ComfyUI)**. Image to Video opens first.

## Make your first video

| Workflow | You give it |
|---|---|
| **01 Image to Video** ⭐ | a photo and a prompt |
| **02 Text to Video** ⭐ | a prompt |
| 03 First / Last Frame | a start image and an end image |
| 04 Audio to Video · 05 Text to Audio | your soundtrack, or a description of sound |
| 06 Two Stage Advanced | full control, for experienced users |
| 07 Ingredients | reference images to keep people and places consistent |
| 08 / 09 Extend After / Before | a clip to make longer |
| 10 / 11 New Angle · New Camera Angle | a clip to re-shoot from elsewhere |
| 12 Relight · 13 Day to Night | an outdoor clip to relight |

Upload your inputs, describe the shot, adjust the settings panel if you like, and click **Run**. The default clip is 30 seconds at 24 fps. Shorter clips are much faster, so try 5–10 s first.

## Save your videos

- Each result has a download button, and finished videos play in the gallery.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod. You can also back up to S3 automatically (see the full guide).

## Tips

- **"Gated repository" in the logs?** Accept that exact page's terms with the account that owns your token.
- **"Token missing"?** Check the secret is named exactly `HUGGINGFACE_TOKEN`.
- **Need a command line?** Use **Connect → Web terminal**. No extra port is needed.
- **Connect shows 403?** Open `https://<your-pod-id>-8000.proxy.runpod.net` in a new tab.

## Serverless (advanced)

You can also deploy this listing as a **Serverless** load-balancer endpoint instead of a Pod. Set minimum and maximum workers to **1** so uploads and the queue stay on one worker, and send your Runpod API key in the `Authorization` header. For use in a browser, a Pod is much simpler.

📖 **Full guide** (every workflow, adapters, S3 backup, settings): [github.com/acdevmedia/comfyui-ltx-video](https://github.com/acdevmedia/comfyui-ltx-video)
