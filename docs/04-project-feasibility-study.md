# Project Feasibility Study

## 1. Technical Feasibility

The application can be built using existing open-source tools and third-party services for maps, geolocation, walking directions and authentication. No custom mapping or routing algorithms are required.

## 2. Data Feasibility

On 22 December 2026, an [Overpass Turbo query](https://overpass-turbo.eu/?Q=%5Bout%3Ajson%5D%5Btimeout%3A25%5D%3Bnode%5Bamenity%3Dwaste_basket%5D%2819.39%2C-99.22%2C19.45%2C-99.12%29%3Bout%20body%3B&R) returned 84 mapped trash bins within approximately 70 km² of central Mexico City.

| Waste type | Number of bins |
|---|---:|
| General waste | 47 |
| Dog waste | 5 |
| Unknown | 32 |
| Total | 84 |

All locations have coordinates. None include access conditions or opening hours.

OpenStreetMap provides enough data to build a working prototype. Additional locations and missing information can be collected through user contributions.

## 3. Economic Feasibility

The estimated infrastructure cost for development and initial testing is $0 per month using free service plans.

Paid services may be needed if traffic exceeds free usage limits.

## 4. Operational Feasibility

One developer can maintain the application and manually review user submissions during the initial release.

## 5. Conclusion

The MVP is feasible. The main limitation is the uneven coverage of existing map data, which makes local contributions important.
