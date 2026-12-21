<div align="center">
  <img src="./assets/banner.webp" alt="tpdc-fetch" width="100%" />

  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-0EA5E9?style=flat-square" /></a>
  <img alt="Python" src="https://img.shields.io/badge/python-3.8%2B-0EA5E9?style=flat-square" />
  <img alt="Unofficial" src="https://img.shields.io/badge/unofficial-community%20tool-64748B?style=flat-square" />

</div>

<div align="center">

# TPDC Fetch

[简体中文](./README.md) · **English**

**Search the National Tibetan Plateau Data Center (TPDC) and download authorized datasets.** Compare dates, coverage, resolution and access conditions before transferring files.

[Quick start](#quick-start) · [Access](#access) · [FAQ](#faq) · [Task examples](examples/)

</div>

<a href="./assets/desert-download-result.webp"><img src="./assets/desert-download-result-thumb.webp" width="620" alt="Example download with 43 files totaling 7.3 MB, metadata, manifest and citation"></a>

The screenshot shows one desert distribution download. Open it to inspect the file count, description and citation.

## Quick start

Use Python 3.8+ and an internet connection. You can search before signing in. Some downloads require an account or approval. Send this request to an agent that supports skills.

```text
Install the skill at https://github.com/Rimagination/tpdc-fetch
```

### Search first

```text
Find land cover datasets for the Tibetan Plateau. Compare IDs, years,
spatial resolution and access conditions. Do not download anything yet.
```

Check dates and spatial coverage against the original TPDC descriptions. Leave an unspecified datum unknown. Use `status` to check account access.

### Download an authorized dataset

```text
Use tpdc-fetch to download the 1974 desert distribution map of China
at 1:2,000,000 scale if my account has access.
```

## Examples

This unofficial [TPDC](https://data.tpdc.ac.cn) skill supports clients such as Claude Code, Codex, Cursor, ZCode, Qoder and WorkBuddy. You can begin with a topic without knowing the dataset ID or FTP details.

| Task | Agent request | Expected result |
| --- | --- | --- |
| Sign in | Open the TPDC sign-in page | `auth` saves the session token locally and handles renewal |
| Compare sources | Find TPDC datasets on deserts | IDs, access levels, authors and DOIs |
| Check access | Can my account download this dataset? | `status` checks public, signed-in and FTP access |
| Read metadata | What projection is specified? | The source description, with unknowns left unresolved |
| Download | Save authorized files to `./data` | Segmented, resumable transfers and progress |
| Cite | Prepare a BibTeX citation | Citation text or BibTeX |

## Output files

- `DATASET_DESCRIPTION.md` preserves the source description.
- `manifest.json` records the ID, DOI, access level, file sizes and requested SHA-256 values.
- `CITATION.txt` provides citation text.

## Access

| Level | Requirement | Action |
| --- | --- | --- |
| A | Open access | Use the public FTP route |
| B | Sign-in | Sign in with your own account. Supported session inputs include `--cookie` or `TPDC_COOKIE` and `--token` or `TPDC_TOKEN` |
| C | Application | Follow the official application process. Only previously approved accounts can retrieve these files |

Actual permissions depend on the server response. A signed-in account may still need approval if no FTP account is assigned. Use `status <id>` to distinguish access restrictions from temporary errors.

## Credentials and limits

Sign in on TPDC's own page. The tool never handles your password. `auth` stores a short-lived token in `~/.tpdc-fetch/credentials.json`. Clear it with `auth --logout` or `auth --purge`. Without `auth`, session inputs stay in memory. The sign-in browser and progress panel bind only to `127.0.0.1`. Keep session data private.

## Progress and command line

Use `--panel` to display segment progress, completed files and write speed. Disable terminal progress with `--no-progress`. To inspect an existing download, run `python scripts/progress_panel.py --dir ./data`.

<a href="./assets/progress-panel.webp"><img src="./assets/progress-panel-thumb.webp" width="480" alt="tpdc-fetch live progress panel"></a>

The CLI uses the Python standard library. Replace `<metadataId>` with an actual result ID before running the relevant command. Use `auth` only when needed.

```bash
python scripts/tpdc.py search "desert" --limit 10
python scripts/tpdc.py meta <metadataId>
python scripts/tpdc.py auth
python scripts/tpdc.py status <metadataId>
python scripts/tpdc.py download <metadataId> --out ./data
```

Other options include `--workers 4`, `--include`, `--exclude`, `--metadata-only`, `--dry-run` and `--sha256`.

## FAQ

- **Slow transfers.** Previous observations were around 100 KB/s per connection during daytime and 0.4 MB/s with four connections. Speeds varied by time, with higher rates observed between 02:00 and 10:00.
- **Why four workers?** The project observed a five-connection cap per IP with a `421` response on the sixth. Respect the provider's current limits.
- **Missing projection file?** A dataset may lack a `.prj` file. A generic geodetic description does not establish the datum.
- **Interrupted transfer?** Repeat the same download command to skip completed files and resume `.seg` files.

## License

[MIT](LICENSE) · [Skill instructions](SKILL.md)

## Disclaimer

This community project has no affiliation with or endorsement from TPDC or its operators. It relies on internal web interfaces that may change or stop working. Continued availability is not guaranteed.

The software is provided as is, without warranty. The authors and contributors accept no responsibility for direct or indirect losses, including data errors, interruptions, lost time or account restrictions. Use `verify` to check integrity and obtain critical data directly through official channels.

Observe TPDC's terms, data agreements, copyright and dataset-specific citation rules. Limit concurrency and request frequency. Do not use this tool for bulk scraping, resale or bypassing access controls. Apply for restricted datasets through TPDC. You are responsible for safeguarding credentials and for consequences of leaks or account sharing.

TPDC operators can open an issue about service impact or inappropriate content so the affected feature can be adjusted or removed.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Ftpdc-fetch&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Ftpdc-fetch&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Ftpdc-fetch&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/tpdc-fetch">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Ftpdc-fetch&type=date&legend=top-left)
