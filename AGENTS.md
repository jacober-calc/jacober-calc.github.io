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
- The current ten-post layout corpus is explicitly test content, with
  `test_article: true` in front matter. Only these fixtures, or further test posts
  explicitly requested by the user, carry the "Test article" note in their
  homepage date column and article header. Ordinary posts omit the flag and both
  markers. Do not copy sample `article-entry__status` or `article-label` markers
  into ordinary posts.
- Test publishing dates are deliberately distributed from 1 September through
  29 November 2026 for layout review. Keep front-matter dates, visible article
  dates, and homepage dates consistent, with the homepage ordered newest first.
  These fixture dates do not establish historical release or validation dates.
- Follow the established layout and authoring instructions in `README.md`.
