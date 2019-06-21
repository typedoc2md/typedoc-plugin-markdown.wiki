By default the theme will render standard **GitHub Flavored Markdown** / CommonMark suitable for the majority of markdown engines.

The plugin also attempts to target the following platforms:

#### GitBook (`--platform gitbook`)

- Generates additional `SUMMARY.md` file to enable a books's table of contents / navigation.

#### Docusaurus (`--platform docusaurus`)

- Adds metadata to rendered Markdown.
- If the out directory is recognised as a docusaurus `/docs` directory, the plugin will update `website/sidebars.json` so pages are accessible in the sidebar.

#### Bitbucket (`--platform bitbucket`)

- Support Bitbucket's internal/anchor links in rendered Markdown.