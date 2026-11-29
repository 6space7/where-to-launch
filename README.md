# Where to Launch

A curated JSON directory of places to launch and promote your startup, with traffic estimates where available.

The dataset lives in [places.json](places.json). Each entry describes one place to share your product. The first entry is Product Hunt.

## Recommended sites

| Site | Global rank | Estimated monthly visits |
| --- | ---: | ---: |
| [Product Hunt](https://www.producthunt.com/) | 12,128 | 5,700,000 |
| [Peerlist Launchpad](https://peerlist.io/launchpad) | 110,505 | 439,600 |

## Data format

| Field | Meaning |
| --- | --- |
| `id` | Stable identifier for the entry. |
| `name` | Display name. |
| `url` | Link to the place where you can launch or promote a product. |
| `description` | Short description of the opportunity. |
| `submission_pricing` | Cost of submitting a product. |
| `traffic.checked_at` | Date the traffic figures were retrieved, in `YYYY-MM-DD` format. |
| `traffic.target_url` | Website covered by the traffic figures. |
| `traffic.monthly_visits` | Estimated visits in the latest reported month when checked. |
| `traffic.global_rank` | The website's worldwide traffic rank. |
| `traffic.country_rank` | Rank in the country shown by the provider, with a two-letter `country_code` and a numeric `rank`. |

Use `null` for unavailable values. Set `traffic` to `null` when no traffic data is available. To refresh an entry, update its traffic figures and `checked_at` together.

## Source

Traffic estimates and rankings come from [Similarweb](https://www.similarweb.com/).
