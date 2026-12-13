# Using Chloe’s approved face references

Read [the Model v1 manifest](../manifest.json) and resolve the entries in `direct_visual_references` relative to the manifest. Start with the [front face master](https://raw.githubusercontent.com/aktfrikshun/project-context/main/projects/chloekatastrophe/assets/chloe-model-v1/references/001_front_headshot_v1.jpg). Add the corresponding three-quarter or profile image when the framing calls for it. Use the contact sheet to review identity and proportions.

For a new Chloe image or an edit that adds Chloe, pass the downloaded JPEG as a visual reference input to the image tool. In Codex, use the local Git file or downloaded JPEG with ImageGen. In web ChatGPT and Anna Dot, use a retrieved image attachment if the available image tool supports it. If the runtime cannot pass retrieved image bytes to generation, attach the approved JPEG to the conversation and reference that attachment. A URL in the prompt or a written description alone does not establish visual conditioning.

Use the reference for Chloe’s facial geometry and features. Specify expression, pose, clothing, lighting, and composition independently so those can change with the scene. Review the resulting face against the approved references before presenting it as a canonical likeness.

For a fresh-conversation check, retrieve the front JPEG, use it as an image input, and generate a three-quarter portrait with an expression different from the reference. Record the image path and whether the tool received the image itself. A successful GitHub download alone does not pass this check.
