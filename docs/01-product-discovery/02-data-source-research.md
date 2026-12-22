# Data Source Research

## 1. Data Requirements

The application needs geographic data about places where pedestrians can dispose of everyday waste in central Mexico City.

These locations include public trash bins and bins available at cafes, restaurants, shops and other businesses.

Each location should contain the following information.

| Field | Description | Required |
|---|---|---|
| Latitude | Geographic latitude | Yes |
| Longitude | Geographic longitude | Yes |
| Location type | Public bin, café, restaurant, shop or other | Yes |
| Waste type | General waste, dog waste or recycling | Yes |
| Access | Public, customers only or unknown | Yes |
| Data source | OpenStreetMap or user contribution | Yes |
| Last verified | Date of the latest location confirmation | No |
| Opening hours | Hours when the bin is accessible | For indoor locations |
| Description | Instructions for finding the bin | No |
| Photos | Images of the bin and its surroundings | No |
| Comments | Additional information from users | No |

Access conditions and opening hours are particularly important for bins located inside commercial premises.

## 2. Potential Data Sources

The application can combine existing geographic data with information contributed by local residents, visitors and businesses.

| Data source | Available information | Limitations |
|---|---|---|
| OpenStreetMap | Coordinates of mapped trash bins | Depends on community contributions |
| Government open data | Official records and infrastructure statistics | Limited availability of individual coordinates |
| User contributions | New locations, photos, comments and corrections | Requires verification |
| Local businesses | Bin locations, access conditions and opening hours | Depends on voluntary participation |

OpenStreetMap can provide the initial dataset. Community contributions can expand its coverage and keep information up to date.

### 2.1. OpenStreetMap

The [Overpass API](https://dev.overpass-api.de/overpass-doc/en/) provides coordinates of public trash bins mapped in [OpenStreetMap](https://www.openstreetmap.org/about) using the [amenity=waste_basket](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dwaste_basket) tag.

### 2.2. Government Open Data

The [Mexico City Open Data Portal](https://datos.cdmx.gob.mx/) and the [2022 Solid Waste Inventory](https://www.sedema.cdmx.gob.mx/storage/app/media/DGCPCA/residuos/IRS_2022_Completo.pdf#page=89) provide official statistics on public waste infrastructure.

### 2.3. User Contributions

Users can add new bins, specify the type of waste a bin accepts, specify access conditions and provide opening hours for indoor locations.

### 2.4. Local Businesses

Cafés, restaurants and shops can share the locations of their trash bins, access conditions and opening hours.

## 3. Geographic Coverage

The application initially covers the four tourist areas defined in the [Problem Statement](./01-problem-statement.md).

[Overpass Turbo](https://overpass-turbo.eu/) can be used to count and visualise mapped bins within each area. Field observations can help assess data completeness.

## 4. Data Accessibility, Costs and Licensing

OpenStreetMap data is free under the [Open Database License (ODbL)](https://www.openstreetmap.org/copyright), which requires attribution and compliance with applicable share-alike conditions.

Due to [Overpass API usage limits](https://dev.overpass-api.de/overpass-doc/en/preface/commons.html), the application can store data locally and synchronise it periodically.

## 5. Data Accuracy and Verification

Trash bins may be removed, relocated or temporarily unavailable. The application can maintain data accuracy through:

- User confirmations and reports.
- Business confirmations of access conditions and opening hours.
- Duplicate detection.
- Periodic synchronisation with OpenStreetMap.

The last update date and the last physical verification date should be recorded separately.

## 6. Sources

1. [OpenStreetMap – About](https://www.openstreetmap.org/about)
2. [OpenStreetMap – Waste Basket Documentation](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dwaste_basket)
3. [OpenStreetMap – Copyright and License](https://www.openstreetmap.org/copyright)
4. [Overpass API – User's Manual](https://dev.overpass-api.de/overpass-doc/en/)
5. [Overpass API – Usage Limitations](https://dev.overpass-api.de/overpass-doc/en/preface/commons.html)
6. [Overpass Turbo](https://overpass-turbo.eu/)
7. [Mexico City Open Data Portal](https://datos.cdmx.gob.mx/)
8. [Mexico City Ministry of the Environment – Solid Waste Inventory 2022, p. 89](https://www.sedema.cdmx.gob.mx/storage/app/media/DGCPCA/residuos/IRS_2022_Completo.pdf#page=89)
