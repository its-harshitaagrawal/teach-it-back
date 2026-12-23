# Teach it back

A study app that makes you do the explaining, based on the Feynman technique.

You explain a concept in your own words to Mishti, a student played by Claude. She marks which phrases are clear, vague or wrong, asks follow-up questions, and shows which of five parts your explanation covers: what it is, how it works, why it matters, an example, and where it breaks down. You revise and teach her again.

## How it works

- One `index.html` with plain HTML, CSS and JavaScript. No build step.
- Runs as a Claude artifact and asks Claude through the artifact `sample` capability, so there is no API key in the code.
- Claude returns JSON: a spoken reaction, marks with exact quotes, five true/false checks and follow-up questions. The page matches the quotes to your text to highlight them, and works out the score itself.
- The prompt tells Claude to judge only what you wrote, never praise a wrong claim, and point at gaps without giving the full answer.
- Your latest work is saved in your own browser.

## Running it

Open the artifact on claude.ai while signed in. If you open `index.html` directly, you will see the example, but the Teach button needs Claude and only works inside an artifact.

## Credits

Built in a Claude.ai chat, with Claude writing the code.
