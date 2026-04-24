# Seedance Skill for Claude Code

> Part of the **Automators+** skills library -- Claude Code skills shared exclusively with the Automators+ community.

Generate cinematic AI videos from a folder of reference images using Bytedance Seedance 2.0 via the Kie.ai API. Drop images in, get a 15-second motion video out.

## What You Get

- **Folder-based workflow** -- drop 2-3 reference images into a folder, Claude writes the prompt, generates the video, and downloads the result
- **Seedance 2.0 Fast (720p)** -- Bytedance's latest video model, ~$0.165 per second
- **Cost preview before every run** -- no surprise bills. You approve the prompt and the spend before anything generates
- **Sensible defaults** -- 15 seconds, 16:9, 720p, audio on. Override any of them in plain English
- **Reference-image blending** -- the AI reads your images and blends them into one coherent motion sequence

## Prerequisites

You need a Kie.ai API key and Python 3.

### 1. Get a Kie.ai API key

Sign up at [kie.ai](https://kie.ai) and grab an API key from [kie.ai/api-key](https://kie.ai/api-key). Seedance 2.0 is Bytedance's video generation model available through Kie.

### 2. Add the key to your project

Copy `.env.template` to `.env` at your project root and paste in your key:

```
KIE_AI_API_KEY=your_key_here
```

### 3. Python dependencies

```bash
pip install requests python-dotenv
```

## Install the Skill

Copy `.claude/skills/seedance/` into your project's `.claude/skills/` folder, then copy `.env.template` to your project root as `.env`.

## Try It

Once the API key is set and the skill is installed:

- "Generate a Seedance video with my-product"
- "Create a Seedance video from the hero-shots folder"
- "Seedance video from brand-mockups, 9:16, 10 seconds"

## How to Use

### 1. Create a project folder

Drop reference images into `references/<name>/`:

```
references/my-project/
├── 1.png
├── 2.png
└── 3.jpg
```

Use **2-3 images** for best results. The AI blends them into one motion sequence. Too many images and it rushes through them.

### 2. Ask Claude to generate

> "Generate a Seedance video with my-project"

Claude will:

1. View your images
2. Write a video prompt and show it for approval
3. Show the cost (~$2.48 for 15 seconds)
4. Generate the video after you confirm
5. Save it to `output/my-project-seedance.mp4`

## Defaults

| Setting | Default | Range |
|---|---|---|
| Resolution | 720p | 480p, 720p |
| Aspect ratio | 16:9 | 1:1, 4:3, 3:4, 16:9, 9:16, 21:9 |
| Duration | 15 seconds | 4-15 seconds |
| Audio | Enabled | true/false |
| Max reference images | 9 | 2-3 recommended |

Override any default by telling Claude (e.g., "make it 9:16" or "10 seconds, no audio").

## Cost

Seedance 2.0 Fast (720p): **~$0.165 per second**

| Duration | Cost |
|---|---|
| 5 seconds | $0.83 |
| 10 seconds | $1.65 |
| 15 seconds | $2.48 |

Claude always shows you the cost before generating. No surprises.

## Tips

- **2-3 reference images** produce the smoothest motion. Images set the look, the prompt describes what moves.
- **Use tonally consistent images.** Similar lighting and colour palettes blend better.
- **Review the prompt before approving.** Small tweaks to camera movement or pacing make a big difference.

## Known Limitations

- **Reference images must be URLs.** Local files need a public URL before they can be passed to the API. The skill handles this for you if you have an upload tool configured.
- **`start_frame_url` and `reference_image_urls` are mutually exclusive** at the API level. When using a folder of reference images, only the latter is sent.
- **Generation takes 4-5 minutes.** The polling loop handles this automatically.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Credits insufficient` | Top up at [kie.ai](https://kie.ai) |
| `Reference image and first/last frames are mutually exclusive` | Make sure you're not passing both `start_frame_url` and `reference_image_urls` |
| `ModuleNotFoundError` | Run `pip install requests python-dotenv` |
| `KIE_AI_API_KEY missing` | Check your `.env` file has the key filled in |

## License

MIT

---

*Shared with the Automators+ community*
