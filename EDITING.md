# Editing the website

The site can be edited in a browser with [Pages CMS](https://app.pagescms.org/). It edits the Markdown and YAML already stored in this GitHub repository; it does not move the site or replace GitHub Pages.

## One-time setup

1. Sign in to Pages CMS with the GitHub account that can write to `p-charis/cpapaevangelou`.
2. Install the Pages CMS GitHub App for this repository and open the project in Pages CMS.
3. Use the content sections below to edit the site. Saves are committed to GitHub, where the existing Pages workflow builds and publishes the update.

## Where to edit

- **Publications**: add or edit entries, publication details, links, citations, and summaries. The source files are in `_publications/`.
- **Presentations and events**: add or edit conferences, talks, panels, and workshops. The source files are in `_talks/`.
- **Teaching**, **Press and media**, and **Projects and resources**: edit these collections in their corresponding sections; the source files are in `_teaching/`, `_press/`, and `_portfolio/`.
- **Currently enjoying**: edit the current books, games, films, and music in `_data/currently.yml`. The activity log shows both current and past entries. When replacing an item, move it to that category’s `history` list, set its status to `Read`, and add an ISO date (`YYYY-MM-DD`). Past entries sort newest first.
- **Site navigation**: edit menu labels and destinations in `_data/navigation.yml`.
- **Homepage**, **CV**, and other site pages: these open as source files because they contain Jekyll and Liquid template code. Their files are in `_pages/`; avoid changing template tags unless you mean to edit the page structure.
- **Advanced settings**: `_config.yml`, author/profile data, and interface labels are available in source mode. Treat these as technical configuration; a YAML or Liquid syntax error can prevent the site from building.
- **Images**: use the media library to add images under `images/`.

Every edit is a GitHub commit, so the change history remains available in the repository. You can also edit these same files directly on GitHub using its browser editor.
