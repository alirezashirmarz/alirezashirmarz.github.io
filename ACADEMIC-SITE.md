# Maintaining the simple academic website

All public homepage content is in the content/ folder. Edit one Markdown file using GitHub's pencil icon, then commit. No JSON, HTML, Ruby, or CSS knowledge is required.

- Add a record by copying a nearby bullet beginning with a hyphen.
- Remove a record by deleting its bullet or project heading and paragraph.
- Add links using [label](https://example.com).
- Add course resources like: - Computer Networks — [Slides](URL) · [Video](URL) · [GitHub](URL)
- Add only published papers; never include confidential manuscripts.
- The previous JSON files are retained for historical reference and legacy pages; the homepage uses content/*.md exclusively.
- The existing deployment workflow publishes after a commit to main. Keep CNAME unchanged.
