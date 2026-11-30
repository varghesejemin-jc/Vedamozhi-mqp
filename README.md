# Vedamozhi map pack

Offline map data for the Vedamozhi Bible app, downloaded once by the app (no sign-in needed).
The app joins the pieces (`<file>.01`, `.02`, ...) back into one file on the phone.

`map-pack-1/`
- `streets.mbtiles` - streets and place names: © OpenStreetMap contributors, ODbL 1.0
- `satellite-2.mbtiles` - satellite pictures of the Bible lands from Rome to Persia and Ararat to Upper Egypt (zoom 3-9, about 300 m a pixel) with the Holy Land in detail (to zoom 13): contains modified Copernicus Sentinel data 2024, with Copernicus DEM hill shading
- `place-photos.db` - place photos from Wikimedia Commons under their own open licences (author and licence of each photo are stored with it and shown in the app)

sha256 of the joined files:
- streets.mbtiles a4bc9c7f76af013fb72ace0b0f6bdbe1b3eff8f7d89721ba2ad1c24752d3db26
- satellite.mbtiles 9b78b5d1750b38033cc37e18c52f408362b93a3c77b788edc2c3782b0a656fe7
- satellite-2.mbtiles c341278f38a34bab8e77f54ec61e061f9ba2047d4ad479af6b55ff2e3a65055c
- place-photos.db 6f5a23ae37441452f0016617800dfbe2554c588bb503f4e63f6aee889b1a7417

`satellite.mbtiles` (Holy Land only, sha256 above) stays for older test builds of the app.
