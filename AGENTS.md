# Article authoring conventions

- Give every post relevant hardware tags and exactly one category. Hardware tags
  use calculator model names in front matter; the category is its one navigation
  section in `zensical.toml`, with a matching section overview and homepage link.
- Do not add subject, software, project, or free-form tags. RPN, rpnCE, Sheets47,
  DMCP5, C47, and R47 are not hardware tags.
- Every displayed hardware tag and category must link to its browse destination.
  Homepage `article-topics` lists contain hardware links and one category link,
  with no unlinked labels. Article headers link to the category; native hardware
  tags link to the hardware index.
- Ordinary posts have no "Test article" note and omit the `test_article` flag.
  Add test posts, `article-entry__status` notes, or `article-label` markers only
  when explicitly requested by the user.
- Keep front-matter publishing dates, visible article dates, and homepage dates
  consistent. Order the homepage and category overviews newest first.
- Replace the empty-state messages on the homepage, the relevant category
  overview, and hardware index when adding the first post. Preserve the native
  hardware tag-listing directive.
- Keep archived test content under the Git-ignored `.testcontent/` directory.
  Use its separate configuration for test builds/previews; do not restore it to
  production `docs/` or add it to production navigation unless explicitly asked.
- Follow the established layout and authoring instructions in `README.md`.
