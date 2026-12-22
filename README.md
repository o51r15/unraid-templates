# unraid-templates

Unraid Community Applications templates for my Plex tools.

| App | What it is | Project |
|---|---|---|
| tvdb-provider | TheTVDB as a Plex custom metadata provider, with TheTVDB's DVD, absolute and other episode orders | [TheTVDB-Provider](https://github.com/o51r15/TheTVDB-Provider) |
| staticfree | A playlist manager for Plex: edit, sort, import, export and share playlists in the browser | [StaticFree](https://github.com/o51r15/StaticFree) |

Install them from the Apps tab in Unraid.

**tvdb-provider** needs Plex Media Server 1.43.0 or later and a TheTVDB API key. Put the key in the template, start the container, then in Plex go to **Settings > Metadata Agents > Add Provider** and enter `http://<your-unraid-ip>:8081/tvdb`.

**staticfree** needs nothing in the template. Start the container, open `http://<your-unraid-ip>:8711`, press **Sign in with Plex** with the account that owns your server, and pick the server. To keep playlists in step with a folder of m3u files, map that share to `/playlists` in the template.

Setup, settings and troubleshooting are in each project's README and wiki. For problems, open an issue on that project.

## Related projects

More tools for Plex, Sonarr, Radarr and home servers are on [projects.sickbot.org](https://projects.sickbot.org/).

Not affiliated with Plex Inc. or TheTVDB.
