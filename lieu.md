# Lieux


## Schema

La modélisation retenue pour les lieux suit le schéma standard. À noter : nous avons intégré des liens vers des identifiants pérennes externes via la propriété `sameAs`.

```json
{
  "@context": "https://schema.org",
  "@type": "Place",
  "@id": "http://topo.art/r/t1",
  "name": "La Vitrine",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Montréal",
    "addressRegion": "QC",
    "postalCode": "H2T 3B2",
    "streetAddress": "5445 avenue de Gaspé",
    "addressCountry": "CA"
  },
  "sameAs": [
    "http://kg.artsdata.ca/resource/K2-5987",
    "http://www.wikidata.org/entity/Q135649429"
  ],
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "closes":  "17:00:00",
      "dayOfWeek": "https://schema.org/Sunday",
      "opens":  "09:00:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "closes": "17:00:00" ,
      "dayOfWeek": "https://schema.org/Saturday",
      "opens": "09:00:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "closes":  "17:00:00",
      "dayOfWeek": "https://schema.org/Thursday",
      "opens": "09:00:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "closes": "17:00:00",
      "dayOfWeek": "https://schema.org/Tuesday",
      "opens": "09:00:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "closes": "17:00:00",
      "dayOfWeek":  "https://schema.org/Friday",
      "opens": "09:00:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "closes": "17:00:00",
      "dayOfWeek": "https://schema.org/Monday",
      "opens": "09:00:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "closes": "17:00:00",
      "dayOfWeek":  "https://schema.org/Wednesday",
      "opens": "09:00:00"
    }
  ]
}
```

## Documentation

https://docs.artsdata.ca/classes/place.html
