# Analyzer Bridge profiles for Indonesia

The analyzer types a Bridge offers in Indonesia. A Bridge reads one profile set: the profiles
packaged in its image, or a folder like this one. When it reads this folder it reads nothing
else, so the folder holds every type the site uses.

## Use on a lab Bridge

With the standalone Bridge package, copy this folder next to `docker-compose.yml` as
`profiles` and add a `docker-compose.override.yml`:

```yaml
services:
  openelis-analyzer-bridge:
    volumes:
      - ./profiles:/app/analyzer-profiles:ro
    environment:
      BRIDGE_PROFILE_CATALOG_SHIPPED_PATTERN: "file:/app/analyzer-profiles/**/*.json"
```

Run `docker compose up -d`. A profile the Bridge cannot read is logged as "Profile catalog set
aside file" with the reason, and the other profiles still load.

## Cepheid GeneXpert (ASTM Mode), Indonesia

`indonesia-cepheid-genexpert-astm.json` is for Bridge 3.8.0 or later. An earlier Bridge refuses it,
because it no longer carries the settings 3.8.0 removed. It is the Bridge's own GeneXpert profile
with these changes for Indonesia:

- **Xpert MTB/RIF Ultra.** Ultra names its main results `MTB`, `MTB Trace` and
  `RIF Resistance`, as GeneXpert field messages show. `MTB Trace` and `RIF Resistance` are added.
  The Bridge reads these names (OGC-1791).
- **Rifampicin resistance** uses LOINC 46244-0, the code of Jakarta's Rifampin Resistance test,
  so `RIF` and `RIF Resistance` map to it without manual mapping.
- **`MTB Trace` has no default test.** It carries an Indonesia code that no test has, so it
  shows as "Needs mapping" until the lab chooses its test.
- **TB values are text.** Cepheid's host documents give no TB result values. They are taken from
  Jakarta's first results and added in a later revision.
- **Translations and citations removed.** The instrument reports in English, and the citations
  are in the Bridge's profile notes.
