# Cuebeam for Mac

Cuebeam reads text on your screen, sends that text using your existing ChatGPT sign-in through Codex, and shows the answer in a narrow, click-through strip. It starts left of the notch, and you can move it around the screen.

The default model is **GPT-6 Luna**. You can change it under **Answer settings**.

No API key is required. Requests use your ChatGPT plan's Codex allowance and its normal usage limits. Cuebeam does not fall back to separately billed API requests.

## Use Cuebeam

1. Open **Cuebeam.app**. **Your ChatGPT account** should say **Connected**. Use **Test connection** to see a live answer, or **Sign in with ChatGPT** if needed.
2. **Keyboard controls** should say **Active**. Click **Check access** to verify screen capture. This test takes and discards an image locally without sending it.
3. Open the page or document you want answered. Hold **Right Option** for about 1 second, then release to capture (0.8–3 seconds), or tap it three times quickly. Hold either **Option** key alone for **3 seconds** to hide the answer. Releasing after a long hold does not capture.
4. Hold either **Option** key and press **Left/Right Arrow** to move through the answer. Using Option with another key cancels the hold gesture. The strip lets clicks pass through and does not take keyboard focus.
5. **Answer copied text** is another option: copy a question with Command-C, then click that button. This does not need screen-capture permission.
6. Open Cuebeam from its Dock icon or menu-bar control to change its prompt, test access, or hide the answer.

## Visibility and position

Open Cuebeam and find **Answer box**. The **Visibility** slider changes the opacity of both the black box and its white text, from 20% to 100%. Click **Preview** to see changes live. While the answer is visible, **Command + Option + Up** increases visibility by 5%, and **Command + Option + Down** decreases it by 5%. Hold an arrow to repeat.

Hold **Control + Option + any arrow key** to move the visible answer box in 12-point steps. Holding the arrow repeats the movement. The arrow buttons in settings do the same. **Option + Left/Right** still scrolls the answer text.

Visibility and position save automatically and apply to new answers and after restarting. Movement stays within the current display and avoids the camera cutout. **Reset position** returns the box to its original spot left of the notch.

## Mac permissions

On newer macOS versions, keyboard access is under **Privacy & Security → Device Control and Data Access**. Older versions call it **Accessibility**. Screen capture is under **Screen & System Audio Recording**. Cuebeam tests the actual keyboard listener rather than requiring a separate Input Monitoring entry.

If an old Cuebeam permission switch is on but access fails, remove that old entry and add this exact app copy again. **Show this app** reveals it in Finder. Quit and reopen Cuebeam after macOS requests it. The current app uses a stable local signing certificate; future builds must use the same certificate.

## What is sent

Screen images are processed on this Mac with Apple's text recognition. Only recognized text and your prompt are sent to OpenAI through the installed Codex client. Copied text is read only when you click **Answer copied text**. Diagrams and photos are not interpreted in this text mode. The app never reads or copies your ChatGPT credentials; Codex handles its own sign-in. Temporary request and answer files are removed after each request.

This local build expects the ChatGPT desktop app and its existing signed-in profile on this Mac. It is not notarized for distribution. This repository contains the Swift source under `Sources/`. It is a source snapshot, not a ready-to-run app bundle.


## Account access when you run Cuebeam

Cuebeam starts the Codex command-line tool installed on the same Mac and uses that installation’s local ChatGPT sign-in. The repository does not include a ChatGPT password, session, token, or account profile. Cloning this source alone does not give anyone access to the creator’s ChatGPT account. If you build and run Cuebeam, requests use the local profile on that Mac.

The public source snapshot excludes the built app, local profile configuration, signing certificates and keys, temporary files, and test exports.
