# StoryForge Toolkit

An early-stage, dependency-free Python toolkit for preparing reviewable storytelling storyboards. It is designed for educators and independent digital storytellers.

## Features
- Convert story scenes from JSON into a structured storyboard.
- Track narration, visual prompts and human review status.
- Local-first: no API key or cloud service required.
- Extensible foundation for future AI and Composio integrations (not included yet).

## Quick start
Requires Python 3.9 or newer.

```sh
python -m storyforge example.json -o storyboard.json
python -m unittest discover -s tests
```

Edit `example.json` to use your own story. Review the generated content for age appropriateness, accuracy and copyright before publication. Do not include personal information about children.

## Roadmap
- Optional AI-assisted story drafting
- Composio workflow integration
- Character consistency and review tools
- Storyboard export formats

## Contributing
Issues and pull requests are welcome. Please describe the problem, proposed change and tests. This is a new project; no adoption metrics are claimed.
