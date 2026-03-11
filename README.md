# GeoFeeds — Colombia ISPs

This repository contains self-published IP geolocation data (GeoFeeds) for Internet Service Providers (ISPs) operating in Colombia, following the format defined in [RFC 8805](https://www.rfc-editor.org/rfc/rfc8805).

## File

| File | Description |
|------|-------------|
| [`geofeeds.csv`](geofeeds.csv) | GeoFeed data for Colombian ISPs |

## Format

Each data row in `geofeeds.csv` follows this CSV structure:

```
<IP Prefix>,<Country Code>,<Region Code>,<City>,<Postal Code>
```

| Field | Description | Example |
|-------|-------------|---------|
| IP Prefix | IPv4 or IPv6 prefix in CIDR notation | `190.0.0.0/24` |
| Country Code | ISO 3166-1 alpha-2 country code | `CO` |
| Region Code | ISO 3166-2 region code | `CO-DC` |
| City | City name | `Bogotá` |
| Postal Code | Postal code (optional) | `110111` |

Lines beginning with `#` are comments and are ignored by parsers.

## Colombia Region Codes (ISO 3166-2:CO)

| Code | Region |
|------|--------|
| CO-DC | Bogotá D.C. |
| CO-ANT | Antioquia |
| CO-VAC | Valle del Cauca |
| CO-ATL | Atlántico |
| CO-BOL | Bolívar |
| CO-SAN | Santander |
| CO-CUN | Cundinamarca |
| CO-MET | Meta |
| CO-RIS | Risaralda |
| CO-CAL | Caldas |
| CO-NSA | Norte de Santander |
| CO-HUI | Huila |
| CO-TOL | Tolima |
| CO-NAR | Nariño |
| CO-COR | Córdoba |
| CO-BOY | Boyacá |
| CO-QUI | Quindío |
| CO-CES | Cesar |
| CO-MAG | Magdalena |
| CO-CAU | Cauca |

## Reference

- [RFC 8805 — A Format for Self-Published IP Geolocation Feeds](https://www.rfc-editor.org/rfc/rfc8805)
