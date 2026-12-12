# Speech to Text to Notion

A Pipedream workflow by Mentalize. A new audio file in a watched Google Drive folder is transcribed by Whisper,
summarized by GPT, cleaned up by a custom formatter step and saved as a page in a Notion database. Steps 1-4 and
6 are Pipedream registry components configured in Pipedream. Only the formatter is code, and it lives here.
`README.md` has the pipeline table and what the formatter promises.

## Parts

- `steps/formatter.js`: the custom Node.js step (step 5). It paragraphizes the transcript and splits the GPT
  reply into fields.
- `README.md`: pipeline, formatter behaviour and deploy steps.
- `assets/banner.svg`: the README banner.

## Commands

There is no build, package file or test suite. The step runs inside Pipedream. To try a change, paste
`steps/formatter.js` into the Formatter step of a copy of the workflow and run it on a short voice memo.

## Rules for every change

1. **The output shape stays.** The step returns one object with exactly `title`, `transcript`, `summary` and
   `additional_info`. The Notion step maps those keys onto page properties and body.
2. **Upstream step names stay.** The code reads `steps.create_transcription.$return_value.transcription` and
   `steps.chat.$return_value.choices[0].message.content`. Renaming a step or path breaks every run.
3. **Delimiters match the prompt.** `--Summary--` and `--Additional Info--` must match what the GPT step is told
   to write. A change to one side needs the same change on the other, noted in the PR.
4. **A bad AI reply degrades, it does not throw.** If a delimiter is missing, the run still finishes and the
   transcript still reaches Notion.
5. **Empty input does not throw.** A null or empty transcript returns a value, not an exception.
6. **Readable paragraphs.** Sentences are grouped three to a paragraph. Text with no sentence-ending punctuation
   is split at word boundaries into chunks of at most about 800 characters. No text is dropped or repeated.
7. **No secrets or IDs in code.** Drive, OpenAI and Notion are connected as Pipedream accounts. No API key, token,
   folder id or database id goes in this repo. `.env` files stay ignored.
8. **It stays a Pipedream code step.** `export default defineComponent({ async run({ steps, $ }) { ... } })`.

## Working rules

- One topic per branch and pull request.
- When formatter behaviour changes, update the formatter section of `README.md` in the same PR.

## Reviewing a pull request

- Check the change against the eight rules first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- There are no automated tests. For a parsing change, ask for the sample input it was tried on (with and
  without punctuation, and with a missing delimiter).
- Skip style and naming, and problems that were there before the pull request.
