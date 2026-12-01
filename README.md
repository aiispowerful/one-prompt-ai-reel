# One Prompt AI Reel

Make a full AI video reel from just one prompt. No camera. No editing skills needed.

This is a simple 5 step workflow I use. The important part is not the tool. It is breaking one idea into clear shots, then asking an LLM to return those shots in JSON so every clip stays consistent.

Also posted on X: [@AIisPowerful](https://x.com/AIisPowerful)

## The 5 steps

### 1. Write one master prompt

Do not write "make a cool video". Give it the story, mood, character look, setting and length.

Example: "30 sec vertical reel, old Indian village at sunrise, grandmother cooking on chulha, warm cinematic light, slow camera moves"

### 2. Ask an LLM to break it into 5-6 shots in JSON

For each shot, ask for camera angle, action, duration and dialogue. JSON keeps every shot clean, and the video tool follows it way better than a long paragraph.

Use this prompt (also in `prompts/master-prompt.txt`):

```
Write a [30 sec] vertical 9:16 reel script about [your idea]. Mood: [warm / scary / funny]. Main character: [age, look, clothes]. Setting: [place, time of day]. Then break it into 5-6 shots and return JSON only. For each shot give shot_no, duration, camera_angle, camera_movement, character, action, setting, lighting, dialogue
```

Then paste one shot at a time into the video tool.

A filled example for the village cooking reel is in `examples/village-cooking-shots.json`.

### 3. Lock your character

Generate one reference image first. Reuse the same image and the same description in every shot.

Skip this and your character changes face in every clip.

### 4. Generate clips one by one

I use Google Flow for the shots. Keep each clip short, 5-8 sec. Shorter clips mean less weird glitches.

### 5. Stitch in CapCut

Add the clips in order, put a trending sound, add captions and export in 9:16.

Done. One prompt to a full reel in under an hour.

## License

MIT. See [LICENSE](LICENSE).
