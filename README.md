---
name: gpt4o-chibi-sticker
description: Generate viral native GPT-4o style chibi character avatar and expression sets (Q版头像/表情包/贴纸) from a user photo or character description. Use whenever the user asks for GPT-4o chibi stickers, Q版贴纸, Q版表情包, 卡通头像九宫格/四宫格/六宫格, chibi character sheets, or turning a selfie/portrait into cute 2D chibi illustrations.
---
# GPT-4o Chibi Sticker

Generate expressive, high-likeness 2D chibi character sticker sets modeled after the iconic **original GPT-4o (`gpt-image-1`) warm vintage yellow-cream aesthetic**—using a concise, high-weight 4-part prompt structure that prevents query-rewriter dilution, enforces a rich warm amber-cream color grading, keeps a strict 3x3 grid layout, avoids fake 3D volume, and faithfully draws hair clumps, facial character, outfit details, and lively comic props.

## When to Use

  - The user uploads a photo (selfie, portrait, couple, or person with a pet) and asks to turn it into a chibi sticker set, Q版贴纸, Q版表情包, or 表情包.
  - The user asks for a 3x3 (default), 2x2, or 2x3 grid of cute cartoon expressions in the ChatGPT-4o / Xiaohongshu viral chibi style.

## Core Design Principles (Anti-Dilution Prompting)

1. **Front-Load High-Weight Visual Anchors (First 25 Words)**:
   - Always open the image query with: `"A 3x3 grid of 9 distinct cute 2D chibi stickers on a warm vintage yellow-cream paper background, hand-drawn LINE sticker art style with bold dark espresso-brown ink outlines and 100% unshaded flat color fills."`
   - Never use `vector illustration` or long negative word lists that trigger 2.5D/3D shading or get diluted by query rewriters.
2. **Lock the Original GPT-4o Warm Yellow-Amber Cast**:
   - Explicitly specify: `"Entire image bathed in a strong warm amber-yellow vintage color cast and warm sepia-cream paper grading, with warm cream-yellow sticker borders (no pure white, no grey drop shadow, no 3D shading or gradients)."`
   - Ensure skin is warm honey-peach with soft coral blush, hair/outlines are roasted espresso-brown, and any white garment details are tinted warm cream-yellow.
3. **Faithful Likeness & Complete Outfit Linework (Never Over-Simplify)**:
   - Draw recognizable facial features (expressive dark espresso-brown eyes, natural brow shape/angle, subtle nose tick, lively mouth expressions), layered hair clumps/bangs, and complete outfit construction (hoodie layers, zippers, pocket seams, stripes, collars, glasses, emblems) rendered in crisp 2D dark-brown ink lines—conveying structure through clean 2D linework rather than gradients or shadows.
4. **Dynamic 9-Pose Set with Bold Comic Props**:
   - Give each of the 9 cells distinct body tilt, expressive facial emotion, cute rounded chibi hands, and prominent hand-drawn comic elements (sparkling stars, floating hearts, musical notes, large sweat drop, steam puffs, exclamation/question marks, or cozy props).

## Default 9-Pose Expression Set (3x3 Grid)

1. **Warm Greeting**: Friendly leaning wave with a bright, recognizable smile and small motion lines.
2. **Cheerful Peace Sign**: Happy closed-eye grin flashing a peace sign beside warm golden 4-point sparkles.
3. **Curious Thinking**: Tilted head with hand on chin, raised eyebrow, and a bold espresso-brown question mark.
4. **Confident Thumbs Up**: Playful wink/grin giving a crisp thumbs-up with small burst ticks.
5. **Hearty Laugh**: Joyful open-mouthed laugh with curved happy eyes and floating musical notes.
6. **Dramatic Pout**: Crossed arms, puffed cheeks, furrowed brows, and a bold comic puff of steam.
7. **Cool & Chill**: Laid-back slight smirk with hands in pockets and small cool-vibe sparkles.
8. **Shocked & Sweating**: Wide-eyed surprised expression with raised hands, large blue sweat drop, and exclamation marks.
9. **Overwhelmed with Love**: Blissful closed-eye smile with hands on cheeks surrounded by floating terracotta hearts.

## Execution Workflow

1. **Analyze Input**: Extract exact hair silhouette/clumps, brow/eye character, face shape, glasses/accessories, and full clothing structure from the user's photo, stripping background clutter and watermarks.
2. **Build Concise 4-Part Prompt**: Combine (1) the exact 3x3 hand-drawn flat LINE sticker opener, (2) the warm amber-yellow vintage color-cast & cream-yellow border lock, (3) faithful facial/hair/outfit linework details, and (4) the 9 dynamic poses with bold comic props. Keep the prompt focused and vivid without raw hex codes.
3. **Generate & Deliver**: Call `image_generation_tool:generate_image` (`aspect_ratio="1:1"`). Note: When updating this skill via `skill-updater`, follow the two-step `write_skill_file` -> `update_skill` commit flow.
