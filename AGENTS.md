# Texttest.org website source

This is a Jekyll static site that is deployed to [texttest.org](https://texttest.org/). The goal is to be an improved and more up-to-date version of the [original
texttest website](https://texttest.sourceforge.net/). There is some new material here but the bulk of the documentation is still on the sourceforge site.

In addition to this website, agents will find the [texttest-agentic-skills](https://github.com/texttest/texttest-agentic-skills.git) helpful for adding tests to a project or working with existing tests built with TextTest.

The [sourcecode for the original website](https://github.com/texttest/website) is available on Github.

## Rules for content

- **Never put AI-generated text on the website.** Agents may make light edits to human-written text: converting format, splitting or merging pages, and fixing links and typos. They may also add short sentences whose only purpose is to link to something relevant, such as "For more about options files, see ...". If a page needs any other new or reworded sentences, flag it for a human author.
- The agentic skills are all AI-authored. Link to them, labelled as such, but don't copy their text to the website.

## Migrating documentation from the original site

Read [docs/migration-plan.md](docs/migration-plan.md) before moving or adding documentation. It lists the rules, the status of every page and the gaps for human authors. Update it before you finish. Details of finished work are in [docs/migration-history.md](docs/migration-history.md): search it rather than reading it all.

Links to the original site must use the form `https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=<page>.html`. The older `index.php?page=...` form silently returns the home page.

## Structure

The site follows the [Divio documentation system](https://documentation.divio.com/). Pages in these collections are listed automatically on their section's index page, using the `title` in their front matter:

- `_tutorials/` (`layout: tutorial`): guided exercises for learning
- `_how_to_guides/` (`layout: how_to_guide`): solving one specific problem
- `_reference/` (`layout: reference`): complete lists, file formats and settings
- `_articles/` (`layout: article`): background, opinions and worked examples

Installation pages are in `getting_started/`, and the menu is in `_data/navigation.yml`. `docs/` is for maintainers and is not published.

See [README.md](README.md) for how to build and deploy. Pushing to `main` triggers a workflow that deploys the site. `deploy.py` uploads whatever is in `_site/`, so always rebuild first.
