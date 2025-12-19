# GEE-LULC
This code will display the lulc classification of any area by using Google Earth Engine
// 1. Load AOI
var boundary = ee.FeatureCollection("projects/ee-lokeshsahu7772/assets/balenshp");
Map.centerObject(boundary, 9);

// 2. Load Dynamic World classification for 2024
var dw2024 = ee.ImageCollection("GOOGLE/DYNAMICWORLD/V1")
    .filterDate('2024-01-01', '2024-12-31')
    .select('label');

// 3. Compute the most frequent (mode) class per pixel for the year
var dw2024_mode = dw2024.mode().clip(boundary);

// Visualization palette mapping
var dwPalette = [
  '419bdf','397d49','88b053','7a87c6','e49635',
  'dfc35a','c4281b','a59b8f','b39fe1','1d96f2'
];
// Order corresponds to: water, trees, grass, flooded vegetation, crops,
// shrubs, built, bare, snow & ice, clouds (check labels order if needed)

Map.addLayer(dw2024_mode, {min:0, max:9, palette: dwPalette}, 'DynamicWorld 2024 Mode');

// 4. Compute area per class (ha)
var areaImg = ee.Image.pixelArea().divide(10000).addBands(dw2024_mode);

var areas = areaImg.reduceRegion({
  reducer: ee.Reducer.sum().group({groupField:1, groupName:'class'}),
  geometry: boundary,
  scale: 10,
  maxPixels: 1e13
});

var classAreas = ee.FeatureCollection(
  ee.List(areas.get('groups')).map(function(item) {
    item = ee.Dictionary(item);
    return ee.Feature(null, {
      'class': item.get('class'),
      'area_ha': item.get('sum')
    });
  })
);

print('2024 LULC (Dynamic World) area per class (ha):', classAreas);

// 5. Export area stats to CSV
Export.table.toDrive({
  collection: classAreas,
  description: 'DynamicWorld_2024_AreaStats',
  fileFormat: 'CSV'
});

// 6. Export the LULC map (GeoTIFF)
Export.image.toDrive({
  image: dw2024_mode,
  description: 'DynamicWorld_2024_LULC_Mode',
  scale: 10,
  region: boundary.geometry(),
  maxPixels: 1e13
});
