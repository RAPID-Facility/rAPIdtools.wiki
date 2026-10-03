Street-level views show facades, debris and recovery work that aerial imagery cannot; rAPIdtools fetches them from Google Street View without a key or from Mapillary with a free token, keeps only the views that actually show the asset, and can also discover objects along a survey from Mapillary's own detections.

## Two starting points

| You have | Use | Stage |
| --- | --- | --- |
| An inventory (footprints, poles, points) | `GoogleStreetViewImageExtractor` or `MapillaryImageExtractor` | `EXTRACT_IMAGERY` |
| Only a survey area | `MapillaryFeatureExtractor` then `MapillaryObjectImageExtractor` | `DETECT`, then `EXTRACT_IMAGERY` |

| Source | Key needed | Notes |
| --- | --- | --- |
| Google Street View | No | Public endpoints of the Google Maps web app; availability may change. |
| Mapillary | Free access token (`'MLY|...'`) | RAPID Facility surveys are hosted here; `filter_rapid_only=True` by default. |
| Bing Streetside | Bing Maps key | Not supported: the bubble lookup rejects unauthenticated requests. |

The examples download a shared token with `download_dataset('mapillary_token')`. The token is redacted from logged tile and Graph API errors. Full signatures are on the [documentation site](https://rapid-facility.github.io/rAPIdtools/user_guide/street_level_imagery.html).

## Google Street View

The extractor finds the nearest official panorama within `search_radius_m` of each asset centroid, downloads its tiles, and crops the horizontal span that covers the footprint.

```python
from rapidtools import GoogleStreetViewImageExtractor, PhysicalAssetCollection

buildings = PhysicalAssetCollection.from_geojson('buildings.geojson')
street = GoogleStreetViewImageExtractor(
    'output/streetview',
    search_radius_m=50,
    max_images_per_asset=2,     # extra viewpoints from linked panoramas
    vertical_crop=(0.2, 0.9),   # trim sky and the camera car
    save_depth_map=True,        # decoded depth map as .npy
)
buildings = street(buildings)
buildings['bldg_01'].image_assets[0].properties['pano_id']
```

| Parameter | Default | Notes |
| --- | --- | --- |
| `search_radius_m` | `50.0` | Raise it on rural roads. |
| `zoom` | `3` | Panorama tile zoom 0 to 5 (zoom 3 is 4096 x 2048 px). |
| `max_images_per_asset` | `1` | Further views come from the panorama's neighbour links, nearest first. |
| `fov_buffer_deg`, `min_fov_deg` | `10.0`, `30.0` | Margin on both sides of the footprint; floor so distant assets do not become slivers. |
| `vertical_crop` | `(0.0, 1.0)` | Fractions of the height to keep. |
| `save_panorama`, `save_depth_map` | `False`, `False` | Also write the stitched panorama and the depth map. |
| `image_prefix`, `max_workers` | `'gsv'`, `5` | Assets are processed concurrently. |

Each crop's properties include `pano_id`, `camera_latitude`, `camera_longitude`, `camera_heading`, `camera_distance_m`, `capture_date`, `view_angle_start`, `view_angle_end`, plus `panorama_path` and `depth_map_path` when saved.

## Mapillary panoramas of known assets

`MapillaryImageExtractor` fetches regional image metadata once, indexes it spatially, and casts rays from each candidate camera to the asset to reject views blocked by a neighbour. It downloads one panorama per viewing direction: the four principal axes of the footprint, plus the corners when `cast_corner_rays=True`.

```python
from rapidtools import MapillaryImageExtractor

extractor = MapillaryImageExtractor(
    access_token='MLY|...',
    save_directory='output/street_feb',
    start_date='2025-01-01', end_date='2025-05-01',   # capture-date window, YYYY-MM-DD
    filter_rapid_only=True,
    cast_corner_rays=False,
    smart_crop=True,                                  # remove sky and the collection vehicle
    max_images_per_asset=8,
)
buildings = extractor(buildings)
buildings['bldg_01'].image_assets[0].properties['view_angle']   # 'major_axis_0'
```

| Parameter | Default | Notes |
| --- | --- | --- |
| `start_date`, `end_date` | `''` | Inclusive bounds; run once per survey into separate folders for longitudinal studies. |
| `filter_rapid_only` | `True` | `False` searches all public uploads. |
| `cast_corner_rays` | `False` | Up to 8 views instead of 4. |
| `smart_crop` | `True` | Uses the semantic mask to trim sky and vehicle. |
| `strict_content_filter` | `False` | Read the segmentation first and skip images where the asset type is not visible, saving the JPEG download. Needs `asset_type_mapping` or `label_mapper`. |
| `asset_type_mapping` | `None` | e.g. `{'building': ['construction--structure--building']}`. |
| `label_mapper` | `None` | A `MapillaryLabelMapper(load('gemma4'))` that translates plain English to Mapillary labels. |
| `image_prefix`, `max_images_per_asset`, `max_workers` | `'street'`, `8`, `10` | Major-axis views are kept first. |

Crops carry `view_angle` and `original_pano_id`. To analyze one survey at a time, give the analyzer an `image_filter`, for example `lambda img: 'street_feb' in str(img.path)`; the recovery example does this twice with the same loaded model.

## Discovering objects along a survey

When the question is "where are all the vehicles or poles along this survey", `MapillaryFeatureExtractor` builds the inventory from the imagery. Mapillary segments every image it hosts, so detections are read as metadata with no pixel downloads.

```python
import rapidtools as rt
from rapidtools.models import GenerationConfig, load

region = rt.BoundingBox(min_x=-117.495, min_y=47.708, max_x=-117.482, max_y=47.717)  # 1 km of Spokane
token = 'MLY|...'

pipeline = rt.Pipeline([
    rt.MapillaryFeatureExtractor(
        classes=['vehicles'],            # plain English or exact Mapillary labels
        access_token=token, region=region,
        start_date='', end_date='',
        frame_spacing_m=3.0,             # one frame every 3 m is enough to triangulate
        min_observations=2,              # drop single-frame sightings
        cluster_radius_m=4.0,
        camera_height_m=2.4,             # roof-mounted rig on the RAPID vehicle
        frame_batch_size=200,
    ),
    rt.MapillaryObjectImageExtractor(
        save_directory='output/crops', access_token=token,
        max_images_per_asset=2, image_size='2048', crop_buffer='40%',
        overlay_asset_outline=True, outline_shape='corners', outline_color='#00ffff',
    ),
    rt.AssetAnalyzer(
        load('gemini', model_id='gemini-3.8-flash'),         # reads GOOGLE_API_KEY
        prompt='Return JSON with "condition": intact, damaged, debris or unclear.',
        max_workers=4, generation=GenerationConfig(json_mode=True, temperature=0.0),
    ),
])
vehicles = pipeline.run(rt.PhysicalAssetCollection())
vehicles[0].attributes['localization']       # 'triangulated' or 'single_view'
vehicles.to_geojson('vehicles.geojson', ignore_properties=['image_assets'])
```

How it works:

1. **Listing and clipping.** Mapillary's coverage tiles are about 2 km wide, so a listing for a small box returns far more frames than the box holds. The extractor keeps only cameras inside `region`, then thins each sequence to one frame per `frame_spacing_m`. If you call `MapillaryClient.fetch_images_in_bbox` yourself, clip with `ImageCollection.filter_by_bbox` and thin with `rapidtools.processing.street_localization.thin_frames`.
2. **Ego-vehicle filter.** The camera car sits at the same place in every frame of a sequence while a parked car drifts across the frame. Boxes that recur in at least `ego_min_recurrence` of a sequence's frames are dropped before anything else (`estimate_ego_mask`).
3. **Placing each sighting.** The polygon's horizontal centre gives a bearing; its lowest point and `camera_height_m` give a range. Sightings outside `min_range_m` to `max_range_m` are discarded.
4. **Sightings become objects.** Sightings within `cluster_radius_m` are one object. Objects seen from two or more cameras are triangulated (`localization='triangulated'`); the rest keep the single-view estimate (`'single_view'`).

| Parameter | Default | Notes |
| --- | --- | --- |
| `classes` | required | `'vehicles'`, `'utility poles'`, or `'object--vehicle--truck'`. |
| `detection_source` | `'auto'` | Mapillary detections, SAM 3 on thumbnails for classes Mapillary lacks (debris piles); `'mapillary'` or `'sam3'` force one. |
| `frame_spacing_m` | `0.0` | Keep every frame; raise it generously in SAM 3 mode, where each frame costs an inference. |
| `min_observations` | `1` | `2` removes single-frame noise. |
| `ego_filter`, `ego_min_recurrence` | `True`, `0.5` | Survey-vehicle removal. |
| `frame_batch_size`, `simplify_tolerance` | `200`, `0.002` | Bound memory on city-wide runs; outlines are simplified on arrival. |
| `max_range_m`, `min_area_fraction` | `30.0`, `0.0004` | Drop distant and tiny detections. |

Each object is a point `PhysicalAsset` with `asset_type`, `localization`, `n_observations`, `confidence` and the sightings as `Observation` dictionaries under `attributes['observations']`. `MapillaryObjectImageExtractor` reads those records, downloads each source image once at `image_size`, crops every object seen in it and releases it. Crop properties include `image_id`, `captured_at`, `label`, `confidence`, `range_m`, `bearing`, `crop_box` and `source_image_size`.

Sizing a run: the 1 km Spokane neighbourhood above takes about 20 minutes and 1.5 GB of RAM for roughly 1,300 vehicles; the whole survey (116,000 frames after thinning) needs about 75 minutes just to read detections.

## Common pitfalls

- **`ValueError: Provide a Mapillary access_token`.** Pass `access_token=` (or a `MapillaryClient`); `api_key=` is an accepted synonym.
- **No Street View image for an asset.** Raise `search_radius_m`; coverage is sparse off main roads, and the endpoints are unofficial.
- **Mapillary returns nothing.** Check the date strings (`YYYY-MM-DD`), and try `filter_rapid_only=False` outside RAPID survey areas.
- **`strict_content_filter=True` skips everything.** The asset type must be in Mapillary's vocabulary; supply `asset_type_mapping` or a `label_mapper`.
- **The survey car shows up as hundreds of vehicles.** Keep `ego_filter=True`; the filter needs sequences of several frames, so do not thin to a handful.
- **Too many `single_view` objects.** Lower `frame_spacing_m` or raise `min_observations` to 2; filter with `filter_by_attribute('localization', 'triangulated')`.
- **Memory grows on large regions.** Narrow the region or dates first; keep `frame_batch_size` and `simplify_tolerance` at their defaults.
- **Analyzer sees both surveys.** Use `image_filter` on the save path or image ID to pick one date window.
- **Bing Streetside.** Not available without a key; only Bing aerial tiles are keyless.

See also [[Aerial Imagery Workflows]], [[Vision-Language Models]], [[Data Formats and Export]] and [[Examples]].
