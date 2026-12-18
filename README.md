# unraid-templates

Unraid Community Applications templates for my Plex metadata providers.

| App | What it is | Project |
|---|---|---|
| tvdb-provider | TheTVDB as a Plex custom metadata provider, with TheTVDB's DVD, absolute and other episode orders | [TheTVDB-Provider](https://github.com/o51r15/TheTVDB-Provider) |

Install it from the Apps tab in Unraid. You need Plex Media Server 1.43.0 or later and a TheTVDB API key. Put the key in the template, start the container, then in Plex go to **Settings > Metadata Agents > Add Provider** and enter `http://<your-unraid-ip>:8081/tvdb`.

Setup, settings and troubleshooting are in the project's [README](https://github.com/o51r15/TheTVDB-Provider#readme) and [wiki](https://github.com/o51r15/TheTVDB-Provider/wiki). For problems, open an issue there.

Not affiliated with Plex Inc. or TheTVDB.
