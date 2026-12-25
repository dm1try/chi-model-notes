# chi-model-notes

Short notes that fix a model's known weak habits, for [chi](https://github.com/dm1try/samagotchi). chi adds a note to the prompt only for the models it is written for.

```sh
chi bundle install model-notes
```

| Note | Models | What it does |
|---|---|---|
| `model_notes_deepseek` | DeepSeek V4 | explore briefly, then act; finish and commit one item at a time |
| `model_notes_tone` | all | the answer first, no padding |

Leave a note out of one session: `chi --mute model_notes_tone`. A note of your own with the same name wins.

## Adding a note

The first line of `model_notes_<name>.md` says which models it is for: `models: *deepseek-v4*`. Keep it general, under 1,500 characters, and written to the model ("you"). Add its evidence to [notes/README.md](notes/README.md) and the model ids it should match to `spec/model_ids.yml`.

## Development

```sh
chi bundle check .   # the manifest and its checksums (--fix updates them)
chi bundle test .    # the specs
```

A release is a new `version:` in `manifest.yml` and a tag `v` + that version. chi ships a copy of a tagged version.

MIT license.
