# VT Digital Library to DPLA XML Export

Virginia Tech repo of QDC metadata for DPLAVA.

This repository holds the XML records that Virginia Tech University Libraries contributes to the
[Digital Public Library of America (DPLA)](https://dp.la) through DPLAVA. It contains data only: no code.

## Where the records come from

The XML is generated from the [VT Digital Library](https://digital.lib.vt.edu/) by the export code in
[vt-digital-libraries-platform/dlp-dpla-xml-export](https://github.com/vt-digital-libraries-platform/dlp-dpla-xml-export).
Do not edit files here by hand: fix the metadata in the VT Digital Library, re-run the export there,
and copy the collection folders here again.

## Layout

- One folder per collection, named after the collection (for example `taubman-museum`, `vt-insect-collection`).
- One XML file per public item, named by the item's identifier (Barter items use their `other_identifier`).
- The collection name DPLA shows comes from `dcterms:isPartOf` inside each record, not from the folder name.

## Updates

Both `master` and `dpla-harvest` carry the same content. Last updated December 2026:
60 collections, 26,075 records.
