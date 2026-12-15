# Paper Days content

The picture collections of the Paper Days calendar app: their source files, here, and the packs
the app downloads, published as GitHub Releases (one release per collection version,
`<collection>-v<version>`). The app's own repository keeps only each collection's JSON, a list
of its files and the few sample pages it bundles; the full-size pictures live here.

## Layout

```
<collection>/                 one folder per collection, named by its pack id
  img/<item>.webp             the page picture: exactly the bytes the pack holds
  shadow/<item>.webp          any other file an item names (a cut-out's shadow, a comic's
  panel/<item>.webp           widget panel), under the same rule
  large/img/<item>.webp       the large picture (2048 px on its long side) of the same item,
                              for a second, large-picture pack; only where the source is larger
  CREDITS.tsv                 one line per item: title, maker, date, source, licence, credit, link
  LICENCE.md                  the collection's credits and licence statement
```

- **A file's path here is the path the collection's JSON names.** An item with
  `"image": "img/aic-100829.webp"` is `museum/img/aic-100829.webp`. A large picture is the same
  path under `large/`. Nothing else goes in a collection folder.
- **Collections today:** `museum` (Curio's objects), `parks` (national parks), `comics`. New ones
  (`fruit`, `birds`, `pets`, `space`, `posters`) take the same shape, named by their pack id.
- **The folder holds the latest version's files.** A pack is built from them (the app repository's
  `tools/content-publish.sh`); a published release never changes, so an older version's bytes
  stay in its release and in this repository's history.
- **`CREDITS.tsv` and `LICENCE.md` are written by the publish script** from the collection's JSON:
  edit the JSON, not these files.
- Raw downloads, masters and review sheets stay out: only what a pack is built from.

## Licences

Every picture is in the public domain or dedicated to it (CC0), unless its line in its
collection's `CREDITS.tsv` names another licence (some comics pictures are CC BY 4.0, from
ColBase: used under that licence with the credit the source asks for). Each collection's
`LICENCE.md` states its sources and licences; each item's source record is linked in
`CREDITS.tsv`. No rights are claimed in these files.

## Size

Plain Git, no Git LFS: GitHub refuses a file over 100 MB and warns over 50 MB; a picture here is
well under 1 MB (a large 2048 px WebP is a few hundred KB). Git LFS would also put every clone
and download behind LFS bandwidth quotas. Keep each file under 5 MB and the repository under a
few GB (GitHub's recommendation); a collection that needs more is split before it is added.

## Working with it

The app repository reads a local clone at `$PD_CONTENT_REPO` (default
`~/workspace/paper-days-content`):

1. Put the collection's files in `<collection>/` and commit them here.
2. In the app repository, `node tools/content-pack.mjs <collection> sync` writes the list of the
   files (`content/<collection>/files.tsv`: each file's length, SHA-256 and pixel size, which the
   app's tests check every item against) and copies the sample pages the app bundles.
3. `tools/content-publish.sh <collection> --dry-run` builds the pack; without `--dry-run` it
   publishes the release, and refuses while the collection's pictures are not committed here.
