# unraid-templates

Unraid Community Applications templates for my Plex and home server tools.

| App | What it is | Project |
|---|---|---|
| tvdb-provider | TheTVDB as a Plex custom metadata provider, with TheTVDB's DVD, absolute and other episode orders | [TheTVDB-Provider](https://github.com/o51r15/TheTVDB-Provider) |
| tvmaze-provider | TVmaze as a Plex custom metadata provider, with TVmaze's DVD release and other alternate episode orders. No API key | [TVmaze-Provider](https://github.com/o51r15/TVmaze-Provider) |
| staticfree | A playlist manager for Plex: edit, sort, import, export and share playlists in the browser | [StaticFree](https://github.com/o51r15/StaticFree) |
| inspectarr | A torrent watchdog for Sonarr, Radarr and Lidarr: catches bad downloads and scores Prowlarr indexers | [Inspectarr](https://github.com/o51r15/inspectarr) |

Install them from the Apps tab in Unraid.

**tvdb-provider** needs Plex Media Server 1.43.0 or later and a TheTVDB API key. Put the key in the template, start the container, then in Plex go to **Settings > Metadata Agents > Add Provider** and enter `http://<your-unraid-ip>:8081/tvdb`.

**tvmaze-provider** needs Plex Media Server 1.43.0 or later and no key. Start the container, then in Plex go to **Settings > Metadata Agents > Add Provider** and enter `http://<your-unraid-ip>:8082/tvmaze`. It runs next to tvdb-provider, which is on 8081.

**staticfree** needs nothing in the template. Start the container, open `http://<your-unraid-ip>:8711`, press **Sign in with Plex** with the account that owns your server, and pick the server. To keep playlists in step with a folder of m3u files, map that share to `/playlists` in the template.

**inspectarr** needs nothing in the template. Start the container, open `http://<your-unraid-ip>:8585`, and add your download client and Sonarr, Radarr or Lidarr there. To let it confirm that a removed release is gone from disk, map your download share to `/downloads` and fill in **Path map**.

Setup, settings and troubleshooting are in each project's README and wiki. For problems, open an issue on that project.

## Related projects

More tools for Plex, Sonarr, Radarr and home servers are on [projects.sickbot.org](https://projects.sickbot.org/).

Not affiliated with Plex Inc., TheTVDB or TVmaze.
