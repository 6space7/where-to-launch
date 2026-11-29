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

## Contributing

Fork the repository and clone your fork. Create a branch with `git switch -c add-launch-site`.

Add one object to the array in [places.json](places.json). Use a unique lowercase `id` with hyphens, a short description, and a link to the site or its official submission page. If the site is already listed, update its existing entry.

```json
{
  "id": "example-launch-site",
  "name": "Example Launch Site",
  "url": "https://example.com/",
  "description": "A directory where makers can submit new products.",
  "submission_pricing": "free",
  "traffic": null
}
```

Set `submission_pricing` to `free`, `free_option` when free and paid options are available, `paid` when payment is required, or `null` when the cost is unknown. Use current Similarweb estimates for `traffic` and leave it `null` if figures are unavailable.

Validate the JSON, commit the change, and push your branch to your fork.

```sh
python3 -m json.tool places.json > /dev/null
git add places.json
git commit -m "feat: add example launch site"
git push -u origin add-launch-site
```

Open a pull request against `main` and briefly describe the site you added or updated.
