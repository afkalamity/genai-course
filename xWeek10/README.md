Problem

Indie developers often can't afford concept artists or voice actors for every quest intro so they skip cutscenes or ship ones where the art and narration don't match. In my Week 5 Lab 5 storybook project, the images and audio sometimes showed different characters and objects and the image prompts were written separately from the GPT-4o story.

What it does

From one quest idea

Writes the story: one GPT-4o call returns a 3 beat story plus an image prompt for each beat, a shared character description and a shared art style. Because the image prompts come from the same call as the narration, each image matches its part of the story.
Paints the scenes: SDXL-Turbo generates one 640×360 image per beat, using the shared character and style lines so the images look like the same game.
Narrates the story: Bark reads the story sentence by sentence in one voice.
Builds the video: ffmpeg gives each image a slow zoom for as long as its narration lasts, adds the audio and burns the story text in as subtitles.
Quality check with retries

After each image and each sentence, the tool checks its own work. CLIP scores how well each image matches its narration. Whisper transcribes each narrated sentence and compares it with the text which catches dropped words and cues read aloud. Weak images get a new GPT-4o rewritten prompt and the best attempt is always kept. The loop is limited to 2 retries per item and 6 per cutscene, using the step limit idea from Week 8 Lab 7 so it can never run forever.

Tech stack

GPT-4o (story), SDXL-Turbo (images), Bark small models (voice), CLIP ViT-B/32 and Whisper small (checks), ffmpeg (video), Gradio (web app).

Builds on

Week 5 Lab 5 (Bark + SDXL + GPT-4o storybook) and Week 8 Lab 7 (agent loop with a step limit).
