# Competitor Analysis

## 1. Existing Competitors

Two existing services can help people find public trash bins in central Mexico City.

| Competitor | Type | Description | Data source |
|---|---|---|---|
| [Trash Maps](https://trashmaps.info/) | Direct | Map of public trash bins and recycling points | OpenStreetMap |
| [OpenStreetMap](https://www.openstreetmap.org/#map=14/19.4230/-99.1650) | Indirect | General-purpose map | Community contributions |

Both services use the same map data. It is still unclear how many bins they cover in the four tourist areas listed in the [Problem Statement](./01-problem-statement.md).

## 2. Feature Comparison

The table compares the features listed in the [Data Source Research](./02-data-source-research.md), along with language support and offline access.

| Feature | Trash Maps | OpenStreetMap |
|---|---|---|
| Public trash bins | Yes | Yes |
| Bins inside cafés, restaurants and shops | Unconfirmed | Through tags |
| Access conditions | Unconfirmed | Through tags |
| Opening hours | Unconfirmed | Through tags |
| Adding and editing locations | Through OpenStreetMap | Yes |
| Last verification date | Unconfirmed | Through tags |
| Photos and descriptions | Unconfirmed | Through tags |
| User comments | Unconfirmed | Map-related notes |
| Languages | English confirmed | Spanish, English and others |
| Offline mode | Unconfirmed | Through other apps |

Unconfirmed means that the available documentation does not mention the feature.

## 3. Differentiation Opportunities

The application can make it easier to find a nearby bin and check whether it is available.

| Feature | Proposed approach |
|---|---|
| Local coverage | Combine OpenStreetMap data with locations added by users |
| Indoor bins | Include bins inside cafés, restaurants and shops |
| Access conditions | Show who can use each bin |
| Opening hours | Show whether the business is open |
| Data reliability | Show when someone last confirmed the bin's location |
| Languages | Support Spanish and English |
| Offline access | Let users download maps and bin locations |

Users should be able to check whether they can use a bin before walking to it.

## 4. Sources

1. [Trash Maps – Official Website](https://trashmaps.info/)
2. [Trash Maps – Features and Data Sources](https://trashmaps.info/about)
3. [OpenStreetMap – About](https://www.openstreetmap.org/about)
4. [OpenStreetMap – Waste Basket Documentation](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dwaste_basket)
5. [OpenStreetMap – Access Restrictions](https://wiki.openstreetmap.org/wiki/Key:access)
6. [OpenStreetMap – Opening Hours](https://wiki.openstreetmap.org/wiki/Key:opening_hours)
7. [OpenStreetMap – Verification Dates](https://wiki.openstreetmap.org/wiki/Key:check_date)
8. [OpenStreetMap – Images](https://wiki.openstreetmap.org/wiki/Key:image)
9. [OpenStreetMap – Notes](https://wiki.openstreetmap.org/wiki/Notes)
